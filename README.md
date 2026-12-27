# liquid-glass-craft

An agent skill for building and reviewing translucent "liquid glass" and optical UI
controls without falling into glassmorphism slop.

Most AI-generated glass UIs drop `backdrop-filter: blur()` on every card over fake
aurora blobs and call it a day. `liquid-glass-craft` enforces a strict surface budget,
one physical verb per control, optical legibility, idle pause discipline, and clean
CSS/reduced-motion fallbacks. It pairs with [ui-craft](https://github.com/HenriqueCostaSI/ui-craft)
and only loads when a task asks for translucent or refractive controls.

It is a single `SKILL.md` file in the open Agent Skills format, so the same file works in
Claude Code, Codex, Antigravity and any other agent that loads `SKILL.md` skills.

## How it works

The skill runs in three phases.

**1. Surface budget and stack, before any code.** The agent writes four lines: what
sits behind the glass, the exact floating controls allowed to use glass (one layer
deep), the content forced onto solid opaque surfaces (tables, dense charts, body text,
multi-field forms), and the right implementation route for the project's stack.

**2. Build rules, while writing.** One physical verb per control (*press*, *travel*,
*drag*, *merge*, *layer*). No glass-on-glass nesting. Contrast >= 4.5:1 across all
backdrop states with crisp 1px specular hairlines instead of neon glows. Optical loops
pause when idle or offscreen. Mandatory `prefers-reduced-motion` and no-WebGL2 CSS
fallbacks with intact keyboard/ARIA behavior.

**3. Review, before saying done.** The agent inspects the rendered result (light and
dark backdrops, idle and mid-interaction, plus reduced motion) against an eight-row
table and answers three questions: does glass genuinely separate controls from content,
is every moving element tied to a single physical verb, and does the screen stay crisp
with WebGL and motion turned off?

There is also a review-only mode. Ask the agent to review existing glass UI and it
reports one line per problem as `file:line - smell - fix`, without changing anything.

## Install

Clone the repository once, then link the skill folder into each agent you use. A link
keeps one source of truth, so `git pull` updates every agent.

```bash
git clone https://github.com/HenriqueCostaSI/liquid-glass-craft.git
cd liquid-glass-craft
```

| Agent | Global skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| Antigravity | `~/.gemini/antigravity/skills/` |

### macOS and Linux

```bash
mkdir -p ~/.claude/skills ~/.agents/skills ~/.gemini/antigravity/skills
ln -s "$PWD/skills/liquid-glass-craft" ~/.claude/skills/liquid-glass-craft
ln -s "$PWD/skills/liquid-glass-craft" ~/.agents/skills/liquid-glass-craft
ln -s "$PWD/skills/liquid-glass-craft" ~/.gemini/antigravity/skills/liquid-glass-craft
```

### Windows (PowerShell)

Symbolic links need Developer Mode or an elevated shell. Otherwise use `Copy-Item -Recurse`
instead of `New-Item`.

```powershell
foreach ($dir in "$HOME\.claude\skills", "$HOME\.agents\skills", "$HOME\.gemini\antigravity\skills") {
  New-Item -ItemType Directory -Force $dir | Out-Null
  New-Item -ItemType SymbolicLink -Path "$dir\liquid-glass-craft" -Target "$PWD\skills\liquid-glass-craft"
}
```

### Single project

To use it in one repository only, copy or link `skills/liquid-glass-craft` into that
repository's skills folder instead, for example `.claude/skills/liquid-glass-craft`.

## Usage

The skill loads on its own when a task involves building, restyling or reviewing
translucent liquid glass controls (tabs, docks, switches, sliders, media players,
popovers, dialogs). You can also call it by name:

```text
/liquid-glass-craft build the floating tab bar for the player
/liquid-glass-craft review src/components/GlassControls.tsx
```

## Stack routing

- **React 19 + Tailwind CSS v4 + `@/` alias:** use
  [bilalgursen/liquid-glass](https://github.com/bilalgursen/liquid-glass) directly via
  the shadcn CLI (`npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/liquid-glass.json`)
  and consult [`llms.txt`](https://liquidglass.onemorethink.dev/llms.txt) instead of
  hand-rolling WebGL refraction shaders.
- **Other stacks (Flutter, SolidJS, Tauri, plain CSS):** apply the same surface budget,
  physical verbs, legibility and fallback rules using native primitives.

## Credits

- Inspired by Bilal Gürşen's [Liquid Glass UI](https://liquidglass.onemorethink.dev)
  ([`bilalgursen/liquid-glass`](https://github.com/bilalgursen/liquid-glass)). The
  one-verb interaction model, WebGL2 idle pause, and fallback philosophy come from
  that project.
- Companion to [ui-craft](https://github.com/HenriqueCostaSI/ui-craft) for general
  anti-slop UI direction and review.

## License

[MIT](LICENSE)
