---
name: remotion-media
description: Embed videos, audio, and images in a Remotion composition with Video, OffthreadVideo, Audio, Img, and staticFile. Use when the user asks to include a video/audio clip, trim or loop media, sync audio to frames, preload assets with delayRender, or debug missing/broken media.
---

# Remotion media

Remotion renders frame-by-frame, so HTML media elements (`<video>`, `<audio>`) don't work the same as in normal React — they need to be paused/seeked deterministically. Use Remotion's components instead: `<Video>`, `<OffthreadVideo>`, `<Audio>`, `<Img>`, `<Gif>`. Reference bundled files via `staticFile()`.

## When to use

- "Add a background video / audio track"
- "Trim the first N seconds of a clip"
- "Loop a clip until the composition ends"
- "Sync audio volume to an animation"
- "Error: asset failed to load / flashes of missing image"

## Static assets (`public/` + `staticFile`)

Drop files in `public/` at the project root, then reference them with `staticFile("...")`:

```tsx
import { staticFile, Img } from "remotion";

<Img src={staticFile("logo.png")} />
```

`staticFile` returns a URL that works in the Studio, during `render`, and on Lambda. Never use relative paths or `import` for media — use `staticFile`.

## Video

Two components, pick based on use case:

- **`<OffthreadVideo>`** — default choice. Renders on a separate thread during `render`, produces exact frames, works well with `concurrency > 1`.
- **`<Video>`** — uses a real `<video>` element. Only use when you need interactive preview behaviors (rare) or for very short clips where extraction overhead isn't worth it.

```tsx
import { OffthreadVideo, staticFile } from "remotion";

<OffthreadVideo src={staticFile("bg.mp4")} />
```

### Trimming and offsetting

`startFrom` / `endAt` are measured **in frames of the source video** (at the composition's fps):

```tsx
<OffthreadVideo
  src={staticFile("bg.mp4")}
  startFrom={30}   // skip first 1s at 30fps
  endAt={300}      // stop at 10s
/>
```

To delay when the video *appears* in the composition, wrap in `<Sequence from={N}>` — don't confuse this with `startFrom`.

### Remote URLs

`<OffthreadVideo src="https://...">` works, but downloads on every render. For repeated renders, prefer local files in `public/`.

## Audio

```tsx
import { Audio, staticFile } from "remotion";

<Audio src={staticFile("voice.mp3")} />
```

### Ducking / fading via `volume`

`volume` accepts a number or a function `(frame) => number`. Use the function form for fades:

```tsx
<Audio
  src={staticFile("music.mp3")}
  volume={(f) => interpolate(f, [0, 30], [0, 1], { extrapolateRight: "clamp" })}
/>
```

The function receives the **local** frame (relative to the Audio tag's start), so a `<Sequence from={60}>` wrapping an `<Audio>` gives `f=0` at frame 60.

### Getting audio duration

For compositions whose length matches an audio file, use `@remotion/media-utils`:

```tsx
import { getAudioDurationInSeconds } from "@remotion/media-utils";

// inside calculateMetadata:
const seconds = await getAudioDurationInSeconds(staticFile("voice.mp3"));
return { durationInFrames: Math.ceil(seconds * 30) };
```

## Images

```tsx
import { Img, staticFile } from "remotion";

<Img src={staticFile("photo.jpg")} />
```

`<Img>` blocks the frame from being captured until the image loads — that's the point. Using a plain `<img>` can render a frame before the image appears, producing flickers.

## Looping

Wrap anything in `<Loop>`:

```tsx
import { Loop, OffthreadVideo, staticFile } from "remotion";

<Loop durationInFrames={60}>
  <OffthreadVideo src={staticFile("short.mp4")} />
</Loop>
```

`durationInFrames` is the length of one iteration; `Loop` repeats until its parent ends.

## Async work during a frame: `delayRender` / `continueRender`

When a component needs to fetch data before a frame is valid (API call, font load, computed thumbnail), delay the frame from being captured:

```tsx
import { delayRender, continueRender } from "remotion";
import { useEffect, useState } from "react";

const [data, setData] = useState(null);
const [handle] = useState(() => delayRender("fetching chart data"));

useEffect(() => {
  fetch("/api/chart").then(r => r.json()).then(d => {
    setData(d);
    continueRender(handle);
  });
}, [handle]);
```

Always pass a label to `delayRender` — the timeout error will name it, which is the only way to find the offending component in a large tree.

Default timeout is 30s. Bump via `Config.setDelayRenderTimeoutInMilliseconds(60000)` in `remotion.config.ts` if legitimate fetches take longer.

## Common failures

- **"Image/video flashes missing for one frame"** — using `<img>` or `<video>` instead of `<Img>` / `<OffthreadVideo>`.
- **"delayRender timeout"** — a fetch/load never resolved. Look for the label in the error, add error handling so `continueRender` always runs.
- **"Audio drifts out of sync"** — don't wrap `<Audio>` in conditionally-rendered components across the timeline; use `<Sequence>` to place it once.
- **"Remote video re-downloads each render"** — put it in `public/` or pre-fetch.
- **"Volume function seems off"** — remember it's the *local* frame relative to the Audio element's start, not the composition frame.

## Don't

- Don't use `<video>` / `<audio>` / `<img>` / `new Image()`; always use Remotion's components.
- Don't `import logo from "./logo.png"` — use `staticFile("logo.png")` with the file in `public/`.
- Don't call `delayRender` without a label; debugging timeouts becomes guesswork.
- Don't call `continueRender` conditionally; every `delayRender` must be resolved.
