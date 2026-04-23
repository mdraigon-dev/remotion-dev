---
name: remotion-animations
description: Build frame-accurate animations in Remotion using useCurrentFrame, interpolate, spring, Sequence, and Series. Use when the user asks to animate a property, chain scenes, offset timing, add easing, stagger multiple elements, or debug "animation jumps / plays too fast."
---

# Remotion animations

Animation in Remotion is pure: given a frame, return a value. There's no `setState`, `requestAnimationFrame`, or `transition`. The two workhorses are `interpolate` (linear / eased mapping between ranges) and `spring` (physics-based). Time is composed with `<Sequence>` (offset + trim) and `<Series>` (back-to-back).

## When to use

- "Animate X from A to B over N frames"
- "Add a spring / bounce to this element"
- "Play scene B after scene A finishes"
- "Stagger a list of items"
- "The animation plays too fast / jumps at the end"

## The frame model

```tsx
import { useCurrentFrame, useVideoConfig } from "remotion";

const frame = useCurrentFrame();       // 0, 1, 2, ... durationInFrames-1
const { fps, durationInFrames } = useVideoConfig();
```

Convert seconds ↔ frames via `fps`: `const halfSecond = fps / 2;`.

## `interpolate`: map a frame range to a value range

```tsx
import { interpolate } from "remotion";

const opacity = interpolate(frame, [0, 30], [0, 1], {
  extrapolateLeft: "clamp",
  extrapolateRight: "clamp",
});
```

**Always set `extrapolateLeft: "clamp"` and `extrapolateRight: "clamp"`** unless you specifically want the value to keep extrapolating past the range — otherwise opacity will go negative or over 1.

Multiple stops work too (keyframes):

```tsx
// fade in, hold, fade out
const opacity = interpolate(
  frame,
  [0, 15, 60, 75],
  [0, 1, 1, 0],
  { extrapolateLeft: "clamp", extrapolateRight: "clamp" },
);
```

Easing:

```tsx
import { Easing } from "remotion";

interpolate(frame, [0, 30], [0, 1], {
  easing: Easing.bezier(0.25, 0.1, 0.25, 1),
  extrapolateLeft: "clamp",
  extrapolateRight: "clamp",
});
```

## `spring`: physics-based easing

Best for UI-like pops, slides, and anything that should feel "natural."

```tsx
import { spring, useCurrentFrame, useVideoConfig } from "remotion";

const frame = useCurrentFrame();
const { fps } = useVideoConfig();

const scale = spring({
  frame,
  fps,
  from: 0,
  to: 1,
  config: { damping: 12, mass: 1, stiffness: 100 },
});
```

Tuning:

- Higher `damping` → less bounce.
- Higher `stiffness` → faster settle.
- Higher `mass` → slower, heavier feel.
- Pass `durationInFrames` to force the spring to complete within a window.

## Sequencing: `<Sequence>` and `<Series>`

`<Sequence from={N}>` shifts its children's local frame by `N` and also clips them outside that window. Inside a Sequence, `useCurrentFrame()` returns the local frame (0 at the start of the sequence), which is exactly what you want for per-scene animations.

```tsx
import { Sequence } from "remotion";

<>
  <Sequence from={0} durationInFrames={60}>
    <Intro />
  </Sequence>
  <Sequence from={60} durationInFrames={120}>
    <Body />
  </Sequence>
  <Sequence from={180}>
    <Outro />
  </Sequence>
</>
```

`<Series>` is a shorthand when scenes run back-to-back without manual `from` math:

```tsx
import { Series } from "remotion";

<Series>
  <Series.Sequence durationInFrames={60}><Intro /></Series.Sequence>
  <Series.Sequence durationInFrames={120}><Body /></Series.Sequence>
  <Series.Sequence durationInFrames={60}><Outro /></Series.Sequence>
</Series>
```

## Staggering a list

Each item gets a delay based on its index. Use `spring`'s `delay`:

```tsx
items.map((item, i) => {
  const scale = spring({
    frame,
    fps,
    delay: i * 5,
    config: { damping: 12 },
  });
  return <div style={{ transform: `scale(${scale})` }}>{item}</div>;
});
```

## Debugging

- **"Animation plays too fast"** — you're probably using `frame` as seconds. Scale by `fps`: `interpolate(frame, [0, 2 * fps], ...)`.
- **"Value jumps at the end"** — missing `extrapolateRight: "clamp"`. Without it, values continue past the last output.
- **"Spring never settles"** — `damping` too low. Start with `damping: 10-15`.
- **"Inner animation starts late"** — inside a `<Sequence from={N}>`, `useCurrentFrame()` is already local (0 at sequence start). Don't subtract `N` yourself.
- **"Stutters in playback but renders fine"** — Studio preview isn't a performance guarantee; check the rendered output instead.

## Don't

- Don't use `setTimeout`, `setInterval`, CSS `transition`, or `requestAnimationFrame`. Every animated value must be derived from `frame`.
- Don't call `useCurrentFrame()` conditionally or inside a loop — it's a hook.
- Don't animate layout properties (`width`, `top`) when `transform` will do; `transform: translate/scale/rotate` is GPU-accelerated and doesn't trigger layout.
- Don't forget `clamp` on both sides of `interpolate`.
