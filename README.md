# SWARM IT

A browser game about rage coding. You are a streamer. You yell at a swarm of AI agents, and they build a small platformer live on stream. The louder you yell, the faster they work and the more they hallucinate. So, professional software engineering.

Play the prototype: https://alixanneraud.github.io/swarm-it/

![The prototype during a meltdown](docs/screenshot.png)

## Status

This repository contains a throwaway prototype in plain JavaScript: `prototype/index.html`. Its purpose is to find out what is funny. The final game will use Rust compiled to WebAssembly.

## Run the prototype locally

Open `prototype/index.html` in Chrome or Firefox. No build step is necessary.

- Turn the sound on.
- The microphone feature is optional. The browser asks for permission when you click "Enable screaming".

## Publication

The workflow `.github/workflows/pages.yml` publishes the `prototype` directory to GitHub Pages on each push to `main`.

## Licence

No licence is selected yet. Until the author selects one, all rights are reserved.
