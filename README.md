# design-refs

**简体中文** | [English](README.en.md)

> 一个 Claude Code skill，把模糊的 UI/UX 设计需求翻译成设计参考平台能搜出好结果的查询，跨 6 个平台给出可直接点开的搜索入口，并解释每张参考为什么值得抄、哪里不能照搬。
>
> A Claude Code skill that translates fuzzy UI/UX design intents into high-signal queries across 6 design platforms, filters out pretty-but-irrelevant shots, and explains *why* each reference is useful.

## 为什么有这个 skill

直接在 Dribbble 搜「底部弹窗 4 个按钮」是搜不到东西的。设计参考平台的标签和标题大多是英文，需要用 **component / hierarchy / scenario / style** 四类专业词汇组合查询才能命中；而且不同平台各有所长，单靠一个平台覆盖不全。

这个 skill 做了三件事：

1. 把自然语言需求解析成结构化字段（设备、组件、层级、场景、风格）
2. 生成 8–20 条专业查询，分组覆盖不同搜索角度
3. 跨平台跑搜索、筛掉「好看但结构对不上」的参考，并解释每张图能借鉴什么、不能照搬什么

## 搜索来源

**Tier 1 — 实操检索（有确定性 URL，自动拼真实链接）：**

| 平台 | 检索入口 | query 语言 | 擅长 |
|------|----------|-----------|------|
| Dribbble（默认） | `/search/{query}`（连字符） | 英文 | 概念稿、移动端组件、视觉风格 |
| Behance | `/search/projects/{query}` | 英文 | 完整案例、设计系统、端到端流程 |
| Pinterest | `/search/pins/?q={query}` | 英文 | 视觉发散、风格/情绪拓展、跨领域 |
| Figma Community | `/community/search?query={query}&resource_type=files` | 英文 | 可复用 UI kit / 组件 / 模板 |

**Tier 2 — 扩展（按需 / 按标签浏览）：**

| 平台 | 检索入口 | query 语言 | 擅长 |
|------|----------|-----------|------|
| ZCool 站酷 | `/search/content?word={关键词}` | **中文** | 国内审美、KV/banner、插画、品牌、国产 App |
| OnePageLove | `/tag/{tag}` | 英文标签 | 落地页 / 单页营销站 |
| Mobbin | 登录后按 app / 分类浏览 | — | 真实上线 App 的界面与流程 |
| UX Archive / PageFlows | 按流程浏览 | — | 交互流程 / 多屏旅程 |

> ⚠️ ZCool 站酷是国内平台，query **必须用中文**（英文几乎搜不到）；其余平台用英文。

## 安装

```bash
# 单用户 skill（推荐）
mkdir -p ~/.claude/skills/design-refs
cp -R SKILL.md references ~/.claude/skills/design-refs/

# 或放在项目级
mkdir -p .claude/skills/design-refs
cp -R SKILL.md references .claude/skills/design-refs/
```

重启 Claude Code 或开新会话即可。

## 触发方式

任意语言都能触发：

**中文**
- 帮我找参考图 / 搜一些 Dribbble 图 / 有没有类似的视觉参考
- `/design-refs 我要做一个底部弹窗，4 个按钮 3+1 分组`

**English**
- Find me design references for a mobile checkout flow
- I need UI inspiration for a fintech dashboard
- Show me Dribbble examples of grouped action buttons

**其他语言**：日文、韩文等理论上也支持，skill 会把意图翻译成对应平台的查询语言再搜。

## 输出格式

```
## 我会这样搜索
### 1. 组件方向 / 2. 结构层级 / 3. 场景 / 4. 风格
- query 1
- query 2
...

## 推荐搜索入口
- [可点开的 Dribbble / Behance / Pinterest / Figma Community / ZCool / OnePageLove 链接]

## 精选参考
### 1. Reference title / source
   适合参考：...
   不适合照搬：...
   和你的需求的关系：...

## 设计启发总结
- 结构建议
- 层级建议
- 视觉建议
- 风险提醒
```

## 适用场景

特别适合：

- 移动端组件（bottom sheet、modal、action sheet、tab bar、segmented control）
- CTA / 按钮组的主次层级
- 金融、电商、SaaS 产品的页面级参考
- Dashboard / 数据可视化布局
- Onboarding、表单、卡片、列表的结构对标

不适合：

- 没有具体组件或模式的「我想要好看的设计」
- 纯插画或品牌视觉
- 没参考阶段、要直接出最终设计稿

## 自定义

如果你的领域不在金融/电商，可以在 SKILL.md 的 `Special handling` 段加一段你的场景预设——预定义 component / scenario / style 查询簇，能显著提高首轮搜索精度。

## 工作流原则

skill 内部遵循三条原则：

1. **不搜字面词**——把意图翻译成设计师在各平台上用的术语
2. **不只看好看**——按 component / structure / hierarchy / scenario / practicality / visual quality 六个维度打分
3. **告诉你哪里不能抄**——每条参考都说明借鉴边界，避免照搬概念稿到生产环境

## Version

- **1.2.0** — 检索来源扩展到 6 个平台（Dribbble / Behance / Pinterest / Figma Community / ZCool 站酷 / OnePageLove），每个 Tier 1 平台给出可直接拼接的搜索 URL；新增 `references/query-playbook.md`；skill 更名为 `design-refs`
- **1.1.0** — 增加多语言触发支持（英文 / 日文 / 韩文等自然语言）
- **1.0.0** — 初版，中文 + 英文显式触发，金融/移动端场景预设

## License

MIT
