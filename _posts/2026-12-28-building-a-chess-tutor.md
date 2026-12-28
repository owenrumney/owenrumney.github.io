---
layout: post
title: Building a Chess Tutor
date: 2026-12-28 00:00:00

description: A self-hosted chess bot that stops the game when I make a mistake and makes me find the better move
tags: [chess, typescript, docker, raspberry-pi, stockfish, maia]
categories: [Programming]
twitter_text: A self-hosted chess bot that stops the game when I make a mistake and makes me find the better move
---

# The Brief

I play 10 minute rapid games on chess.com and I have two problems; I make rushed mistakes and I don't remember openings.

What I wanted for the first one was something that stops me at the moment I make the mistake, tells me what the problem is without giving me the answer, and makes me find a better move before I can carry on. Then it should bring the same position back a few days later to see if any of it stuck. For the openings I wanted much the same thing, a few lines that keep coming back until I can play them from memory.

So I built [Chess Tutor](https://github.com/owenrumney/chess-tutor){:target="\_blank"}. It's open source, it's for one player and it runs on the Raspberry Pi with everything else.

![A game paused after a mistake](../images/chess-tutor-pause.png)

# The Solution

It's a TypeScript app with a small Node server behind it. The server stores the games and drills as JSON files and checks my chess.com games; the bot and the engine for live play both run in the browser, so the Pi isn't doing much while I'm playing.

#### The opponent

Stockfish is the obvious choice for a bot but it's not a great one to practise against. You can turn the strength down, but it doesn't make the kind of mistakes that a person at my level makes.

[Maia-3](https://huggingface.co/UofTCSSLab/Maia3-79M){:target="\_blank"} from the University of Toronto is trained to predict the move a human would play at a given rating, which is exactly what I was after. There is a 46MB ONNX version of the 23M model, and ONNX Runtime will run that in a web worker.

You give it the board and a rating and it gives you a score for every move. I turn the legal ones into probabilities and pick one at random using those as the weights, rather than always playing the most likely move.

```ts
export function sampleMove(policy: MoveChance[], random = Math.random()): string {
  let left = random
  for (const { uci, p } of policy) {
    left -= p
    if (left <= 0) return uci
  }
  return policy[policy.length - 1].uci
}
```

The ratings needed a bit of work because Maia's numbers don't line up with chess.com rapid. I fitted the mapping on about 900 moves by real opponents rated between 600 and 1200, and it came out as a one liner.

```ts
// Fitted on real opponents' moves: chess.com rapid 700 best matches Maia 1100, and 1120 matches 1420.
export const maiaRating = (rating: number) => Math.round(1100 + 0.75 * (rating - 700))
```

Above 1200 it's an estimate, so take the higher bot ratings with a pinch of salt.

#### Spotting the mistake

Stockfish does still have a job, it's the judge. After each of my moves it evaluates the position before and after, and if I've lost too much the game pauses.

"Too much" is measured in win chance and not in pawns. Dropping a knight in a level game is a disaster; dropping one when you're already a queen up mostly isn't, and I don't want the game stopping for it.

```ts
export function winPercent({ cp, mate }: Evaluation): number {
  const score = mate === null ? Math.max(-1000, Math.min(1000, cp)) : mate > 0 ? 1000 : -1000
  return 100 / (1 + Math.exp(-0.00368208 * score))
}
```

Going from level to three pawns down costs about 25 points. Going from nine pawns up to six pawns up costs about 6. The default is to pause at 15 points, and you can change that to 10 or 22.

The first search is quick, 400ms before the move and 300ms after, so to avoid being stopped for nothing a longer search has to agree before it pauses.

There's a second kind of pause for drift, where no single move is bad enough to trigger it but the small mistakes in the last six moves add up to 20 points or more.

#### Explaining the mistake

An engine will tell you that a move is bad and what the best reply is; it won't tell you what you failed to look at. That's the bit I needed.

There's no LLM in here, it's a set of fixed rules that compare the board before and after the move. Did I move to a square they attack? Was the piece guarding something? Was it blocking a line? Each one has a name and a question to ask yourself next time.

```ts
export const HABITS: Record<Miss, { name: string; ask: string }> = {
  square: { name: 'Moved to a square they attack', ask: 'What attacks the square I am moving to?' },
  guard: { name: 'Moved a guard away', ask: 'What does this piece protect now?' },
  line: { name: 'Opened a line', ask: 'What is behind this piece if I move it?' },
  threat: { name: 'Left a piece under attack', ask: 'Which of my pieces do they attack right now?' },
  // ...
}
```

Rules are quick, they give the same answer every time and I can write tests for them. When none of them fit it falls back to saying that the problem comes some moves later, which isn't the most helpful but it is at least honest...

#### Drills

Every blunder and missed chance becomes a drill. You get the position, you're told you went wrong here and you have to find something better. Get it right with no help and it comes back after 1 day, then 3, then 7; solve it that fourth time and it's learned. Need a hint and it goes back to the start.

![A solved drill](../images/chess-tutor-drill.png)

You can also give it a chess.com username, no password needed because it only reads public games. It goes through the last 50 rapid games with Stockfish and makes drills out of those too, so there's something to work on before you've played a single game against the bot. That takes about 12 minutes on a Pi 5 and about a minute on a fast laptop.

#### Openings

This is for the other half of the problem, and it works in a similar way. There are three rounds for a new line; follow the arrow, play it from the reason, then play it from memory. If chess.com is connected then the lines that cost you the most points are at the top of the list.

![The openings list](../images/chess-tutor-openings.png)

#### Exam games

The obvious risk with all this is getting good at chess with a safety net and nothing else. An exam game has no pauses and no warnings, you go through the mistakes at the end, and the Progress page compares the two.

![The Progress page](../images/chess-tutor-progress.png)

# Running it

You need Docker and a password of 12 characters or more.

```bash
git clone https://github.com/owenrumney/chess-tutor.git
cd chess-tutor
cp .env.example .env   # then set PASSWORD in .env
mkdir -p data
docker compose up -d --build --wait
```

Then open `http://localhost:8087`. The first build downloads the Maia model so give it a minute.

If you want it available outside your own network then put it behind a reverse proxy with HTTPS; there is an example nginx config in the repo, and I wrote up how I do the [certificates with certbot](/update-cert-with-certbot/) a while back.

# Conclusion

It hasn't escaped me that chess.com already has bots, puzzles and a game review, and that I could have spent the time playing chess...

- the drills are my own mistakes and not somebody else's puzzles
- it stops me at the mistake and not ten minutes later
- the games and the data stay on my Pi
- it was interesting

Whether it makes me any better is a different question, I'll let you know. The code is [on GitHub](https://github.com/owenrumney/chess-tutor){:target="\_blank"} under the AGPL; issues and PRs welcome, and new opening lines especially.
