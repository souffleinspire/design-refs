---
name: design-refs
version: 1.2.0
description: Use this skill when the user describes a UI/UX design need and wants precise visual references from Dribbble or other design inspiration sites. It translates product intent, component structure, hierarchy, and industry context into high-signal English search queries, searches for references, filters irrelevant visual shots, and explains why each reference is useful. Especially useful for mobile UI, bottom sheets, modals, CTAs, button groups, financial apps, onboarding, forms, cards, dashboards, and interaction patterns.
---

# Design Reference Search Skill

## Purpose

Help designers and product managers find precise UI/UX visual references from Dribbble and similar design-inspiration platforms based on a natural-language product/design description.

The skill should not merely search literal words. It must translate the user’s design intent into the vocabulary that designers use in reference platforms: component names, interaction patterns, layout structures, visual hierarchy, industry context, and style descriptors.

## Search sources

### Tier 1 — 实操检索来源 (deterministic search URLs, always convert queries into real URLs)

- **Dribbble** (default) — UI/UX concept shots, mobile components, visual style. English queries.
- **Behance** — fuller case studies, design systems, end-to-end product flows. English queries.
- **Pinterest** — broad visual discovery, style/mood expansion, cross-domain references. English queries.
- **Figma Community** — reusable UI kits, components, and templates you can open and inspect. English queries.

### Tier 2 — 扩展来源 (situational; browse manually or by tag)

- **ZCool 站酷** — Chinese-market aesthetic, KV/banner, illustration, branding, domestic app UI. **Use Chinese keywords** (English returns almost nothing).
- **OnePageLove** — landing pages / one-page marketing sites. Browse by tag, not app components.
- **Mobbin** — real shipped app screens and flows (requires an account; browse by app/category).
- **UX Archive / PageFlows** — interaction-flow / multi-screen journey references.

Default priority is Dribbble. Deviate when the need clearly fits another platform — Chinese-market visuals → ZCool, landing/marketing page → OnePageLove, reusable component kit → Figma Community, real app flow → Mobbin — or when the user names a source.

## When to use this skill

Use this skill when the user asks for:

- UI inspiration
- visual references
- Dribbble references
- examples of a component pattern
- design benchmark / design research
- similar interface examples
- “帮我找参考图” / “有没有类似的视觉参考” / “搜一些 Dribbble 图”
- references for a described UI structure, interaction, hierarchy, or product scenario

Common trigger examples:

- “我要做一个底部弹窗，有 4 个按钮，其中 3 个是一组，另一个弱化，帮我找参考图。”
- “帮我找一些金融 App 的买入确认页参考。”
- “有没有类似账户选择、支付方式选择的 bottom sheet 设计？”
- “帮我找一些 CTA 主次层级清晰的移动端弹窗。”

Do not use this skill for:

- Generating a final UI design without reference search
- Writing only a product requirement document
- Pure visual style generation without a concrete UI component or pattern
- Searching stock photos or illustrations unless the user explicitly asks

## Core principle

Precise design reference search depends on three steps:

1. Parse the user’s product/design intent.
2. Translate it into multiple English search-query clusters.
3. Filter and explain references based on structural relevance, not just visual beauty.

A visually attractive shot is not a good reference unless it helps solve the user’s design problem.

## Required workflow

### 1. Parse the request

Extract the following fields from the user’s description:

- Device: mobile, web, tablet, desktop, watch, responsive
- Platform style: iOS, Android, Material, fintech, enterprise, consumer, SaaS, native app
- Component: bottom sheet, modal, action sheet, drawer, card, form, list, dashboard, navbar, tab bar, segmented control, menu, tooltip
- Interaction intent: choose, buy, sell, confirm, transfer, deposit, withdraw, filter, sort, switch, manage, compare, upgrade, subscribe
- Information structure: number of sections, number of buttons, groups, primary/secondary actions, progressive disclosure, tabs, accordion
- Visual hierarchy: primary CTA, secondary CTA, tertiary action, disabled state, danger action, grouped actions, elevated card, subtle link
- Industry context: finance, banking, investment, wealth management, crypto, e-commerce, health, productivity, travel, education
- Style descriptors: minimal, premium, dense, clean, calm, trustworthy, playful, high contrast, low contrast, native, card-based
- Constraints: must show all actions, no collapsed layer, high trust, low friction, accessibility, readable labels

If the user gives a Chinese description, keep the internal analysis Chinese-friendly but generate search queries in English — **except for ZCool 站酷, where queries must be in Chinese** (its index is Chinese-first; English terms return almost nothing).

### 2. Generate query clusters

Produce 8-20 English search queries, grouped into clusters.

Use short, high-signal queries. Do not generate long sentence-like queries.

Recommended clusters:

#### Component-first queries

Use when the component is clear.

Examples:

- bottom sheet actions
- bottom sheet buttons
- mobile action sheet
- mobile bottom sheet UI
- bottom sheet CTA
- action sheet mobile UI
- bottom drawer actions

#### Structure / hierarchy queries

Use when layout and grouping matter.

Examples:

- grouped buttons mobile UI
- primary secondary CTA mobile
- button group mobile app
- multiple CTA mobile UI
- action buttons hierarchy
- segmented action buttons
- card button group mobile

#### Scenario / industry queries

Use when the product domain matters.

Examples:

- finance app bottom sheet
- fintech app action sheet
- banking app modal
- investment app UI
- wallet app bottom sheet
- account selection mobile UI
- payment method bottom sheet
- transfer money app UI

#### Style / trust queries

Use when tone matters.

Examples:

- premium fintech mobile UI
- clean finance app UI
- trustworthy banking app UI
- minimal mobile modal UI
- native iOS action sheet

#### Alternative pattern queries

Use when the literal component may not return enough good results.

Examples:

- account selection card UI
- payment method selector UI
- buy investment mobile app
- fund purchase mobile UI
- wallet account switcher
- choose account mobile UI

### 3. Search strategy

When browsing/searching is available, search multiple query clusters instead of relying on one query.

**URL construction per Tier 1 platform** — convert each query into a real search URL:

| Platform | URL template | Spaces | Query language |
|----------|--------------|--------|----------------|
| Dribbble | `https://dribbble.com/search/{query}` | hyphens `-` | English |
| Behance | `https://www.behance.net/search/projects/{query}` | `%20` | English |
| Pinterest | `https://www.pinterest.com/search/pins/?q={query}` | `%20` | English |
| Figma Community | `https://www.figma.com/community/search?query={query}&resource_type=files` | `%20` | English |

Example — query `bottom sheet actions`:

- Dribbble: `https://dribbble.com/search/bottom-sheet-actions`
- Behance: `https://www.behance.net/search/projects/bottom%20sheet%20actions`
- Pinterest: `https://www.pinterest.com/search/pins/?q=bottom%20sheet%20actions`
- Figma Community: `https://www.figma.com/community/search?query=bottom%20sheet%20actions&resource_type=files`

**Tier 2 sources:**

- ZCool 站酷 — free-text search with **Chinese** keywords: `https://www.zcool.com.cn/search/content?word={中文关键词}` (e.g. `https://www.zcool.com.cn/search/content?word=金融App%20弹窗`).
- OnePageLove — browse by tag rather than free text: `https://onepagelove.com/tag/{tag}` (e.g. `https://onepagelove.com/tag/fintech`), or the full gallery `https://onepagelove.com/inspiration`.
- Mobbin / UX Archive / PageFlows — no clean public search URL; browse by app/category/flow after logging in where required.

Within each platform, run query clusters in this order:

1. Component-first queries
2. Scenario / industry queries
3. Structure / hierarchy queries
4. Alternative pattern queries
5. Style / trust queries

Platform order:

1. Dribbble (default)
2. Behance and Figma Community for structural, reusable, or full-flow references
3. Pinterest for style and cross-domain expansion
4. ZCool 站酷 when the product targets a Chinese-market look (query in Chinese)
5. OnePageLove for landing / one-page marketing sites
6. Mobbin / UX Archive / PageFlows for real app screens and interaction journeys

If Dribbble results are too visual-concept-heavy or not structurally useful, broaden to Behance, Pinterest, or Figma Community first, then Tier 2 sources.

### 4. Filter aggressively

Prioritize references that match the user’s structure and interaction problem.

Score each candidate from 1-5 on:

- Component match: Is it the same or very similar component?
- Structural match: Does it have the same number/type of groups, sections, or buttons?
- Hierarchy match: Does it show primary vs secondary actions clearly?
- Scenario match: Does it match the product domain or user intent?
- Practicality: Can the pattern be applied in a real product, not just a concept shot?
- Visual quality: Is it clean, polished, and usable?

Reject or deprioritize:

- Pure illustrations
- Branding mockups without usable UI structure
- Landing-page shots when the user needs mobile app components
- Concept art with unrealistic spacing or illegible text
- Shots that only match the industry but not the component
- Shots that only match the component but not the hierarchy problem

### 5. Explain reference value

For each selected reference, explain:

- What it is useful for
- Which part should be borrowed
- Which part should not be copied
- How it maps to the user’s design problem

Use practical design language, not generic praise.

Good explanation:

> This reference is useful for the way it separates primary actions into a visually dominant block and keeps the secondary action as a low-emphasis text/button row. It is useful for hierarchy, but the spacing is too loose for a finance transaction flow.

Bad explanation:

> This looks clean and modern.

### 6. Output format

Unless the user asks otherwise, output in Chinese.

Use this structure:

```markdown
## 我会这样搜索

### 1. 组件方向
- query 1
- query 2

### 2. 结构 / 层级方向
- query 1
- query 2

### 3. 场景方向
- query 1
- query 2

## 推荐搜索入口

- [bottom sheet actions](...)
- [mobile action sheet](...)
- [finance app bottom sheet](...)

## 精选参考

### 1. Reference title / source
链接：...
适合参考：...
不适合照搬：...
和你的需求的关系：...

### 2. Reference title / source
链接：...
适合参考：...
不适合照搬：...
和你的需求的关系：...

## 设计启发总结

- 结构建议：...
- 层级建议：...
- 视觉建议：...
- 风险提醒：...
```

If browsing results are unavailable or insufficient, provide the search queries and URLs, then clearly say that the actual image filtering still needs browsing or manual review.

## Special handling: bottom sheet with grouped buttons

When the user describes a bottom sheet containing multiple actions, especially “N actions in one highlighted group + one weaker action,” use these search clusters:

### Core component queries

- bottom sheet actions
- bottom sheet buttons
- mobile action sheet
- mobile bottom sheet UI
- bottom sheet CTA
- bottom drawer actions

### Grouping / hierarchy queries

- grouped buttons mobile UI
- primary secondary CTA mobile
- multiple CTA mobile UI
- action buttons hierarchy
- button group mobile app
- card button group mobile
- action list bottom sheet

### Finance-specific queries

- finance app bottom sheet
- fintech app action sheet
- investment app bottom sheet
- banking app modal
- wallet app bottom sheet
- account selection mobile UI
- payment method bottom sheet
- fund purchase mobile UI

### Better semantic alternatives

- choose account mobile UI
- account switcher mobile UI
- payment account selection
- investment account selection
- buy investment mobile app
- wallet account selector

For the specific pattern “three important actions + one weak action,” prioritize references that show:

- A visually unified primary action group
- A separated secondary action
- Clear gap or divider between action groups
- Different button weight, fill, border, or background treatment
- Readable labels without overloading the bottom sheet
- A safe and trustworthy hierarchy for financial decisions

Design interpretation hints:

- Three important actions can be treated as one grouped card, not three unrelated CTAs.
- The weaker action can be styled as text button, ghost button, or low-emphasis row.
- Avoid making all four buttons equal weight.
- Avoid hiding the secondary action if the user explicitly says not to collapse by default.
- In finance flows, avoid overly playful or high-saturation Dribbble styles unless the product brand supports it.

## Query quality rules

Prefer:

- `bottom sheet actions`
- `payment method bottom sheet`
- `account selection mobile UI`
- `primary secondary CTA mobile`

Avoid:

- `a bottom popup with four buttons where three are grouped and one is weak`
- `beautiful finance app design`
- `good UI inspiration`
- `button design`

Search platforms use titles and tags, not full product-requirement sentences.

## Final checks

Before answering, check:

- Did I generate multiple query directions instead of one literal query?
- Did I include Dribbble-friendly English terms?
- Did I separate component, structure, scenario, and style queries?
- Did I pick the right platform(s) for the need, and give real search URLs for each Tier 1 platform I used?
- If I used ZCool 站酷, did I write the queries in Chinese?
- Did I explain why each reference is useful?
- Did I avoid recommending beautiful but irrelevant visuals?
- Did I warn when a reference is not suitable to copy directly?
