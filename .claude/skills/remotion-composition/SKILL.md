---
name: remotion-composition
description: Create, register, and parameterize Remotion compositions (Composition, Still, Folder). Use when the user asks to add a new scene, make a composition dynamic via props, set up variants (Still vs Video), use schema-validated inputProps, or fix "composition not found" errors.
---

# Remotion compositions

A composition is the unit Remotion renders. It's declared in the `RemotionRoot` with `<Composition>` (for video) or `<Still>` (for a single frame). The `id` is the render target; `component` is what renders; `durationInFrames`, `fps`, `width`, `height` define the timeline and canvas.

## When to use

- "Add a new scene / composition"
- "Make the video length / dimensions configurable"
- "Render a still image instead of video"
- "Why does `remotion render Foo` say composition not found?"
- "Validate inputProps with a schema"

## Adding a video composition

1. Create the React component. Use `useCurrentFrame()` and `useVideoConfig()` inside — never pass frame/dimensions as props.
2. Register it in `RemotionRoot`. The `id` must match what the CLI / Studio uses.

```tsx
// src/Intro.tsx
import { AbsoluteFill, useCurrentFrame, useVideoConfig } from "remotion";

type Props = { title: string };

export const Intro: React.FC<Props> = ({ title }) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  return (
    <AbsoluteFill style={{ background: "black", color: "white" }}>
      <h1>{title} — frame {frame} @ {fps}fps</h1>
    </AbsoluteFill>
  );
};
```

```tsx
// src/Root.tsx
import { Composition } from "remotion";
import { Intro } from "./Intro";

export const RemotionRoot: React.FC = () => (
  <Composition
    id="Intro"
    component={Intro}
    durationInFrames={90}
    fps={30}
    width={1920}
    height={1080}
    defaultProps={{ title: "Hello" }}
  />
);
```

## Parameterizing with `defaultProps` and `inputProps`

`defaultProps` is what the Studio shows and what renders if no input is supplied. Override at render time with `--props`:

```bash
npx remotion render Intro out.mp4 --props='{"title":"Release Notes"}'
# or from a file
npx remotion render Intro out.mp4 --props=./props.json
```

`defaultProps` must be serializable JSON — no functions, no React elements, no `Date` objects. If you need a `Date`, pass an ISO string and parse inside the component.

## Schema-validated props (Zod)

When props are user-facing (e.g. rendered from a form or CMS), validate them with a Zod schema so the Studio shows typed inputs and bad calls fail early.

```tsx
import { z } from "zod";
import { Composition } from "remotion";

const introSchema = z.object({
  title: z.string(),
  subtitle: z.string().optional(),
});

<Composition
  id="Intro"
  component={Intro}
  schema={introSchema}
  defaultProps={{ title: "Hello", subtitle: "World" }}
  durationInFrames={90}
  fps={30}
  width={1920}
  height={1080}
/>
```

The component's prop type should be `z.infer<typeof introSchema>`.

## Dynamic duration / dimensions via `calculateMetadata`

When duration depends on props (e.g. subtitles length, audio file), compute it at render time rather than hard-coding:

```tsx
<Composition
  id="Subtitled"
  component={Subtitled}
  fps={30}
  width={1920}
  height={1080}
  durationInFrames={1}              // placeholder, overwritten below
  defaultProps={{ audioSrc: "..." }}
  calculateMetadata={async ({ props }) => {
    const duration = await getAudioDuration(props.audioSrc);
    return { durationInFrames: Math.ceil(duration * 30) };
  }}
/>
```

`calculateMetadata` also runs during `remotion render`, so the CLI picks up the right duration automatically.

## Stills (single-frame output)

Use `<Still>` when you want a PNG/JPEG, not a video. No `durationInFrames` or `fps`.

```tsx
import { Still } from "remotion";

<Still
  id="Thumbnail"
  component={Thumbnail}
  width={1200}
  height={630}
  defaultProps={{ title: "..." }}
/>
```

Render with `remotion still Thumbnail out.png`.

## Organizing many compositions

Group related compositions with `<Folder name="...">`; it's purely a Studio-side affordance, not a render concept.

```tsx
import { Folder, Composition } from "remotion";

<Folder name="Marketing">
  <Composition id="HeroAd" ... />
  <Composition id="HeroAdSquare" ... />
</Folder>
```

## Common failures

- **"Composition with id X not found"** — the id in the CLI doesn't match a `<Composition id="...">` in the Root. Ids are case-sensitive.
- **Props unexpectedly `undefined` at render** — `defaultProps` only kicks in when no `--props` is passed. If you pass `--props='{}'`, missing keys stay `undefined`. Use a Zod schema with defaults, or guard inside the component.
- **`durationInFrames` must be an integer** — cast with `Math.ceil(seconds * fps)` in `calculateMetadata`.
- **Studio shows composition but render hangs** — composition is fine; render is failing elsewhere (usually asset loading). Check the render logs, not the Studio.

## Don't

- Don't mutate shared module-level state inside a component — renders run in parallel across frames and will race.
- Don't read `window` / `document` at module top level; Remotion bundles for SSR-like evaluation during metadata.
- Don't put non-serializable values in `defaultProps` (functions, class instances, React nodes).
