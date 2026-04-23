# design-md — Hermes Skill

A Hermes Agent skill for generating **DESIGN.md** files — the [Google Labs open standard](https://github.com/google-labs-code/design.md) for describing visual identity to AI coding agents.

## What is DESIGN.md?

Put a `DESIGN.md` file in your project root. It combines:

- **YAML front matter** — machine-readable design tokens (colors, typography, spacing, rounded corners, components)
- **Markdown body** — human-readable design rationale

AI coding agents read this file and consistently apply your design system when generating UI code. No more random colors, inconsistent spacing, or mismatched fonts across sessions.

## What this skill does

When loaded, this skill guides Hermes to:

1. Analyze your project (type, audience, style preferences, tech stack)
2. Generate a complete `DESIGN.md` with tokens + rationale
3. Apply those tokens when writing any UI code — HTML, Vue, React, Tailwind, etc.
4. Optionally lint the file with `npx @google/design.md lint DESIGN.md`

## Install

```bash
git clone https://github.com/cxbl-ops/design-md-skill ~/.hermes/skills/creative/design-md
```

Then in Hermes, the skill is auto-discovered on next message.

## Example DESIGN.md output

```yaml
---
version: alpha
name: Lumina SaaS
colors:
  primary: "#0F172A"
  accent: "#6366F1"
  neutral: "#F8FAFC"
  text-muted: "#64748B"
typography:
  h1:
    fontFamily: Inter
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.03em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
rounded:
  sm: 6px
  md: 10px
  lg: 16px
  full: 9999px
spacing:
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "#ffffff"
    borderRadius: "{rounded.full}"
---

## Overview

Modern SaaS aesthetic — clean, professional, tech-forward...

## Colors

- **Primary (#0F172A):** Deep navy for headings and body text.
- **Accent (#6366F1):** Indigo, the sole action color for all CTAs.
```

## Trigger scenarios

| Scenario | Example prompt |
|----------|---------------|
| New project | "帮我设计一个落地页" / "Build a dashboard UI" |
| Style/color choice | "推荐配色方案" / "What style fits a fintech app?" |
| UI review | "检查这个页面的 UX 问题" |
| Dark mode | "给项目加暗色模式" |
| Component design | "设计一个定价卡片组件" |

## Token types

| Type | Format | Example |
|------|--------|---------|
| Color | `#` + hex (sRGB) | `"#6366F1"` |
| Dimension | number + unit | `16px`, `1.5rem` |
| Token Reference | `{path.to.token}` | `{colors.accent}` |
| Typography | object | `fontFamily`, `fontSize`, `fontWeight`... |

## Lint & diff

```bash
# Validate tokens, check WCAG contrast
npx @google/design.md lint DESIGN.md

# Compare two versions
npx @google/design.md diff DESIGN.md DESIGN-v2.md
```

## Based on

[google-labs-code/design.md](https://github.com/google-labs-code/design.md) — the open format specification by Google Labs.

## License

MIT
