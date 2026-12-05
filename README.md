# Model to Architecture Infographic

[**简体中文**](./README.md) | [English](./README.en.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md)

一个面向 AI Agent（Claude Code、Codex、Cursor、Antigravity 等）的开源技能：将非结构化文档、系统设计、业务流程或方法论，通过 **「四维逻辑拆解 → 视觉生成 → 质量自检」** 工作流，稳定转化为 **ByteByteGo 风格的现代矢量技术架构信息图**。

> 解决 AI 直接画架构图的三个常见痛点：**文字乱码**、**只有孤立模块没有判断闭环**、以及 **“卡片字少看不懂细节，字多画面又变脏”** 的压缩悖论。

![演示预览：点击模块查看 ELI5 浮层的交互式架构图](./examples/demo-preview.gif)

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

## 效果预览与典型案例画廊

以下 4 个案例均由本技能按 **路线 B** 直接生成（单文件零依赖 HTML，双击即可打开交互与导出）：

### 案例 1 · AI 工程：《一张架构图，看懂所有 AI Agent 智能体》
适合 AI 开发者、技术博主、架构文档 —— [打开交互示例 (ai-agent-architecture.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/ai-agent-architecture.html)

| 纯净静态架构图（一键导出 2x PNG） | 点击模块查看补充说明 + 🧸 ELI5 浮层 |
| :---: | :---: |
| ![AI Agent 静态架构图](./examples/ai-agent-static.png) | ![AI Agent ELI5 浮层](./examples/ai-agent-eli5.png) |

### 案例 2 · B 端业务：《AI 智能客服：人机协同与工单闭环架构》
适合产品经理、解决方案架构师、汇报 PPT —— [打开交互示例 (ai-customer-service.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/ai-customer-service.html)

| 纯净静态架构图（一键导出 2x PNG） | 点击菱形判断查看补充说明 + 🧸 ELI5 浮层 |
| :---: | :---: |
| ![AI 智能客服静态架构图](./examples/ai-customer-service-static.png) | ![AI 智能客服 ELI5 浮层](./examples/ai-customer-service-eli5.png) |

### 案例 3 · 内容与方法论：《一篇高质量深度长文的 SOP 生产闭环》
适合知识创作者、讲师、PKM 玩家 —— [打开交互示例 (longform-writing-sop.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/longform-writing-sop.html)

| 纯净静态架构图（一键导出 2x PNG） | 点击模块查看补充说明 + 🧸 ELI5 浮层 |
| :---: | :---: |
| ![深度长文写作 SOP 静态架构图](./examples/longform-writing-sop-static.png) | ![深度长文写作 SOP ELI5 浮层](./examples/longform-writing-sop-eli5.png) |

### 案例 4 · 元案例：《信息图 × 交互认知实验室双技能核心概念》
展示如何用本技能梳理复杂概念与框架关系 —— [打开交互示例 (demo.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/demo.html)

| 纯净静态架构图（一键导出 2x PNG） | 点击模块查看补充说明 + 🧸 ELI5 浮层 |
| :---: | :---: |
| ![双技能核心概念静态架构图](./examples/preview-static.png) | ![双技能核心概念 ELI5 浮层](./examples/preview-eli5.png) |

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
│   ├── ai-agent-architecture.html    # 案例 1：AI Agent 智能体通用架构（含双预览图）
│   ├── ai-customer-service.html      # 案例 2：AI 智能客服人机协同闭环（含双预览图）
│   ├── longform-writing-sop.html     # 案例 3：深度长文写作 SOP 闭环（含双预览图）
│   └── demo.html                     # 案例 4：双技能核心概念关系图（含双预览图）
├── README.md                         # 简体中文
├── README.en.md                      # English
├── README.ja.md                      # 日本語
├── README.ko.md                      # 한국어
└── LICENSE
```

---

## License

[MIT](./LICENSE) © 2026 [RanchoGao](https://github.com/RanchoGao)
