---
name: remotion-project-setup
description: Scaffold a new Remotion project, wire up the Root, and verify the dev Studio runs. Use when the user asks to start a Remotion project, add Remotion to an existing repo, set up the Root/index entrypoint, or fix a broken project bootstrap.
---

# Remotion project setup

Remotion is a React framework for programmatic video. A project needs three things: a bundler entry (`src/index.ts`), a `RemotionRoot` that registers every composition, and a `remotion.config.ts` that Remotion's CLI reads.

## When to use

- "Start a new Remotion project"
- "Add Remotion to this repo"
- "My Studio won't start / Root is empty"
- "Register a composition but there's no Root yet"

## Scaffolding a brand-new project

Prefer the official template — it pins compatible versions of `remotion`, `@remotion/cli`, `@remotion/bundler`, and `@remotion/renderer` together.

```bash
npx create-video@latest --blank my-video
cd my-video
npm run dev   # opens Remotion Studio at http://localhost:3000
```

Templates other than `--blank`: `--hello-world`, `--javascript`, `--tailwind`, `--three`, `--audiogram`, `--stills`. Pick `--blank` unless the user names a specific template.

## Adding Remotion to an existing React app

Install the runtime + CLI together so their majors match:

```bash
npm install remotion @remotion/cli @remotion/bundler @remotion/renderer
```

Then create the three required files.

### `src/index.ts`

```ts
import { registerRoot } from "remotion";
import { RemotionRoot } from "./Root";

registerRoot(RemotionRoot);
```

### `src/Root.tsx`

Every composition rendered by the Studio or CLI must be declared here with `<Composition>`. `id` is how the CLI targets it (`npx remotion render MyVideo`).

```tsx
import { Composition } from "remotion";
import { MyVideo } from "./MyVideo";

export const RemotionRoot: React.FC = () => {
  return (
    <Composition
      id="MyVideo"
      component={MyVideo}
      durationInFrames={150}
      fps={30}
      width={1920}
      height={1080}
      defaultProps={{}}
    />
  );
};
```

### `remotion.config.ts`

Only set what the project actually needs — defaults are sensible.

```ts
import { Config } from "@remotion/cli/config";

Config.setVideoImageFormat("jpeg");
Config.setConcurrency(1); // bump once render is working
```

### `package.json` scripts

```json
{
  "scripts": {
    "dev": "remotion studio",
    "build": "remotion render MyVideo out/video.mp4",
    "upgrade": "remotion upgrade"
  }
}
```

## Verifying the setup works

Before declaring the project ready, run the Studio and confirm the composition list is non-empty:

```bash
npm run dev
```

If the Studio loads but shows "No compositions," the Root isn't being registered — check that `src/index.ts` actually imports and calls `registerRoot`, and that `remotion.config.ts`'s entry point (default `src/index.ts`) matches.

## Common bootstrap failures

- **"Cannot find module 'remotion'"** — install `remotion` alongside `@remotion/cli`; they're peer-linked.
- **Version drift between `@remotion/*` packages** — run `npx remotion upgrade` to align them; never bump one package alone.
- **Studio starts but hangs on "Bundling"** — usually a TypeScript error in a composition file; check the terminal, not just the browser.
- **`registerRoot` called twice** — only call it from the single entry point (`src/index.ts`), never from a composition file.

## Don't

- Don't hand-edit `package-lock.json` to reconcile Remotion versions — use `remotion upgrade`.
- Don't put `<Composition>` elements outside `RemotionRoot`; they won't be discovered.
- Don't rename `src/index.ts` without updating `remotion.config.ts`'s `Config.setEntryPoint(...)`.
