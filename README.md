# ScrollForge — Immersive Scroll Website Skill

**An agent skill for building premium, scroll-driven websites with a real design standard.**

ScrollForge turns scrolling into the timeline: layered heroes with independent
depth planes, pinned sections that advance an argument, sideways rails,
headlines that assemble line by line, and one bespoke signature move per site.
It works with Codex, Claude Code, and other coding agents that can read
instructions, edit files, run commands, and inspect a browser. It also ships
as a Claude Code plugin.

## What it gives you

- Eight mutually exclusive page grammars, so two builds cannot quietly
  converge on the same skeleton
- A feeling curve and one engineered peak before any section is built
- A typography, spacing, colour, and depth floor (two font families maximum,
  six colour roles, one accent)
- Separate mobile art direction, reduced-motion fallbacks, and a verification
  pass that screenshots every scroll position and checks dead scroll, contrast,
  and cues that never reach full opacity
- A fingerprint registry so each new build differs from your previous ones

## Install

Clone this repository and keep the skill folder intact, including its
references, scripts, templates, and engine:

```text
plugins/scrollforge-design/skills/scrollforge/
```

- **Codex / other agents:** copy that folder into your project's
  `.agents/skills/` directory, or point your agent at it directly:

  ```text
  Read plugins/scrollforge-design/skills/scrollforge/SKILL.md and use it to
  build my website. Follow the referenced design and verification workflow.
  ```

- **Claude Code plugin:**

  ```text
  /plugin marketplace add IsmeetPandey/immersive-scroll-website-skill
  /plugin install scrollforge-design
  /scrollforge-design:scrollforge
  ```

## First run

From the repository root:

```bash
node plugins/scrollforge-design/skills/scrollforge/scripts/doctor.mjs
node plugins/scrollforge-design/skills/scrollforge/scripts/workspace.mjs --ensure
```

Requirements: Node 18+, a full ffmpeg build (for scrubbing video), and
`playwright-core` + Chrome for the verification pass. `KIE_AI_API_KEY` is
optional and only needed to generate imagery; building from your own photos
and footage needs no key.

## Layout

```text
plugins/scrollforge-design/
└── skills/scrollforge/
    ├── SKILL.md       the procedure: brief, grammar, score, build, verify
    ├── references/    design workflow, hero depth, taste floor, verification
    ├── engine/        scrollforge.js + .css — themed, never edited per project
    ├── templates/     fingerprint registry seed
    └── scripts/       doctor · workspace · encode · serve · shoot
```

## Credits and licence

ScrollForge is a renamed, maintained edition of
[scroll-craft](https://github.com/nateherkai/scroll-craft) by Nate Herk,
used under the MIT License. The original copyright notice is preserved in
[LICENSE](LICENSE). Maintained by
[Ismeet Pandey](https://github.com/IsmeetPandey).
