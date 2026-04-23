---
name: remotion-rendering
description: Render Remotion videos via CLI, the Node.js API, or Remotion Lambda. Use when the user asks to render/export a video, pass dynamic props to a render, produce a still, speed up renders with concurrency, or deploy to Lambda.
---

# Remotion rendering

Three rendering modes: **CLI** (quick, local), **Node.js API** (programmatic, e.g. from a server), **Lambda** (parallelized over AWS for long or many videos). All three accept the same composition `id` and `inputProps`.

## When to use

- "Render the video to MP4"
- "Render from a Node script with custom props"
- "Speed up renders / use more cores"
- "Deploy to Lambda and render from an API"
- "Output a PNG still"

## CLI (local)

```bash
npx remotion render <composition-id> <output-path> [flags]
```

Examples:

```bash
# basic
npx remotion render MyVideo out/video.mp4

# dynamic props
npx remotion render MyVideo out.mp4 --props='{"title":"v2.1"}'
npx remotion render MyVideo out.mp4 --props=./props.json

# faster on multi-core machines
npx remotion render MyVideo out.mp4 --concurrency=8

# still image
npx remotion still Thumbnail out.png --props='{"title":"..."}'
```

Useful flags:

- `--concurrency=N` — parallel frame workers. Start at `N = cores`; reduce if RAM is tight.
- `--codec h264|h265|vp8|vp9|prores` — default `h264`. Use `prores` for editing pipelines.
- `--crf=18` — quality/size knob for h264/h265 (lower = better). Default is fine; 18–23 is a reasonable range.
- `--image-format=jpeg|png` — internal frame format. `jpeg` is faster; use `png` for transparent output.
- `--scale=0.5` — render at half resolution for a quick preview.
- `--frames=0-60` — render a slice for debugging.

## Node.js API (programmatic)

Use this from a server, a build script, or a queue worker.

```ts
import { bundle } from "@remotion/bundler";
import { selectComposition, renderMedia } from "@remotion/renderer";
import path from "path";

const bundled = await bundle({
  entryPoint: path.resolve("src/index.ts"),
});

const composition = await selectComposition({
  serveUrl: bundled,
  id: "MyVideo",
  inputProps: { title: "Hello" },
});

await renderMedia({
  serveUrl: bundled,
  composition,
  codec: "h264",
  outputLocation: "out/video.mp4",
  inputProps: { title: "Hello" },
});
```

Notes:

- `bundle()` is the slow part (~5–30s). If you render many videos, bundle once and reuse `serveUrl`.
- `selectComposition` runs `calculateMetadata` — so duration/dimensions computed from props are picked up automatically.
- Pass `onProgress` to `renderMedia` if you need to surface progress in a UI.

### Reusing a bundle across many renders

```ts
const serveUrl = await bundle({ entryPoint: "src/index.ts" });

for (const item of queue) {
  const composition = await selectComposition({ serveUrl, id: "Ad", inputProps: item });
  await renderMedia({ serveUrl, composition, codec: "h264", inputProps: item, outputLocation: item.out });
}
```

## Remotion Lambda

Use when you need to render many videos in parallel, or a single long video in minutes rather than hours. Lambda splits frames across invocations.

### One-time setup

```bash
# 1. Configure AWS creds (standard env vars: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION)

# 2. Deploy the render function
npx remotion lambda functions deploy

# 3. Deploy your project as a "site" (bundled composition code)
npx remotion lambda sites create src/index.ts --site-name=my-video
```

Re-run `sites create` whenever composition code changes; functions only need re-deploy when upgrading Remotion.

### Rendering from Node

```ts
import { renderMediaOnLambda, getRenderProgress } from "@remotion/lambda/client";

const { renderId, bucketName } = await renderMediaOnLambda({
  region: "us-east-1",
  functionName: "remotion-render-xxxxx",
  serveUrl: "https://remotionlambda-.../sites/my-video/index.html",
  composition: "MyVideo",
  inputProps: { title: "Hello" },
  codec: "h264",
});

// Poll until done
while (true) {
  const p = await getRenderProgress({ renderId, bucketName, functionName: "...", region: "us-east-1" });
  if (p.done) { console.log(p.outputFile); break; }
  if (p.fatalErrorEncountered) throw new Error(p.errors.map(e => e.message).join("\n"));
  await new Promise(r => setTimeout(r, 2000));
}
```

### Common Lambda tuning

- Default memory (2048 MB) is fine for 1080p. Bump to 3008+ for 4K or heavy scenes.
- `framesPerLambda` — lower = more parallelism = faster but more invocations. Start with the default; tune only if cost/speed matters.
- Put large assets in `public/` so they're bundled into the site, not re-downloaded per invocation.

## Debugging renders

- **"Render hangs at 0%"** — usually `delayRender` without a matching `continueRender`. Look for labels in the error after the timeout.
- **"Render OOMs"** — lower `--concurrency`, or switch to `--image-format=jpeg`.
- **"Fonts missing in output"** — load fonts via `@remotion/google-fonts` or `loadFont()` inside the component; don't rely on system fonts, which differ between the Studio and the render environment.
- **"Output looks different from Studio preview"** — the Studio downsamples. Always verify by rendering at least a short slice (`--frames=0-30`).
- **"Lambda render says 'site not found'"** — re-run `sites create`; `serveUrl` is site-specific.

## Don't

- Don't render inside a request handler without a queue — bundling + rendering is slow and CPU-heavy. Offload to a worker or to Lambda.
- Don't ship AWS credentials in the frontend bundle; always call Lambda from a server.
- Don't bump `--concurrency` past physical cores; you'll thrash and slow down.
- Don't forget to redeploy the Lambda site after changing composition code — it renders whatever the last `sites create` captured.
