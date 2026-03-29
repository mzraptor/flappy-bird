# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Git Workflow

After every meaningful code change: commit locally with a clean, descriptive message and push to GitHub.

```bash
git add <file>
git commit -m "Short imperative summary of what changed"
git push
```

- Remote: `origin` → https://github.com/mzraptor/flappy-bird
- Branch: `main`
- No separate build, lint, or test step — this is a single static HTML file.

## Architecture

The entire game is a single file: `flappy_bird.html`.

**Structure within the file:**
- **CSS** (`<style>`) — dark theme, canvas centering, score display.
- **Canvas setup** — 400×600px canvas, 2D context.
- **Config constants** — gravity, jump velocity, pipe dimensions/speed/spawn interval all at the top of the `<script>` block for easy tuning.
- **State** — `bird`, `pipes`, `particles`, `score`, `best`, `frame`, `state` (`idle` | `playing` | `dead`).
- **Game loop** — `requestAnimationFrame`-driven `loop()` calls `update()` then a series of `draw*()` functions each frame.
- **Input** — keyboard (`Space`/`ArrowUp`), mouse click, and touch all call the same `jump()` function.
- **Collision** — AABB between bird circle and pipe rectangles, checked every frame in `update()`.
- **Particles** — on-death burst stored in the `particles` array, updated and drawn each frame.
