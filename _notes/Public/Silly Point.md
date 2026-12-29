---
title: Silly Point — building a cricket game with AI
feed: show
date: 29-12-2026
---

I spend my working days helping teams bring AI into how they build software. I wanted to see what it could do with a project of my own, start to finish. So I set it a challenge: build a 3D cricket game that teaches the names of the fielding positions.

**[Play Silly Point](https://snowmonkeylab.github.io/silly-point/)**

[![Silly Point: a 3D cricket ground with fielders set around the pitch](/assets/img/silly-point.jpg)](https://snowmonkeylab.github.io/silly-point/)

###### What it is
You learn the field in the nets, one group of positions at a time, and you can't move on until you've got every position in the group right. Then you captain a side through real matches: win the toss, bat an innings, bowl an innings. Set your field where the batter will hit, and find the gaps when it's your turn to bat. There are four levels, from a village green up to The Ashes, and the players have names like Duncan Duck and Norm No-ball.

###### How it was built
I didn't write a line of code. I built it with Claude, entirely in conversation: I described what I wanted, played what came back, and said what felt wrong. The game is around a thousand lines of three.js, with synthesised bat and crowd sounds, a camera that follows the ball, and saved progress.

What surprised me was how much of the work was judgement rather than code. The AI could build anything I asked for, but it couldn't tell what felt right to someone who knows cricket. A few examples of my feedback:

- **"A batter wouldn't deliberately hit at the slips."** They only would if the slips were empty. The fix took a minute once I'd said it.
- **"Gully comes up far too often."** It was the answer in a third or more of the questions. Now it's closer to one in twenty.
- **"The bat sounds like metal."** It was rebuilt to sound like willow.
- **"I get out far more often than the computer does."** That was true, and the AI checked it by having bots play simulated matches before rebalancing.

That last point is where it really earned its keep. Every time we tuned the difficulty, it played hundreds of simulated matches to check the balance, and it tested the game on phone-sized screens before handing it back. It did the heavy lifting, and I did the steering.

###### What I took away
The AI isn't the expert in what you're building. You are. It moves incredibly fast, but quality depends on someone who knows the domain saying "no, not like that". That's the same lesson I keep seeing at work, and building a cricket game was a fun way to prove it to myself.

The source is on [GitHub](https://github.com/snowmonkeylab/silly-point).
