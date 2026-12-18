---
layout: post
title: From Watchtower to Herdr
date: 2026-11-28 00:00:00

description: Building somewhere to work with coding agents, and why it ended up as config for someone else's terminal
tags: [ai, agents, claude, developer-tooling, herdr]
categories: [Programming]
twitter_text: Building somewhere to work with coding agents, and why it ended up as config for someone else's terminal
---

# The Brief

I do most of my work with Claude and Codex now and I like them in the terminal; that's where they work best for me and I don't want to swap them for a chat window in someone's IDE. What I do want is everything around them. Sub-agents reviewing the work before anyone else sees it, chatting with the team about PRs, knowing which PRs are waiting on me, keeping track of the design documents the work is being built from.

I've had three goes at building that myself this year, and where I've ended up isn't really a tool at all; it's a folder of config for [Herdr](https://herdr.dev/){:target="\_blank"}.

# How I got here

#### Watchtower

Watchtower started as a dashboard for my Claude Code and Pi sessions, a terminal view of what the agent was doing live; commands, time sinks and what the session had cost so far.

![The Watchtower terminal dashboard](../images/watchtower-dashboard.png)

It didn't stay a dashboard for long. It grew its own model harness, a Docker sandbox for the tools to run in, a daemon and a web portal with a session browser and a spend page broken down by repo, model and provider.

![Watchtower sessions in the web portal](../images/watchtower-sessions.png)

![Watchtower spend dashboard](../images/watchtower-spend.png)

I even had it packaged as a Homebrew cask, ready for the day other people would want to install it; I had big plans for Watchtower that never quite came off...

Two bits of it have outlived it though. `/distill` turned the decisions from a session into a private Markdown wiki, and I've carried that wiki forward through everything since. The other is [mdview](https://github.com/owenrumney/mdview){:target="\_blank"}, a small CLI I wrote alongside it that renders Markdown in the browser with Mermaid diagrams and live reload. Watchtower had a skill so the agent could open a document in mdview for me, and it later got an experimental chat sidebar so I could ask Pi about whatever I was reading.

```bash
mdview --chat docs/guide.md
```

![mdview with the chat sidebar](../images/mdview-chat.png)

mdview is public and still going; of all the bits I built along the way it's probably the one that worked best.

#### sow

The next idea was something more like an IDE, built around the tooling Watchtower had started. I could have reworked Watchtower into that but code is so cheap now that starting fresh just made more sense, so I did, and called it sow; **S**on **o**f **W**atchtower.

sow was built around the change rather than the session. You write a design document, an agent builds from it, and you review what it did in the browser.

```bash
sow create --linear FIX-623   # a design document, and a worktree to build it in
sow                           # review the branch
sow done                      # finished: stop the server, remove the worktree
```

It also dropped Watchtower's own harness and ran on my Claude subscription, so I wasn't maintaining a model loop any more. I made it public for a little while, and it turns out Son of Watchtower is only funny to me...

#### ade

So sow became ade, an **A**gentic **D**evelopment **E**nvironment, and this is where the review side got serious. Reviewers got briefed with the PR description and the ticket, findings only got filed if the diff itself proved them, and there was a quiz that asked me questions about my own branch before it went to anyone else. It also got an agent bus, so my agents could tell a colleague's agents that a PR was ready, approved or had comments.

![The ade app](../images/ade-app.png)

There was a VS Code extension too, so I could review a branch and reply to comments on a diff without leaving the editor.

![ade as a VS Code extension](../images/ade-vscode.png)

It worked, but I'd ended up building a whole app around the terminal when the terminal was the bit I actually liked, and I was the one maintaining all of it.

# Herdr

Herdr gives me terminals, spaces, tabs and a command palette, and lets you add your own panels as mods. That's exactly the split I wanted; the agents stay in real terminals and the bells and whistles go round the outside.

With enough mods it stopped looking much like Herdr out of the box, so the window title now says ADE II. Spaces down the left, including ones on my other machines, and the review panel in the middle; here a staff-reviewer sub-agent has raised a finding, and a second pass has checked it against the code and marked it wrong before I wasted any time on it.

![ADE II, Herdr with my mods](../images/ade-ii-herdr.png)

My setup lives in a repo called `ade-config`, which is just Herdr's config folder.

```
ade/          the long-lived Ade assistant
agents/       sub-agent definitions (architect, staff-reviewer, tester...)
bus/          agent bus settings
hooks/        a prose checker
keys.json     key bindings
layouts/      the ADE layout
mods/         the panels
programs.json the agents and tools I can launch
review/       the review procedure
```

Most of what ade did as an app is now a mod; my day, the PR review panels, the agent bus, Linear issues, usage limits, worktrees, new sessions. A mod is a `mod.json` saying where it lives and what goes in the palette, and a `main.js` that renders it.

The smallest useful one is private mode, which masks the space, agent and branch names in the chrome so I can take a screenshot without leaking what I'm working on.

```json
{
  "place": "none",
  "title": "Private mode",
  "overlay": { "kind": "popup", "width": 240, "height": 44 },
  "palette": [
    { "title": "Private mode: toggle", "command": "mod.open", "args": { "name": "private-mode" }, "words": "screenshot share hide mask names redact" }
  ]
}
```

```js
import { View, div } from "gpui-kit";
import { shared, setShared, notify, closeOverlay, props, theme, checking } from "herdr";

export default class PrivateMode extends View {
  init(_props, cx) {
    this.on = Boolean(shared("ade.private"));
    if (checking()) return;
    this.on = !this.on;
    setShared("ade.private", this.on);
    notify({
      title: this.on ? "Private mode on" : "Private mode off",
      body: this.on ? "Names in the sidebar, tabs and status bar are masked. Terminal text is not." : "Names are back.",
      level: "info", timeout: 3000,
    });
    cx.timer.after(50, () => { if (props()?.overlay) closeOverlay(props().overlay); });
  }

  render() {
    const t = theme();
    return div().size_full().flex().items_center().justify_center().bg(t.popover).text_size(12).text_color(t.foreground)
      .child(this.on ? "Private mode on" : "Private mode off");
  }
}
```

The other mods read the shared `ade.private` value and mask their own names, so one toggle covers the lot.

#### Ade, the assistant

The newest piece is Ade itself, a long-lived Claude session in its own terminal with a little robot in the tab bar. It watches; it doesn't work. Events from the agent bus arrive as a single line,

```
<bus-event type="agent:pr-approved" from="bob@example.com" pr="https://github.com/example/infra/pull/123"/>
```

and Ade looks the PR up and tells me what to do about it; review this now, these comments belong to that space, this one is green and ready to merge. The rules in its `CLAUDE.md` are fairly strict - it never types into another terminal and never acts outward, no merges, comments or approvals. It recommends and I do. Anything it reads, a PR body or another agent's screen, is treated as data and not instructions; if a `<bus-event>` turns up inside a file it's just text.

# Wrap Up

It hasn't escaped me that each version threw away more of what the last one built. Watchtower had its own model loop and a Docker sandbox and a daemon, and now I'm writing mods for someone else's terminal with a JSON file of key bindings...

I don't think any of it was wasted though.

- the wiki from Watchtower is still going
- mdview is still going, and public
- the review flow from sow and ade is what the review mods are built from
- I know a lot more about what I actually want than I did when I started
- it was interesting
