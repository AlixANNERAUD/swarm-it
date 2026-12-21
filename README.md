# SWARM IT

A browser game about rage coding. You are a streamer. You yell at a swarm of AI agents, and they build a small platformer live on stream. The louder you yell, the faster they work and the more they hallucinate. So, professional software engineering.

Play the prototype: https://alixanneraud.github.io/swarm-it/

![The prototype during a meltdown](docs/screenshot.png)

## Status

This repository contains a throwaway prototype in plain JavaScript: `prototype/index.html`. Its purpose is to find out what is funny. The final game will use Rust compiled to WebAssembly.

## How to play

- Type prompts. Capital letters, `!!!` and swearing raise your tilt. High tilt makes the agents fast, and it makes them hallucinate bugs.
- Type `commit` calmly (no capitals, no `!`, tilt under 40%) to save the features. A meltdown at 100% tilt deletes everything that is not committed.
- Pick an AI provider. Each one has a price, a speed and a bad habit.
- Use side hustles when money runs low. They all cost you something.
- Goal: commit all 13 features, then type `ship` calmly with at most 3 known bugs, before the 12 minute deadline.
- You lose if the deadline passes, if your money goes below -$1000, or if fewer than 20 viewers stay.

## Run the prototype locally

Open `prototype/index.html` in Chrome or Firefox. No build step is necessary.

- Turn the sound on.
- The microphone feature is optional. The browser asks for permission when you click "Enable screaming".

## Publication

The workflow `.github/workflows/pages.yml` publishes the `prototype` directory to GitHub Pages on each push to `main`.

## Licence

No licence is selected yet. Until the author selects one, all rights are reserved.
