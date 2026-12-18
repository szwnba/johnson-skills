<div align="center">

# 🧰 Johnson Skills

#### 我自己收藏和在用的 AI Skill / MCP / Prompt 个人工具箱

[![License](https://img.shields.io/badge/License-MIT-3B82F6?style=for-the-badge)](./LICENSE)
[![Skills](https://img.shields.io/badge/Skills-24-10B981?style=for-the-badge)](#-skills)
[![Prompts](https://img.shields.io/badge/Prompts-2-F59E0B?style=for-the-badge)](#-prompts)
[![MCP](https://img.shields.io/badge/MCP-1-8B5CF6?style=for-the-badge)](#-mcp)

![Agent Skills](https://img.shields.io/badge/Agent_Skills-Standard-D97706?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude_Code-Compatible-10B981?style=flat-square&logo=anthropic&logoColor=white)
![ZCode](https://img.shields.io/badge/ZCode-Compatible-3B82F6?style=flat-square)

</div>

个人仓库，只干三件事：

1. **备份** — 收藏的 skill 存本体，上游删库/跑路也不影响我重装
2. **自研** — 自己写的 skill、prompt、MCP 配方沉淀在这里
3. **一键恢复** — 换机器/重装环境时，从这里一条命令装回来

所有 skill 遵循 [Agent Skills](https://agentskills.io) 开放标准，Claude Code、ZCode、Codex 等 40+ Agent 通用。

> 🌐 在线展示页：**https://szwnba.github.io/johnson-skills/**

---

## 📋 目录

| 分类 | 数量 | 说明 |
|---|---|---|
| [Skills](#-skills) | 24 | 21 个第三方收藏（标注上游来源）+ 3 个自研工作流 |
| [Prompts](#-prompts) | 2 | 1 个自研（深度研究命令）+ 1 个收藏（卡兹克的人生意义设计师） |
| [MCP](#-mcp) | 1 | MCP 服务器配置配方与使用笔记 |

---

## 📦 安装方式

**方式一：让 Agent 自己装**（推荐）

在支持 Agent Skills 的工具里直接说：

```
帮我安装这个 skill：https://github.com/szwnba/johnson-skills/tree/main/skills/<skill-name>
```

例如 `skills/leader`、`skills/defuddle`。Agent 会自己 clone 到对应目录。

**方式二：命令行手动装**

```bash
git clone https://github.com/szwnba/johnson-skills /tmp/johnson-skills
cp -r /tmp/johnson-skills/skills/<skill-name> ~/.agents/skills/
```

**方式三：新机器整库恢复**

```bash
cp -r /tmp/johnson-skills/skills/* ~/.agents/skills/
```

> [!NOTE]
> 仓库地址：https://github.com/szwnba/johnson-skills

---

## 🗂 Skills

| 名字 | 一句话 | 来源 |
|---|---|---|
| 🧭 [**leader**](./skills/leader) | 把一句话的想法拆成 agent 能独立跑完的目标任务书（先实测调研，再一次性提问 ≤5 个） | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) |
| 🔥 [**aihot**](./skills/aihot) | AIHOT 中文 AI 资讯/热点/日报查询（匿名只读 API，免 key 免 MCP） | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) |
| 📐 [**hv-analysis**](./skills/hv-analysis) | 横纵分析法深度研究：纵轴发展史叙事 + 横轴竞品对比，产出 PDF 研究报告（与 [deep-research](./prompts/deep-research.md) prompt 同源） | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) |
| ✍️ [**khazix-writer**](./skills/khazix-writer) | 用卡兹克的口吻和节奏写公众号长文 | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) |
| 🧹 [**neat-freak**](./skills/neat-freak) | `/neat` 收尾：对齐项目文档、CLAUDE.md、agent 记忆，并审计规则执行情况 | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) |
| 💽 [**storage-analyzer**](./skills/storage-analyzer) | 磁盘存储分析：只读扫描 + 🟢🟡🔴 三色分级 + 交互式 HTML 报告，网页一键清理 | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) |
| 🎭 [**playwright-cli**](./skills/playwright-cli) | 微软官方 agent 浏览器自动化 CLI：导航/快照/点击/填表/测试生成/trace，附 11 篇参考文档 | [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) |
| 🧹 [**defuddle**](./skills/defuddle) | 网页 HTML 抽取为干净 Markdown（Defuddle CLI） | [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) |
| 🗃 [**obsidian-markdown**](./skills/obsidian-markdown) | Obsidian 风格 Markdown：wikilink、callout、frontmatter、嵌入语法 | [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) |
| ⌨️ [**obsidian-cli**](./skills/obsidian-cli) | 用 Obsidian CLI 读写 vault：笔记、任务、属性、插件开发 | [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) |
| 📊 [**obsidian-bases**](./skills/obsidian-bases) | 创建/编辑 Obsidian Bases（.base 数据库视图：过滤、公式、汇总） | [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) |
| 🎨 [**frontend-design**](./skills/frontend-design) | 前端视觉设计审美指引，避免模板味的默认设计 | [anthropics/skills](https://github.com/anthropics/skills) |
| ⚛️ [**vercel-react-best-practices**](./skills/vercel-react-best-practices) | Vercel 官方 React/Next.js 性能优化规则库（90+ 条规则） | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| 🔍 [**web-design-guidelines**](./skills/web-design-guidelines) | 按 Web Interface Guidelines 审查 UI 代码与可访问性 | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| 🔎 [**find-skills**](./skills/find-skills) | 让 agent 帮你发现和安装新 skill | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| 🔥 [**grill-me**](./skills/grill-me) | 用连环追问打磨一个方案或设计 | [mattpocock/skills](https://github.com/mattpocock/skills) |
| 🔥 [**grilling**](./skills/grilling) | 同上的持续拷问模式（触发词驱动） | [mattpocock/skills](https://github.com/mattpocock/skills) |
| ⚡ [**using-superpowers**](./skills/using-superpowers) | superpowers 生态入口：会话开始先查 skill 再动手 | [obra/superpowers](https://github.com/obra/superpowers) |
| 🧠 [**typesafe-ai**](./skills/typesafe-ai) | 用 TypeSafe System One（Jev）把自然语言/应用状态变成代码可用的类型化判断 | [typesafe-ai/skills](https://github.com/typesafe-ai/skills) |
| ⚙️ [**teardown**](./skills/teardown) | 把任意机器变成可拆解的 3D 模拟器（单页离线 HTML）：发动机/起落架/仿生兽，真实参数驱动 + 实时数据面板，还能逐帧录成 60fps 视频配程序化音效 | [elvarofficial/teardown](https://github.com/elvarofficial/teardown) |
| 🧬 [**darwin-skill**](./skills/darwin-skill) | Darwin Skill 2.0 自主 skill 优化器：9 维 rubric 评分 + git 棘轮爬山 + 独立 judge 子 agent 盲评 + test prompts 实测验证 + 成果卡片，改完只保留改进、遇退步自动回滚 | [alchaincyf/darwin-skill](https://github.com/alchaincyf/darwin-skill) |
| 🖼 [**gzh-illustration**](./skills/gzh-illustration) | 公众号配图双模式：AI 插画（agnes-ai 中转生图）+ 数据信息图（HTML 渲染截图），产物按库规嵌入 drafts/ 稿件 | 自研 |
| 📤 [**gzh-publisher**](./skills/gzh-publisher) | obsidian drafts/ 稿件 → 微信公众号完整发布管线：扫码登录、受信任粘贴注入正文、剪贴板传图、存草稿/群发 | 自研 |
| 📥 [**gzh-collector**](./skills/gzh-collector) | 公众号文章整站采集（微信读书路由）：App 关注 → bookId → 列表翻页 + 全文提取，一键落地 Markdown/JSON，断点续传 | 自研 |

> 收藏的 skill 版权归原作者所有，各自目录内保留了上游的 LICENSE（如有）。
> 本仓库仅作个人备份与快速重装用途，如原作者有异议可联系移除。

---

## ✍️ Prompts

| 名字 | 一句话 | 来源 |
|---|---|---|
| 📜 [**deep-research**](./prompts/deep-research.md) | 横纵分析法深度研究报告：纵向追发展史、横向比竞品，1~3 万字长文。原本是 ZCode 的 `/deep-research` 命令 | 自研 |
| 🧭 [**life-meaning-design**](./prompts/life-meaning-design.md) | 人生意义设计师：斯坦福《人生意义设计课》四阶段多轮对话，产出 5000~7000 字《个人意义设计手册》 | [数字生命卡兹克 · 公众号](https://mp.weixin.qq.com/s/d-MoIMsMdxtR9qw3dn-8sg) |

> 收藏的 prompt 版权归原作者所有，本仓库仅作个人备份，如原作者有异议可联系移除。

---

## 🔌 MCP

| 名字 | 一句话 | 来源 |
|---|---|---|
| 🎭 [**playwright-mcp**](./mcp/playwright-mcp.md) | Playwright 官方 MCP 服务器：无障碍树驱动的浏览器自动化（coding agent 场景官方更推荐 playwright-cli skill） | [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) |

收录格式与在用清单见 [./mcp](./mcp)。

---

## 📝 如何新增内容

**新增一个收藏 skill：**

```bash
cp -r ~/.agents/skills/<skill-name> skills/<skill-name>
```

然后在本文件 Skills 表格加一行（名字/一句话/来源链接），commit。

**新增一个自研 prompt：**

把文件放进 `prompts/`，在本文件 Prompts 表格加一行。

**新增一个收藏 prompt：**

同样放进 `prompts/`，文件头注明作者、出处与版权，表格「来源」列标原作者和原文链接。

**新增一个 MCP：**

在 `mcp/` 下建 `<名称>.md`，按 [mcp/README.md](./mcp/README.md) 里的模板写。

---

## 📄 许可证

本仓库的自研内容（自研 prompts、自研 skill、文档）以 [MIT](./LICENSE) 开源。
第三方 skill 与收藏 prompt 的许可与版权归原作者，见各自目录或文件头说明。
