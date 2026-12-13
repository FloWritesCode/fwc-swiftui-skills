# Skills index

Every skill in this repository follows the open [Agent Skills specification](https://agentskills.io/specification) and works with any compatible coding agent (Antigravity, Claude Code, Codex, Cursor, GitHub Copilot, OpenCode, and others).

| Folder | `name` (frontmatter) | Use when |
|--------|----------------------|----------|
| [swiftui-liquid-glass](swiftui-liquid-glass/) | `swiftui-liquid-glass` | Adopting, reviewing, or refactoring iOS 26+ Liquid Glass in SwiftUI |
| [swiftui-iphone-duo](swiftui-iphone-duo/) | `swiftui-iphone-duo` | Supporting iPhone Duo / foldable layouts in SwiftUI (iOS 27.1+ SDK) without a separate Duo app |

Install all skills or an individual skill:

```bash
# All skills
npx skills add FloWritesCode/fwc-swiftui-skills

# Individual skills
npx skills add FloWritesCode/fwc-swiftui-skills --skill swiftui-iphone-duo
npx skills add FloWritesCode/fwc-swiftui-skills --skill swiftui-liquid-glass
```
