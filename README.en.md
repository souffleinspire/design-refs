# design-refs

[简体中文](README.md) | **English**

> A Claude Code skill that translates fuzzy UI/UX design intents into high-signal queries across 6 design platforms, filters out pretty-but-irrelevant shots, and explains *why* each reference is useful.

## Why this skill exists

Searching Dribbble for "bottom sheet with 4 buttons" gets you nowhere. Tags and titles on design platforms are mostly in English, and you need to combine four kinds of professional vocabulary — **component / hierarchy / scenario / style** — to actually hit good results. On top of that, no single platform covers everything.

This skill does three things:

1. Parses a natural-language request into structured fields (device, component, hierarchy, scenario, style)
2. Generates 8–20 professional queries, grouped to cover different search angles
3. Runs the search across platforms, filters out references that "look good but don't match the structure," and explains what each shot is worth borrowing — and what you should *not* copy

## Search sources

**Tier 1 — direct search (deterministic URLs, links built automatically):**

| Platform | Entry point | Query language | Best for |
|----------|-------------|----------------|----------|
| Dribbble (default) | `/search/{query}` (hyphens) | English | concept shots, mobile components, visual style |
| Behance | `/search/projects/{query}` | English | case studies, design systems, end-to-end flows |
| Pinterest | `/search/pins/?q={query}` | English | visual/mood expansion, cross-domain |
| Figma Community | `/community/search?query={query}&resource_type=files` | English | reusable UI kits, components, templates |

**Tier 2 — extensions (browse manually or by tag):**

| Platform | Entry point | Query language | Best for |
|----------|-------------|----------------|----------|
| ZCool 站酷 | `/search/content?word={query}` | **Chinese** | China-market aesthetic, KV/banners, illustration, branding, domestic apps |
| OnePageLove | `/tag/{tag}` | English tags | landing / one-page marketing sites |
| Mobbin | browse by app / category (login) | — | real shipped app screens and flows |
| UX Archive / PageFlows | browse by flow | — | interaction flows / multi-screen journeys |

> ⚠️ ZCool 站酷 is a China-based platform — queries **must be in Chinese** (English returns almost nothing). All other platforms use English.

## Install

```bash
# Single-user skill (recommended)
mkdir -p ~/.claude/skills/design-refs
cp -R SKILL.md references ~/.claude/skills/design-refs/

# Or project-level
mkdir -p .claude/skills/design-refs
cp -R SKILL.md references .claude/skills/design-refs/
```

Restart Claude Code or start a new session.

## How to trigger

Any language works:

**Chinese**
- 帮我找参考图 / 搜一些 Dribbble 图 / 有没有类似的视觉参考
- `/design-refs 我要做一个底部弹窗，4 个按钮 3+1 分组`

**English**
- Find me design references for a mobile checkout flow
- I need UI inspiration for a fintech dashboard
- Show me Dribbble examples of grouped action buttons

**Other languages**: Japanese, Korean, etc. should also work in principle — the skill translates the intent into each platform's query language before searching.

## Output format

```
## How I'll search
### 1. Component / 2. Structure & hierarchy / 3. Scenario / 4. Style
- query 1
- query 2
...

## Recommended search entry points
- [clickable Dribbble / Behance / Pinterest / Figma Community / ZCool / OnePageLove links]

## Curated references
### 1. Reference title / source
   Worth borrowing: ...
   Don't copy directly: ...
   How it relates to your need: ...

## Design takeaways
- Structure suggestions
- Hierarchy suggestions
- Visual suggestions
- Risk reminders
```

## When to use it

Especially good for:

- Mobile components (bottom sheet, modal, action sheet, tab bar, segmented control)
- Primary/secondary hierarchy of CTAs / button groups
- Page-level references for fintech, e-commerce, and SaaS products
- Dashboard / data visualization layouts
- Structural benchmarking for onboarding, forms, cards, and lists

Not a good fit for:

- "I just want something pretty" with no concrete component or pattern
- Pure illustration or brand visuals
- Skipping the reference stage and asking for a final design straight away

## Customization

If your domain isn't fintech/e-commerce, add a scenario preset to the `Special handling` section of SKILL.md — predefining component / scenario / style query clusters significantly improves first-round search precision.

## Workflow principles

The skill follows three internal principles:

1. **Don't search literal words** — translate intent into the terms designers actually use on each platform
2. **Don't just chase looks** — score across six dimensions: component / structure / hierarchy / scenario / practicality / visual quality
3. **Tell you what not to copy** — every reference spells out its borrowing boundaries, so concept shots don't get copied straight into production

## Version

- **1.2.0** — Expanded to 6 platforms (Dribbble / Behance / Pinterest / Figma Community / ZCool 站酷 / OnePageLove) with ready-to-click search URLs for every Tier 1 platform; added `references/query-playbook.md`; renamed the skill to `design-refs`
- **1.1.0** — Added multilingual trigger support (English / Japanese / Korean and other natural languages)
- **1.0.0** — Initial release: Chinese + explicit English triggers, fintech/mobile scenario presets

## License

MIT
