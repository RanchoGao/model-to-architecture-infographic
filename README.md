# Model to Architecture Infographic

一个面向 AI Agent（Claude Code、Codex、Cursor、Antigravity 等）的开源技能：将非结构化文档、系统设计、业务流程或方法论，通过 **「四维逻辑拆解 → 视觉生成 → 质量自检」** 工作流，稳定转化为 **ByteByteGo 风格的现代矢量技术架构信息图**。

> 解决 AI 直接画架构图的三个常见痛点：**文字乱码**、**只有孤立模块没有判断闭环**、以及 **“卡片字少看不懂细节，字多画面又变脏”** 的压缩悖论。

---

## 核心特性

- **先建模，再画图（四维逻辑拆解）**：拒绝把大段原文直接塞进画布，先提炼「元信息 / 核心组件（3–6 张）/ 主流程与菱形判断闭环 / 全局支撑层（左治理竖条 + 底观测横条）」。
- **双路线按需输出**：
  - **路线 A（AI 绘图提示词）**：填入结构化提示词模板，严格控字数（单卡 15–25 字），适合公众号、小红书、PPT 快速出图。
  - **路线 B（单文件零依赖 HTML/SVG）**：100% 精准中文、无错别字、双击即开，自带一键 **下载 SVG**（进 Figma/PPT 二次编辑）与 **导出 2x 高清 PNG**。
- **表里分层（静态传播 + 点击看 ELI5）**：
  - **表层纯净**：画布保持 100% 干净的 ByteByteGo 风格，导出静态图零干扰；
  - **里层展开**：点击任意模块卡片、菱形判断节点或支撑层，弹出轻量浮层查看 **补充使用说明 + 🧸 5岁版（ELI5）生活类比 + 别误会/边界提醒**。

---

## 效果预览

可直接下载并在浏览器双击打开体验示例：[examples/demo.html](./examples/demo.html)

<!--
放好截图后取消下方注释即可在 GitHub 首页直接展示：

| 纯净静态架构图（一键导出 2x PNG） | 点击模块查看补充说明 + 🧸 ELI5 浮层 |
| :---: | :---: |
| ![纯净静态架构图](./examples/preview-static.png) | ![点击查看 ELI5 浮层](./examples/preview-eli5.png) |
-->

---

## 快速安装

### 方式一：使用 `skills` CLI 一行安装（推荐）

```bash
npx skills add RanchoGao/model-to-architecture-infographic
```

支持自动安装到 Claude Code、Codex、Cursor、Antigravity 等兼容 Agent Skills 规范的工具。

### 方式二：手动安装

将本仓库的 `SKILL.md` 和 `references/` 文件夹复制到你的全局技能目录（例如 `~/.agents/skills/model-to-architecture-infographic/` 或 `~/.claude/skills/model-to-architecture-infographic/`）即可。

---

## 使用示例

安装完成后，在对话中直接把文档、笔记或想法发给 Agent，配合类似下面的指令即可触发：

- **直接生成可交互、可导出的单文件 HTML/SVG**：
  > 用 `model-to-architecture-infographic` 把这份 RAG 架构文档拆解成四维模型，并走路线 B 生成可点击看 ELI5 说明的单文件 HTML 架构图。
- **快速生成 AI 绘图提示词（适合公众号 / 小红书配图）**：
  > 用 `model-to-architecture-infographic` 走路线 A，把这套 AI Agent 工作流整理成一张 3:4 竖版的 ByteByteGo 架构图生图提示词。
- **先确认逻辑再出图**：
  > 先按 `model-to-architecture-infographic` 第一步给我输出四维建模拆解清单，我确认后再生成矢量图。

---

## 仓库结构

```text
model-to-architecture-infographic/
├── SKILL.md                          # 技能主定义（四维建模 + 双路线工作流 + 自检）
├── references/
│   ├── image-prompt-template.md      # 路线 A：8 色职能映射表与 AI 绘图提示词模板
│   └── svg-html-spec.md              # 路线 B：Design Tokens、矢量规范与表里分层 ELI5 浮层规范
├── examples/
│   └── demo.html                     # 可双击打开的成品示例（支持点击看 ELI5 与一键导出）
├── README.md
└── LICENSE
```

---

## License

[MIT](./LICENSE) © 2026 [RanchoGao](https://github.com/RanchoGao)
