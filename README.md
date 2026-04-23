# remotion-dev

A pack of Claude Code skills for building with [Remotion](https://www.remotion.dev/), the React framework for programmatic video.

## What's here

Skills live under `.claude/skills/`. Each one is a single `SKILL.md` that Claude Code loads on demand — its frontmatter `description` tells Claude when to reach for it.

| Skill | Use it when you're… |
| --- | --- |
| `remotion-project-setup` | scaffolding a new Remotion project or adding Remotion to an existing repo |
| `remotion-composition` | adding/registering compositions, validating `inputProps`, computing duration from props |
| `remotion-animations` | animating with `interpolate` / `spring`, sequencing scenes, staggering elements |
| `remotion-media` | embedding video / audio / images, trimming, looping, syncing audio |
| `remotion-rendering` | rendering via CLI, the Node API, or Remotion Lambda |

## Using these skills

Clone into a Remotion project (or symlink `.claude/skills/` in). Claude Code picks them up automatically. You can also invoke one explicitly:

```
/remotion-animations
```

Each skill is self-contained — no shared helpers, no cross-skill imports. Edit freely to match your house style.

## Layout

```
.claude/
  skills/
    remotion-project-setup/SKILL.md
    remotion-composition/SKILL.md
    remotion-animations/SKILL.md
    remotion-media/SKILL.md
    remotion-rendering/SKILL.md
```
