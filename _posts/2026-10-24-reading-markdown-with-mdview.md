---
layout: post
title: Reading Markdown with mdview
date: 2026-10-24 00:00:00

description: A small Go CLI that renders Markdown in the browser, with an agent in the sidebar to help edit it
tags: [go, markdown, mermaid, cli, claude, developer-tooling]
categories: [Programming]
twitter_text: A small Go CLI that renders Markdown in the browser, with an agent in the sidebar to help edit it
---

# The Brief

I work with coding agents in the terminal and they produce a lot of Markdown; design documents, plans, READMEs, notes. The terminal is a great place to work with the agent but it's not a great place to read a long document, particularly one with a Mermaid diagram in the middle of it.

What I wanted was a command I could point at a file and have it open in the browser, looking roughly like it would on GitHub. No editor to open, nothing to push first and no network needed.

So I wrote [mdview](https://github.com/owenrumney/mdview){:target="\_blank"}. It started in May as a renderer and it's picked up a few things since, including a chat sidebar so I can get an agent to change the document while I'm reading it.

# Installation

On macOS it's in my Homebrew tap

```bash
brew tap owenrumney/tools
brew install --cask mdview
```

or if you have Go installed

```bash
go install github.com/owenrumney/mdview/cmd/mdview@latest
```

There are binaries for Linux, macOS and Windows on the [releases page](https://github.com/owenrumney/mdview/releases){:target="\_blank"} too.

# Usage

The simplest version renders the file once and opens it.

```bash
mdview README.md
```

There are a few flags for the other things I found myself wanting

```bash
mdview -w notes.md       # reload the browser when the file changes
mdview -c notes.md       # add a table of contents
mdview --light notes.md  # light theme, the default is dark
mdview --pdf notes.md    # write notes.pdf and open it
mdview --html notes.md   # write notes.html and open it
```

Give it a directory instead of a file and you get a file tree down the side as well, with live reload already turned on.

```bash
mdview docs
```

![mdview browsing a directory of Markdown](../images/mdview-directory.png)

# How it works

#### Rendering

The Markdown is handled by [goldmark](https://github.com/yuin/goldmark){:target="\_blank"}, which does most of the hard work. GitHub flavoured Markdown, footnotes, definition lists, front matter and syntax highlighting are all extensions that you turn on.

```go
md := goldmark.New(
	goldmark.WithExtensions(
		extension.GFM,
		extension.Footnote,
		extension.DefinitionList,
		highlighting.NewHighlighting(
			highlighting.WithStyle(chromaStyle),
		),
		&mermaidExt{},
		meta.Meta,
	),
	goldmark.WithParserOptions(
		parser.WithAutoHeadingID(),
	),
	goldmark.WithRendererOptions(rendererOpts...),
)
```

`mermaidExt` is the one I had to write. Left alone, a `mermaid` block is just another code block; the extension finds those blocks after parsing and swaps them for its own node, which renders as a `<pre class="mermaid">` for Mermaid to pick up in the browser.

```go
func (r *mermaidRenderer) render(w util.BufWriter, _ []byte, n ast.Node, entering bool) (ast.WalkStatus, error) {
	if !entering {
		return ast.WalkContinue, nil
	}
	mb := n.(*mermaidBlock)
	_, _ = w.WriteString(`<pre class="mermaid">`)
	template.HTMLEscape(w, mb.code)
	_, _ = w.WriteString("</pre>\n")
	return ast.WalkSkipChildren, nil
}
```

Mermaid itself is embedded in the binary with `go:embed`, so diagrams work offline. It does make the binary bigger, but I'd rather that than a page that needs a CDN to show me a flowchart.

Raw HTML in the document is left out unless you pass `--unsafe`, which is only meant for files you trust.

#### Live reload

With `-w` mdview runs a small HTTP server on localhost, on whatever port is free. `fsnotify` watches the file and the page listens on a server-sent events endpoint; when the file changes the server sends a `reload` event and the page refreshes itself.

The only thing to watch out for is that a lot of editors don't write to your file, they write a new one and rename it over the top. The watch goes with the old file, so mdview watches the parent directory as well and adds the file back when it sees a remove or a rename.

```go
if ev.Has(fsnotify.Remove) || ev.Has(fsnotify.Rename) {
	time.AfterFunc(50*time.Millisecond, func() { _ = w.Add(target) })
}
```

#### PDFs

I didn't want to write a PDF renderer, so `--pdf` finds a Chromium based browser on your machine and runs it headless with `--print-to-pdf`. You need Chrome, Chromium, Edge or Brave installed for that one, but the diagrams are included and the headings turn into PDF bookmarks.

# The chat sidebar

Reading a document usually ends with me wanting to change something in it. That meant going back to the terminal and describing which paragraph I was on about, eg; "the second bit under Request flow, make it clearer".

With `--chat` the agent sits next to the page instead.

```bash
mdview --chat docs/guide.md                      # Pi
mdview --chat --chat-agent claude docs/guide.md  # Claude Code
```

You select some text, it gets attached to your next message along with the heading it's under, and you ask for what you want. The agent edits the Markdown file directly and the page reloads with the change in it.

![mdview with some text selected and attached to the chat](../images/mdview-chat-selection.png)

There's not a lot to it. mdview starts the agent once and keeps it running, passing JSON messages back and forth over stdin and stdout, so it remembers the earlier messages and you're not waiting for it to start up every time. For Claude that's the normal `claude` command with a few flags

```go
args := []string{
	"-p",
	"--input-format", "stream-json",
	"--output-format", "stream-json",
	"--verbose", // required by Claude Code when --print uses stream-json output
	"--append-system-prompt", mdviewSystemPrompt(path),
}
```

and the selection is just text in the prompt.

It uses the Claude Code login you already have. mdview removes `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` from the environment before it starts the process, otherwise having one of those set would quietly move you on to API billing. It doesn't give Claude any extra permissions either, so if your settings don't allow edits then it can answer questions but it can't change the file.

Live reload needed a tweak for this. The agent saves the file part way through its turn, and reloading at that point would throw away the reply you're waiting for; so while the chat is busy the reload is held back until the answer is in.

```js
window.MDVIEW_REQUEST_RELOAD = function () {
  if (window.MDVIEW_CHAT_BUSY) {
    window.MDVIEW_RELOAD_DEFERRED = true;
    return;
  }
  location.reload();
};
```

The conversation is kept in the browser's session storage, so it's still there after the refresh.

It's experimental, and the edits go straight into your file with no undo, so commit first if you want an easy way back.

#### Cleaning up after itself

Closing a browser tab doesn't stop the server behind it. I found four mdview processes that had been running for weeks, each of them holding on to a `claude` process of its own...

Now it counts the pages connected to the events endpoint and shuts down when there hasn't been one for 30 minutes. You can change that with `--idle`, or use `--idle 0` to keep it up.

# Wrap Up

It hasn't escaped me that VS Code has a Markdown preview built in, and that GitHub will render the file if I just push it. I still reach for mdview though.

- it's one command from the terminal I'm already in
- it works on a whole folder of docs
- diagrams work without a network or a plugin
- I can select the bit I don't like and ask for it to be fixed
- it was interesting

It's MIT licensed and on [GitHub](https://github.com/owenrumney/mdview){:target="\_blank"}; issues and PRs welcome.
