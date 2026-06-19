# Guaui UI Skill（$ui）｜Codex 全局 UI 架构 Skill

Guaui 是一个给 Codex 用的全局 UI 架构 Skill，专门解决 AI 做 UI 容易“模板化、AI 味重、不像真实产品”的问题。它适合做企业官网、SaaS 官网、App UI、小程序 UI、后台管理系统、医疗 App、金融 App、AI 产品官网和旧 UI 改造。

调用命令：

```text
$ui
```

你可以把它理解成一个“UI 方向盘”：不是让 AI 一上来就乱写页面，而是先帮 AI 判断你要做什么界面、该参考什么风格、先出预览图/方向，再开始实现，最后再检查有没有“AI 味”。

## 关键词

Codex Skill、Codex UI Skill、AI UI 设计、AI 做 UI、UI 架构、UI 工作流、Product Design、Stitch、企业官网设计、SaaS 官网、App UI、小程序 UI、后台管理系统、医疗 App UI、金融 App UI、AI 产品官网、Mobbin、Saaspo、21st.dev、Craftwork。

English keywords: Codex skill, AI UI design, UI architecture, product design workflow, SaaS landing page, app UI, dashboard UI, healthcare UI, finance UI, mini program UI, anti AI-looking UI.

## 先说痛点

很多人用 AI 做 UI，会遇到这些问题：

- 页面一眼看上去很“AI”，紫蓝渐变、发光卡片、空洞大标题，到处都很像模板。
- 企业官网不像企业官网，SaaS 页面不像真正能卖产品的页面。
- App、小程序、网页混在一起，手机界面做得像压缩版网页。
- 医疗、金融这类需要信任感的界面，被做得太花，反而不专业。
- 后台、仪表盘留白太大，表格、筛选、状态、详情这些真正要用的东西不够清楚。
- AI 还没想明白风格和结构，就直接开始写代码，最后改起来很累。

## Guaui 怎么解决

Guaui 的思路很简单：

1. 先判断你要做的是官网、SaaS、App、小程序、后台、医疗、金融，还是已有 UI 改造。
2. 再选择合适的参考网站和风格方向。
3. 优先调用 Product Design / Stitch 先出预览，确定方向后再写代码。
4. 实现完成后，再按清单检查：有没有 AI 味、手机端是否正常、按钮和文字是否挤在一起、状态是否完整。

也就是说，它不是只追求“炫”，而是让不同类型的产品长得像它本来该有的样子。

## 核心特点

- 先定 UI 方向，再写代码：减少返工。
- 先出预览图或方向稿：用户确认后再实现。
- 按产品类型选参考：官网、SaaS、App、小程序、医疗、金融、后台不会混成一种风格。
- 内置反 AI 味检查：避免默认紫蓝渐变、发光卡片、卡片套卡片和空洞大标题。
- 小白可安装：自带中文 `GuauiSkillInstaller.exe`，可以一键迁移到 Codex 技能目录。

## 适合做什么

- 企业官网：稳重、有品牌感、结构清楚。
- SaaS 官网：突出产品价值、转化路径清楚。
- AI 产品官网：科技感可以有，但不做成千篇一律的发光模板。
- App / 小程序：更像真实手机产品，重视流程和操作效率。
- 医疗 App：干净、可信、低干扰。
- 金融 App：克制、清楚、强调安全感。
- 后台 / 仪表盘：信息密度高，筛选、表格、状态、详情更好用。
- 旧 UI 优化：先找问题，再定方向，再重做。

## 它会参考哪些网站

- Saaspo：适合看 SaaS、企业官网、产品官网的整体结构。
- Craftwork Curated Websites：适合找更高级、更有设计感的网站方向。
- 21st.dev：适合参考组件、按钮、卡片、表格、导航这些具体 UI。
- Mobbin：适合参考 App、小程序、移动端流程。

## 这个包里有什么

```text
guaui-skill-package/
  guaui/                    Codex 真正读取的 Skill 文件夹
  GuauiSkillInstaller.exe   中文一键迁移小工具
  README.md                 当前介绍
```

`guaui/` 文件夹是必须的，它里面的 `SKILL.md` 和 `references/` 是 Skill 的核心。

`GuauiSkillInstaller.exe` 是给不想手动复制文件夹的用户用的。打开后会检测当前 Skill 是否已经在 Codex 技能目录里，如果不在，可以一键迁移。如果目标目录已经有同名文件夹，它会自动改成 `guaui1`、`guaui2` 这种名字，避免覆盖已有内容。

## 安装方法

推荐方式：

1. 下载这个仓库。
2. 双击 `GuauiSkillInstaller.exe`。
3. 点击“一键迁移到 Codex 技能目录”。
4. 迁移完成后，在 Codex 里输入 `$ui 加上你的想法`。

如果 Codex 没有立刻识别 `$ui`，重启 Codex 后再试。

手动方式：

把 `guaui` 文件夹复制到：

```text
C:\Users\你的用户名\.codex\skills\guaui
```

## 怎么使用

最简单的写法：

```text
$ui 帮我做一个企业级 AI 官网，先出预览方向，不要太有 AI 味
```

更多例子：

```text
$ui 做一个医疗 App 首页，参考 Mobbin，风格干净可信，先给我预览
```

```text
$ui 帮我重做这个后台页面，优先提升信息密度和表格可读性
```

```text
$ui 做一个 SaaS 官网，参考 Saaspo 和 21st.dev，先定方向再写代码
```

## 一句话总结

Guaui 让 Codex 做 UI 时先想清楚“像什么、给谁用、该怎么落地”，再开始动手，减少模板味和 AI 味。

## Search / SEO

Guaui UI Skill is a Chinese-first global UI architecture workflow for Codex. It helps Codex design and build less generic AI UI by routing website, SaaS, mobile app, mini program, dashboard, healthcare, finance, and product UI tasks through references, preview, implementation, and final review.
