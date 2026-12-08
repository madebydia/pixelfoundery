# Pixel Foundery

**Your kid can build apps before they can read.** This is the tool that makes it easy.

Single HTML file. No frameworks. No dependencies. Fork it, open it, pick an age + interest + project type, and get a ready-to-paste prompt that produces a working app in any AI chatbot.

## Quick Start

```
git clone https://github.com/madebydia/pixelfoundery.git
open index.html
```

That's it. Pick your kid's age, what they love, what to build. Copy the prompt. Paste into Claude / ChatGPT / Gemini. Build together.

## What's Inside

25+ handcrafted prompt templates across 6 categories:

| Category | What it builds |
|----------|---------------|
| 🎮 Game | Tap-to-jump, catch, whack-a-mole, memory, racing |
| 📖 Story | Choose-your-own-adventure, interactive storybooks, character creators |
| 🎨 Art | Finger painting, pixel art, stamp tools, coloring pages |
| 🔬 Science | Color mixing, plant growing, weather sim, physics playground |
| 🧮 Math | Counting, shapes, bigger/smaller, addition, patterns |
| 🎵 Music | Drum machine, piano, sound mixer, rhythm games, melody maker |

Every prompt produces a **single-file HTML project** — touch-friendly, sound effects via Web Audio API, no reading required, themed to whatever your kid is obsessed with right now.

## Two Versions

**This repo** — The static, forkable, zero-dependency version. 25+ templates, works offline, runs anywhere.

**[madebydia.com/pixelfoundery](https://madebydia.com/pixelfoundery)** — The live version. Fully static and offline: it serves the same curated prompt templates with **no AI calls** (the earlier AI-backed generation was removed 2026-11 along with a hardcoded API key).

## How it works

1. **Age** — Select your kid's age (2–5)
2. **Interest** — What they're obsessed with (trucks, dinosaurs, space, animals, etc.)
3. **Project type** — Game, story, art tool, science experiment, math puzzle, or music maker
4. **Generate** — Copy the prompt, paste into any AI, build together

Every generated prompt produces a single-file HTML project with:
- Touch-friendly controls for small hands
- Sound effects via Web Audio API (no external files)
- Age-appropriate difficulty and pacing
- Themed to whatever your kid loves right now

## Why

Parents want to build with their kids using AI but don't know what to ask for. "Make me a game" gets you something generic. "Make me a tap-to-jump game themed around construction vehicles for a 3-year-old with celebratory confetti every 5 stars and Web Audio API sound effects" gets you something your kid actually plays for an hour. Pixel Foundery bridges that gap.

## Tech

- Single HTML file, zero dependencies, no AI calls anywhere (the live site was
  de-AI'd in Nov 2026: the dead generation endpoint and a hardcoded API key
  were removed — keep it fully static and never reintroduce keys into page
  source)
- 25+ prompt templates across 6 categories
- Dark mode via `prefers-color-scheme`
- Mobile-first, fully responsive
- Plausible analytics (added Nov 2026)
- Live on GitHub Pages at [madebydia.com/pixelfoundery](https://madebydia.com/pixelfoundery)
  — branch-based Pages from `main`, no workflow file, no CNAME

## History / naming gotcha

This repo was formerly named **`pixelfoundery.com`** (and even earlier hosted
at its own domain, which is gone). The GitHub Pages path follows the repo
name, so the canonical URL is `https://madebydia.com/pixelfoundery/`. Old
`/pixelfoundery.com/` URLs redirect via GitHub, but canonical/og:url/README/
llms.txt must all use the new path — don't reintroduce the old one.

## Links

- **Live site:** [madebydia.com/pixelfoundery](https://madebydia.com/pixelfoundery)
- **Newsletter:** [Raising Pixels](https://raisingpixels.dev)
- **Kid's games:** [madladstudios.com](https://madladstudios.com)
- **More project ideas:** [toddlerlabs.com](https://toddlerlabs.com)

Built by [@madebydia](https://x.com/madebydia)
