---
layout: post
title: Write a Language Server, Not an Extension
date: 2026-12-18 00:00:00

description: Why I stopped writing editor extensions and moved the logic into a language server
tags: [go, lsp, developer-tooling]
categories: [Programming]
twitter_text: Why I stopped writing editor extensions and moved the logic into a language server
---

# The Brief

For about eighteen months at Aqua I looked after the VS Code and JetBrains extensions for Trivy. Two separate codebases, and between them they got to over 90,000 installs so plenty of people were getting use out of them.

Two codebases means everything happens twice. A feature gets built twice, a bug gets fixed in one and sits in the other because the logic is arranged slightly differently and the fix won't transplant cleanly. Over time the two drift apart and you don't notice; eventually someone raises an issue and you can't remember which of the two behaviours was the one you actually meant.

Then I went to Infracost and did exactly the same thing again. Two extensions, two codebases. In fairness that's just how these start, you write the one your users are asking for and the second one turns up later as a separate job.

# The Options

There are a handful of ways out of it.

- share a TypeScript core between the extensions
- generate the editor specific code from one definition
- accept the duplication and keep on top of it
- move the logic into a language server

A shared core works nicely for VS Code and does nothing at all for JetBrains, unless you fancy running Node inside it; that's a lot of process management for not much return.

Code generation can work. You end up maintaining a generator though, and a generator is harder to debug than the things it generates.

Accepting the duplication is the honest answer and for something small it's the right one. If all you're doing is shelling out to a binary, parsing the JSON and showing squiggles, writing that twice is cheaper than any abstraction you'd put in front of it.

What killed it for me was the direction of travel; the feature list kept growing and so did the editor list, and every addition multiplied against both.

# The Solution

Earlier this year I moved the Infracost extensions onto a shared Language Server Protocol backend. That took three weeks across about 25,000 installs, with a common CLI architecture underneath.

The three weeks isn't really the interesting part. What matters is what happens afterwards; features ship once instead of twice, and the editors can't disagree with each other because there's nothing left for them to disagree about. The whole class of bug where the two integrations quietly drift doesn't get fixed, it stops existing.

The extension becomes a thin client. It starts a binary and forwards messages. There's still work in there for packaging, settings and getting the binary onto the machine, but the logic lives in one place.

It also stopped being a two editor question. We support vim, VS Code, JetBrains and Zed now and the later ones cost nowhere near what the first two did; once the server exists, adding a client is mostly packaging. I wouldn't have taken that on with separate codebases, it would have been four of them.

What LSP gives you over just sharing a library isn't really the code reuse. It's that the boundary is defined by somebody else, it's published, and every editor worth supporting has already written the other end of it.

# What it costs

This bit usually gets left out.

- you own a process lifecycle now. Your server starts, crashes, hangs, holds stale state and gets orphaned, on three operating systems. An in process extension doesn't have that failure mode at all
- debugging is harder. Two processes talking over JSON-RPC is more awkward to follow than a function call; it's why I ended up putting a debug UI into [go-lsp](https://github.com/owenrumney/go-lsp){:target="\_blank"}, watching the actual traffic is usually the quickest way to work out why a handler isn't firing
- parts of the spec are ambiguous and editors read them differently, so at some point you pick a behaviour and one client disagrees with you
- it's more work on day one. Noticeably more

If you've got one editor and no plans for a second, or a single feature and nothing else coming, then write the extension. You'd just be making work for yourself otherwise.

# go-lsp and the ones that followed

I wrote [go-lsp](https://github.com/owenrumney/go-lsp){:target="\_blank"} because I needed a language server and didn't fancy implementing JSON-RPC framing and capability negotiation again. Then I used it for [make-ls](https://github.com/owenrumney/make-ls){:target="\_blank"}, which is past 17,000 installs now, and after that goreleaser-ls, trivy-ls and some Tilt tooling.

None of those were expensive. The expensive one was the first, and it was expensive because it was also the library.

Editor integrations are reliably the first of several; if you've written one you'll write another, so it's worth building the thing that makes the next few cheap.

# Conclusion

The short version is that a language server costs more up front and less every day after, and the crossover arrives sooner than you'd think. Not at some distant scale, about the time you add a second editor or the first time two implementations of the same thing drift apart.

It hasn't escaped me that I could have avoided the whole problem by only ever shipping a VS Code extension, like a sensible person...

- the JetBrains users ask, and they're right to
- the vim and Zed users ask as well, and they're even more right
- doing it once and having it work everywhere is the entire point

If you want the practical side of it, I wrote up [building a language server in Go](/building-a-language-server-in-go/) back in March. A working server in about 80 lines, with the library handling the protocol grunt work.
