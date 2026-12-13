# FWC SwiftUI Skills

Agent Skills for modern SwiftUI development on iOS 26+.

These skills follow the open [Agent Skills specification](https://agentskills.io/specification) and work with **any** coding agent that supports Agent Skills — including Antigravity, Claude Code, Codex, Cursor, GitHub Copilot, OpenCode, and any other compatible harness.

Maintained by [FloWritesCode](https://github.com/FloWritesCode).

## Skills

| Skill | Description |
|-------|-------------|
| [**swiftui-liquid-glass**](skills/swiftui-liquid-glass/) | Implement and review iOS 26+ Liquid Glass with native APIs, common patterns, and pitfalls |
| [**swiftui-iphone-duo**](skills/swiftui-iphone-duo/) | Adapt SwiftUI apps for iPhone Duo (iOS 27.1+ SDK): space-first adaptive layout, vertical bars, fold-safe reserved regions, `ArrangementView`, hinge interactions, and `CameraCaptureAccessory` |

## Requirements

- **`swiftui-liquid-glass`**: Xcode with the **iOS 26 SDK** or later.
- **`swiftui-iphone-duo`**: **Xcode 27.1+ / iOS 27.1+ SDK** (requires macOS Tahoe 26.6+ for the iPhone Duo simulator in Device Hub; includes Xcode 27.2 updates).

## Installation

Install all skills or pick individual ones using the [skills CLI](https://github.com/vercel-labs/skills), which installs skills for any coding agent that supports the Agent Skills specification:

```bash
# Install all skills (project-local)
npx skills add FloWritesCode/fwc-swiftui-skills

# Install all skills globally across supported agents
npx skills add FloWritesCode/fwc-swiftui-skills -g

# Install an individual skill
npx skills add FloWritesCode/fwc-swiftui-skills --skill swiftui-iphone-duo
npx skills add FloWritesCode/fwc-swiftui-skills --skill swiftui-liquid-glass
```

### Manual installation

Copy the skill folders into the standard cross-agent skills directory — `~/.agents/skills/` (user-level) or `<project>/.agents/skills/` (project-level):

```bash
git clone https://github.com/FloWritesCode/fwc-swiftui-skills.git
cp -R fwc-swiftui-skills/skills/swiftui-iphone-duo ~/.agents/skills/
cp -R fwc-swiftui-skills/skills/swiftui-liquid-glass ~/.agents/skills/
```

If a specific coding agent uses its own directory instead of `.agents/skills/`, copy into that tool's skills folder (for example, `~/.claude/skills/`, `~/.cursor/skills/`, or `~/.codex/skills/`).

## Repository layout

```text
fwc-swiftui-skills/
├── README.md
├── LICENSE
├── skills/
│   ├── README.md
│   ├── swiftui-iphone-duo/
│   │   ├── SKILL.md
│   │   └── reference.md
│   └── swiftui-liquid-glass/
│       ├── SKILL.md
│       └── reference.md
└── .agents/
    └── skills/                 # Mirrored copy for agents that auto-discover repo skills
        ├── swiftui-iphone-duo/
        └── swiftui-liquid-glass/
```

## Contributing

1. Follow the [Agent Skills specification](https://agentskills.io/specification): each skill is a directory containing a `SKILL.md` file with valid `name` and `description` YAML frontmatter. Keep `SKILL.md` focused and put extended reference material in `reference.md`.
2. Keep `skills/<skill-name>/` and `.agents/skills/<skill-name>/` identical so both the `skills` CLI and repository auto-discovery work consistently.
3. Update the skill tables in [README.md](README.md) and [skills/README.md](skills/README.md) when adding or updating a skill.

## License

MIT — see [LICENSE](LICENSE).
