# Model to Architecture Infographic

[简体中文](./README.md) | [**English**](./README.en.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md)

An open-source skill for AI Agents (Claude Code, Codex, Cursor, Antigravity, etc.) that reliably turns unstructured documents, system designs, business processes, or methodologies into **modern ByteByteGo-style vector technical architecture infographics** through a **"four-dimensional logic decomposition → visual generation → quality self-check"** workflow.

> Solves the three most common pain points when letting AI draw architecture diagrams directly: **garbled text**, **isolated modules with no closed decision loop**, and the **compression paradox** of "too little text on a card to show the details, too much text and the canvas gets dirty."

![Demo preview: interactive architecture diagram with clickable ELI5 overlays](./examples/demo-preview.gif)

---

## Core Features

- **Model first, then draw (four-dimensional logic decomposition)**: Instead of cramming raw text onto the canvas, first distill the essentials: **meta information**, **core components (3–6 cards)**, the **main flow with diamond-shaped decision loops**, and the **global support layer (a governance vertical bar on the left + an observability horizontal bar at the bottom)**.
- **Two output tracks, chosen as needed**:
  - **Track A (AI drawing prompts)**: Fill in structured prompt templates with strict character limits (15–25 characters per card). Perfect for quickly producing visuals for WeChat Official Accounts, Xiaohongshu, and slide decks.
  - **Track B (single-file, zero-dependency HTML/SVG)**: 100% accurate Chinese text, no typos, opens with a double-click, and ships with one-click **Download SVG** (for further editing in Figma/PPT) and **Export 2x HD PNG**.
- **Layered surface and depth (clean static sharing + click for ELI5)**:
  - **Clean surface**: The canvas stays 100% clean in ByteByteGo style, so exported static images are free of distractions.
  - **Depth on demand**: Click any module card, diamond decision node, or support layer to open a lightweight overlay showing **extra usage notes + 🧸 ELI5 (explain-like-I'm-5) everyday analogies + "don't get it wrong" boundary reminders**.

---

## Preview and Case Gallery

All four cases below were generated directly by this skill using **Track B** (single-file, zero-dependency HTML; double-click to open, interact, and export):

### Case 1 · AI Engineering: "One Architecture Diagram to Understand Every AI Agent"

For AI developers, tech writers, and architecture docs — [Open the interactive example (ai-agent-architecture.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/ai-agent-architecture.html)

| Clean static architecture diagram (one-click 2x PNG export) | Click a module to see extra notes + 🧸 ELI5 overlay |
| :---: | :---: |
| ![AI Agent static architecture diagram](./examples/ai-agent-static.png) | ![AI Agent ELI5 overlay](./examples/ai-agent-eli5.png) |

### Case 2 · B2B Business: "AI Customer Service: Human-AI Collaboration and Ticket Closed-Loop Architecture"

For product managers, solution architects, and presentation decks — [Open the interactive example (ai-customer-service.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/ai-customer-service.html)

| Clean static architecture diagram (one-click 2x PNG export) | Click a decision diamond to see extra notes + 🧸 ELI5 overlay |
| :---: | :---: |
| ![AI Customer Service static architecture diagram](./examples/ai-customer-service-static.png) | ![AI Customer Service ELI5 overlay](./examples/ai-customer-service-eli5.png) |

### Case 3 · Content and Methodology: "The SOP Production Loop for a High-Quality Long-Form Article"

For knowledge creators, instructors, and PKM enthusiasts — [Open the interactive example (longform-writing-sop.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/longform-writing-sop.html)

| Clean static architecture diagram (one-click 2x PNG export) | Click a module to see extra notes + 🧸 ELI5 overlay |
| :---: | :---: |
| ![Long-form writing SOP static architecture diagram](./examples/longform-writing-sop-static.png) | ![Long-form writing SOP ELI5 overlay](./examples/longform-writing-sop-eli5.png) |

### Case 4 · Meta Case: "Infographic × Interactive Cognition Lab: Core Concepts of Two Skills"

Shows how to use this skill to map out complex concepts and framework relationships — [Open the interactive example (demo.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/demo.html)

| Clean static architecture diagram (one-click 2x PNG export) | Click a module to see extra notes + 🧸 ELI5 overlay |
| :---: | :---: |
| ![Two-skill core concepts static architecture diagram](./examples/preview-static.png) | ![Two-skill core concepts ELI5 overlay](./examples/preview-eli5.png) |

---

## Quick Install

### Option 1: One-line install with the `skills` CLI (recommended)

```bash
npx skills add RanchoGao/model-to-architecture-infographic
```

Automatically installs into tools that support the Agent Skills spec, including Claude Code, Codex, Cursor, and Antigravity.

### Option 2: Manual install

Copy `SKILL.md` and the `references/` folder from this repository into your global skills directory (for example, `~/.agents/skills/model-to-architecture-infographic/` or `~/.claude/skills/model-to-architecture-infographic/`).

---

## Usage Examples

Once installed, just send the document, notes, or idea to the agent in a conversation, along with instructions like the following to trigger it:

- **Generate an interactive, exportable single-file HTML/SVG directly**:
  > Use `model-to-architecture-infographic` to break this RAG architecture document down into a four-dimensional model, then follow Track B to generate a single-file HTML architecture diagram where you can click to read ELI5 notes.
- **Quickly generate AI drawing prompts (great for WeChat Official Account / Xiaohongshu visuals)**:
  > Use `model-to-architecture-infographic` with Track A to turn this AI Agent workflow into a 3:4 portrait ByteByteGo-style architecture image generation prompt.
- **Confirm the logic before generating**:
  > First follow step 1 of `model-to-architecture-infographic` and give me the four-dimensional modeling breakdown list; once I confirm, generate the vector diagram.

---

## Repository Structure

```text
model-to-architecture-infographic/
├── SKILL.md                          # Main skill definition (four-dimensional modeling + dual-track workflow + self-check)
├── references/
│   ├── image-prompt-template.md      # Track A: 8-color role mapping table and AI drawing prompt templates
│   └── svg-html-spec.md              # Track B: design tokens, vector specs, and layered surface/depth ELI5 overlay specs
├── examples/
│   ├── ai-agent-architecture.html    # Case 1: General AI Agent architecture (includes two preview images)
│   ├── ai-customer-service.html      # Case 2: AI customer service human-AI closed loop (includes two preview images)
│   ├── longform-writing-sop.html     # Case 3: Long-form writing SOP loop (includes two preview images)
│   └── demo.html                     # Case 4: Two-skill core concept relationship diagram (includes two preview images)
├── README.md                         # Simplified Chinese
├── README.en.md                      # English
├── README.ja.md                      # Japanese
├── README.ko.md                      # Korean
└── LICENSE
```

---

## License

[MIT](./LICENSE) © 2026 [RanchoGao](https://github.com/RanchoGao)
