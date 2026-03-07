# Code Review: feedback_runner

## Overview

A Processing-based generative art project that creates interactive psychedelic visual feedback effects. Users control a visual element via mouse/keyboard, layering transformed frames with blend modes to produce emergent patterns.

## Strengths

- Good grasp of Processing API (blend modes, `PVector`, pixel manipulation)
- Correct `pushMatrix`/`popMatrix` discipline
- Proper physics simulation structure in `Particle.pde`
- Iterative development mindset with creative problem-solving

## Issues

| Issue | Priority | Location |
|-------|----------|----------|
| Mouse lock bug: `if (mouseX>0)` sets engaged flag but never resets it — keyboard input permanently disabled after first mouse move | High | `feedback_runner.pde:48` |
| `PImage` recreated every frame (~60x/sec) causing unnecessary memory churn | High | `drawFeedbackLayer()` |
| Dead code: `Particle` class fully implemented but `runParticle()` is never called | Medium | `Particle.pde`, `feedback_runner.pde` |
| 14 global variables with hidden state mutations inside drawing functions | Medium | `feedback_runner.pde:1-14` |
| Magic numbers throughout (`40`, `1.05`, `-50`, `16`, etc.) with no documentation | Medium | Multiple locations |
| Commented-out experiment code left scattered throughout | Low | Multiple locations |
| Incomplete features: zoom/pan TODOs abandoned, keyboard constraints unfinished | Low | `README.md`, source |

## Key Bugs

### 1. Mouse Engagement Lock

The most impactful bug. Once the mouse moves, keyboard controls (`u/d/l/r`) are permanently disabled:

```java
// Line 48 — sets true, never resets to false
if (mouseX > 0) mouseEngaged = true;
```

**Fix:** Reset `mouseEngaged` when the mouse leaves the window, or replace with a `mousePressed` check.

### 2. PImage Memory Churn

`drawFeedbackLayer()` likely calls `get()` every frame, creating a new `PImage` object each tick.

**Fix:** Allocate the `PImage` once in `setup()` and reuse it each frame.

## Structural Observations

- `Particle.pde` is complete but unused — wire it up or remove it to avoid confusion
- Drawing functions mix rendering with state mutations, violating separation of concerns
- Magic numbers like `1.05` (zoom factor?), `40` (step size?), `-50` (offset?) should be named constants

## Recommendations

1. **Fix the mouse lock bug** — add a reset condition or use `mousePressed` instead
2. **Hoist PImage allocation** out of `drawFeedbackLayer()` and into `setup()`
3. **Extract constants** — replace magic numbers with descriptively named variables
4. **Decide on Particle** — implement it or delete it; dead code adds confusion
5. **Separate update from draw** — use an `update()` pattern to move state mutations out of drawing functions

## Assessment

Solid creative instincts with good Processing API knowledge (Advanced Beginner / Early Intermediate level). The visual feedback concept is well-executed. Main areas for growth: state management discipline, removing dead/abandoned code, and separating rendering logic from state updates.
