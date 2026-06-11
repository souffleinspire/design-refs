# design-reference-search

**简体中文** | [English](README.en.md)

> 一个 Claude Code skill，把模糊的 UI/UX 设计需求翻译成 Dribbble 能搜出好结果的英文查询，并解释每张参考为什么值得抄、哪里不能照搬。
>
> A Claude Code skill that translates fuzzy UI/UX design intents into high-signal English queries for Dribbble (and similar platforms), filters out pretty-but-irrelevant shots, and explains *why* each reference is useful.

## 为什么有这个 skill

直接在 Dribbble 搜「底部弹窗 4 个按钮」是搜不到东西的。设计参考平台的标签和标题是英文，需要用 **component / hierarchy / scenario / style** 四类专业词汇组合查询才能命中。

这个 skill 做了三件事：

1. 把自然语言需求解析成结构化字段（设备、组件、层级、场景、风格）
2. 生成 8–20 条专业英文查询，分组覆盖不同搜索角度
3. 跑搜索、筛掉「好看但结构对不上」的参考，并解释每张图能借鉴什么、不能照搬什么

## 安装

```bash
# 单用户 skill（推荐）
mkdir -p ~/.claude/skills/design-reference-search
cp SKILL.md ~/.claude/skills/design-reference-search/

# 或放在项目级
mkdir -p .claude/skills/design-reference-search
cp SKILL.md .claude/skills/design-reference-search/
```

重启 Claude Code 或开新会话即可。

## 触发方式

任意语言都能触发：

**中文**
- 帮我找参考图 / 搜一些 Dribbble 图 / 有没有类似的视觉参考
- `/design-reference-search 我要做一个底部弹窗，4 个按钮 3+1 分组`

**English**
- Find me design references for a mobile checkout flow
- I need UI inspiration for a fintech dashboard
- Show me Dribbble examples of grouped action buttons

**其他语言**：日文、韩文等理论上也支持，skill 会把意图翻译成英文 query 再搜。

## 输出格式

```
## 我会这样搜索
### 1. 组件方向 / 2. 结构层级 / 3. 场景 / 4. 风格
- query 1
- query 2
...

## 推荐搜索入口
- [可点开的 Dribbble / Mobbin / Behance 链接]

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

1. **不搜字面词**——把意图翻译成设计师在 Dribbble 上用的术语
2. **不只看好看**——按 component / structure / hierarchy / scenario / practicality / visual quality 六个维度打分
3. **告诉你哪里不能抄**——每条参考都说明借鉴边界，避免照搬概念稿到生产环境

## Version

- **1.1.0** — 增加多语言触发支持（英文 / 日文 / 韩文等自然语言）
- **1.0.0** — 初版，中文 + 英文显式触发，金融/移动端场景预设

## License

MIT
