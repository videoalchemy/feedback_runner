# Detailed Code Analysis: feedback_runner

## Project Overview

A Processing sketch from June 2016 creating interactive psychedelic visual feedback art. The project evolved from what appears to have been a game concept ("went from game to psychodelic ride") into a pure visual experience.

---

## Coding Style Analysis

### Naming Conventions
- **Descriptive function names**: `drawFeedbackLayer()`, `drawTwirlingBaton()`, `drawUpDownOscillator()` - these clearly communicate intent
- **Variable naming is mixed**: Good (`baseLayer`, `mouseIsEngaged`, `rotVelocity`) alongside vague (`p`, `img`, `l`)
- **Adjustment suffix pattern**: `xAdjust`, `yAdjust`, `wAdjust`, `hAdjust` - consistent but could be more semantic

### Organization
- **Flat architecture**: All globals at top, setup, draw, then helper functions
- **Logical grouping**: Drawing functions grouped together
- **Separation of concerns**: Particle class in separate file (good instinct)

### Formatting
- **Inconsistent spacing**: Mix of `rotVelocity = 0.05` and `thetaOscillator += 0.02`
- **Comment style varies**: Block comments at top, inline comments throughout
- **Brace positioning**: Consistent K&R style

---

## Skill Assessment

**Level: Advanced Beginner / Early Intermediate**

You demonstrate understanding beyond basics but haven't yet internalized software engineering best practices. You're at the **exploratory creative coder** stage—focused on visual output over code architecture.

| Competency | Rating | Evidence |
|------------|--------|----------|
| Processing/P5 API | ★★★★☆ | Blend modes, pixel arrays, PVectors, transformations |
| Algorithm Design | ★★★☆☆ | Feedback loop concept, trigonometric oscillation |
| OOP Principles | ★★☆☆☆ | Particle class exists but underutilized |
| Code Organization | ★★☆☆☆ | Some structure, but globals dominate |
| Debugging/Iteration | ★★★★☆ | Commented-out experiments show iterative process |
| Mathematics | ★★★☆☆ | Sin waves, mapping, rotation—good foundation |

---

## Expert Patterns Identified

### 1. Pixel-Level Manipulation Understanding
```java
for (int i = 0; i < pixels.length; i++) {
    img.pixels[i] = pixels[i];
    baseLayer.pixels[i] = pixels[i];
}
```
Direct pixel access shows understanding of how Processing handles image data at a low level.

### 2. Transform Stack Discipline
```java
pushMatrix();
translate(width/2, height/2);
rotate(.0001*millis());
// ... drawing code ...
popMatrix();
```
Proper push/pop matrix usage prevents transformation leakage—a common pitfall you've avoided.

### 3. Physics-Based Animation
```java
velocity.add(acceleration);
location.add(velocity);
```
Understanding of Euler integration for particle physics. This is the correct pattern.

### 4. Blend Mode Layering
```java
blendMode(BLEND);
// layer 1...
blendMode(DIFFERENCE);
// layer 2...
blendMode(BLEND);
```
Strategic blend mode switching for visual complexity shows experimentation maturity.

### 5. Value Mapping and Constraining
```java
rotVelocity = map(location.x, 0, width, -2.5, 2.5);
rotVelocity = constrain(rotVelocity, -.3, .3);
```
Proper use of `map()` followed by `constrain()` is textbook Processing—good instinct.

---

## Novice Patterns Identified

### 1. Dead Code / Unused Implementations
```java
Particle p;  // declared globally
p = new Particle(new PVector(width/2, height*.2));  // instantiated

void runParticle() {  // defined but NEVER CALLED
  p.run();
```
**Problem**: `runParticle()` is never invoked in `draw()`. The Particle class is cargo-culted—imported but non-functional.

### 2. Magic Numbers Throughout
```java
ellipse(location.x, location.y, 40, 40);  // why 40?
ellipse(batonLength, 0, 16, 16);          // why 16?
image(baseLayer, ..., width*(1.05), height-50);  // why 1.05? why -50?
```
**Problem**: These values are tuned by trial-and-error with no documentation. Future you won't remember why.

### 3. Excessive Global State
```java
Particle p;
boolean saveFrameIsOn = false;
boolean mouseIsEngaged = false;
PImage baseLayer;
PVector location;
PVector mouse;
float angle = 0;
float rotVelocity = 0.05;
float thetaOscillator = 0;
float batonLength = 150;
float xAdjust = 0;
float yAdjust = 0;
float wAdjust = 0;
float hAdjust = 0;
```
**14 global variables** for a 178-line program. This creates hidden dependencies and makes the code harder to reason about.

### 4. Primitive Boolean Logic
```java
boolean isDead() {
    if (lifespan < 0.0){
      return true;
    }
    else {
      return false;
    }
}
```
**Should be**: `return lifespan < 0.0;`

### 5. Inefficient Object Creation in Draw Loop
```java
void drawFeedbackLayer() {
  PImage img = createImage(width, height, ARGB);  // NEW IMAGE EVERY FRAME
```
Creating a new `PImage` every frame (~60 times/second) causes unnecessary memory allocation and garbage collection pressure.

### 6. Commented-Out Code Left in Production
```java
//image(baseLayer, location.y-(1/(location.y+1)), location.x, width*1.1, height);
//translate(width/2, height/2);
//println("location.x: " + location.x + "  location.y:  " + location.y);
```
Multiple commented experiments scattered throughout. This is debug archaeology, not documentation.

---

## Patterns Needing Improvement

### 1. The `l.get()` Anti-Pattern
```java
Particle(PVector l){
   location = l.get();
```
- Variable named `l` (lowercase L) is visually ambiguous with `1`
- `.get()` is deprecated in modern Processing—use `.copy()` instead

### 2. Mouse Engagement Detection
```java
if (mouseX > 0) {
    mouseIsEngaged = true;
}
```
This only checks if mouseX > 0, but never sets `mouseIsEngaged` back to false. Once engaged, always engaged.

### 3. Keyboard Control Mapping
```java
if (key == 'u') {
    yAdjust-=1;
} else if (key == 'd') {
```
Using 'u/d/l/r' for up/down/left/right instead of arrow keys is counterintuitive. Your TODO acknowledges this!

### 4. Division Protection Pattern
```java
mouse.y-(1/(mouse.y+1))
```
The `+1` prevents division by zero, but the formula is opaque. What does dividing 1 by (mouse.y+1) achieve visually? This needs a comment or extraction to a named function.

### 5. State Mutation Inside Drawing Functions
```java
void drawTwirlingBaton() {
  // ... drawing code ...
  rotVelocity = map(...);   // MUTATION!
  angle += rotVelocity;     // MORE MUTATION!
}
```
Drawing functions should draw, not update state. This violates separation of concerns.

---

## Key Weaknesses

| Weakness | Impact | Location |
|----------|--------|----------|
| No constants/configuration | Hard to tune | Lines 26, 102-103, 120-121, 133, 134 |
| Memory allocation in loop | Performance | Line 75 |
| Abandoned features | Code rot | `runParticle()`, Particle class |
| No input validation | Edge cases | Keyboard handler |
| Tight coupling | Unmaintainable | Mouse position → multiple effects |

---

## The Narrative: A Story from the Comments

Reading your comments reveals an **evolving creative journey**:

### Chapter 1: Ambition (The TODO List)
```
- [] map baton rotation to location.x    ← partially done!
- [] make arrows the controllers         ← still using letters
- [] constrain controlls                 ← typo preserved, unfulfilled
- [] perlin noise the width, height, rotation  ← never attempted
- [] mousePressed changes ellipse color and clears background  ← abandoned
- [] easing such that arrow controls aren't sticky  ← recognized UX issue
```
You started with a **game vision**: a controllable ellipse navigating a feedback world. The TODO list shows you wanted polish—easing, constraints, Perlin noise for organic feel.

### Chapter 2: Exploration (The Commented Experiments)
```java
//image(baseLayer, location.y-(1/(location.y+1)), location.x, width*1.1, height);
//translate(width/2, height/2);
//translate(location.x, location.y);
```
These aren't dead code—they're **archaeological layers**. You tried centering on location, then on mouse, then on screen center. Each comment is a road not taken, preserved for potential revisiting.

### Chapter 3: The Pivot (Git History)
```
"went from game to psychodelic ride"
```
This commit message is the story's climax. You **abandoned the game mechanics** and embraced the emergent visual chaos. The `runParticle()` function—never called—is the ghost of the game that could have been.

### Chapter 4: The Artist Emerges
```java
blendMode(DIFFERENCE);
image(baseLayer, width-mouseX-(1/(mouseY+1)), height-mouseY, width*(.8), height*(.9));
```
The math becomes intuitive rather than planned. `width-mouseX` mirrors the image. The `.8` and `.9` are felt, not calculated. You're composing visually now, not engineering.

### The Unwritten Chapter (README TODO)
```
- [] use scale() by some amount zoom. see shiffman's PanZoom example
```
Daniel Shiffman's influence is clear—you're learning from *The Nature of Code*. The Particle class follows his exact pattern. But you haven't yet internalized when to apply patterns vs. when to experiment freely.

---

## Summary Assessment

**Strengths:**
- Strong visual intuition
- Willingness to experiment
- Good Processing API knowledge
- Iterative development mindset

**Growth Areas:**
- Code organization and architecture
- Finishing features before starting new ones
- Constants over magic numbers
- Separating update logic from draw logic

**Your Code Personality:**
You're a **creative explorer**—more artist than engineer at this stage. You follow your visual intuition, leave trails of experiments, and pivot when something more interesting emerges. This is valuable in generative art, but adding some engineering discipline would help you build on your experiments rather than starting fresh each time.

---

*Analysis generated February 2026*
