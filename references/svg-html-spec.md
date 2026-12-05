# 路线 B：可编辑单文件 HTML/SVG 架构信息图规范

当用户需要 **100% 精准的中文文字、清晰的矢量缩放、以及后续随时可改内容** 时，按本规范生成单文件 `.html`。

## 1. 设计系统（Design Tokens）

使用与参考图一致的低饱和度 SaaS 科技配色体系：

```css
:root {
  --bg-canvas: #ffffff;
  --text-primary: #1f2937;
  --text-secondary: #4b5563;
  --border-card: #d1d5db;
  --line-main: #4b5563;
  --line-dashed: #6b7280;

  /* 职能色板：主色（左侧色条） / 浅底色（内部子块） */
  --grey-main: #6b7280;    --grey-soft: #f3f4f6;
  --blue-main: #3b82f6;    --blue-soft: #dbeafe;
  --teal-main: #0d9488;    --teal-soft: #ccfbf1;
  --purple-main: #8b5cf6;  --purple-soft: #ede9fe;
  --green-main: #16a34a;   --green-soft: #dcfce7;
  --yellow-fill: #fef3c7;  --yellow-stroke: #d97706;
  --coral-main: #ea580c;   --coral-soft: #ffedd5;
  --amber-main: #c26d1f;   --amber-soft: #e7ddd3;
}
```

## 2. 字体与画布规范

- **字体栈**：`font-family: 'PingFang SC', 'Microsoft YaHei', 'Noto Sans SC', -apple-system, BlinkMacSystemFont, sans-serif;`
- **画布尺寸**：
  - 竖版架构图（类似参考图）：`viewBox="0 0 960 1280"`
  - 横版架构图（适合 PPT 宽屏）：`viewBox="0 0 1440 860"`
- **卡片结构（统一组件范式）**：
  - 外框：`<rect rx="12" ry="12" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.5" filter="url(#cardShadow)"/>`
  - 左侧彩色标签条：宽度 `28px–32px`，仅左侧上下圆角（用 `<path>` 或 `<clipPath>` 裁剪），内放白色粗体竖排文字（`writing-mode: tb` 或逐字 `<tspan>` 确保跨浏览器一致）。
  - 图标区：使用简洁 20x20 线性 SVG 图标（`stroke-width="1.8"`, `fill="none"`）。
  - 子内容块：圆角 `8px` 浅色背景矩形，内边距 `10px–12px`，行高宽松。
- **判断菱形**：
  - 使用 `<polygon>` 绘制对称菱形，填充 `--yellow-fill`，描边 `--yellow-stroke`，内部居中 1–2 行深色文字。
- **连线与箭头**：
  - 在 `<defs>` 中定义实线箭头 `#arrow-solid` 与虚线箭头 `#arrow-dashed`。
  - 使用正交圆角折线（`M ... L ... Q ...`）或平滑贝塞尔曲线，**严禁**连线穿过卡片文字区域。
  - 在分支线旁用白底小胶囊或干净空白处标注 `是` / `否` / `结果`。

## 3. 实用增强（让“内容可转化”更顺手）

在 HTML 页面顶部提供一个简洁的悬浮操作栏（打印/导出时自动隐藏 `@media print { .toolbar { display: none; } }`）：
1. **下载 SVG 按钮**：一键将 `<svg>` 导出为独立 `.svg` 文件，可直接拖入 Figma / Sketch / Draw.io / PPT 二次编辑。
2. **导出 PNG 按钮**：利用 Canvas 将 SVG 以 `2x` 高清倍率导出为 `.png` 图片，直接用于公众号、小红书或汇报文档。
3. **代码注释清晰**：在 SVG 源码中按 `<!-- 模块1：xxx -->`、`<!-- 连线：xxx -->` 分块注释，方便用户直接搜索中文并修改文字。

## 4. 表里分层：点击看“补充说明 + 🧸 ELI5”轻量浮层规范

为解决架构图“卡片字少看不懂细节、字多画面就变脏”的矛盾，路线 B 默认采用**表里分层**设计：
- **表层纯净**：不在 SVG 画布内堆叠额外角标或弹窗 UI，保证截图与导出 SVG/PNG 100% 干净。
- **里层按需展开**：给每个核心模块 `<g>`、判断菱形 `<g>` 和全局支撑层 `<g>` 添加 `class="interactive-node" data-node="<key>"`（鼠标悬停仅做极轻的高亮提示，支持键盘 `tabindex="0"` + `Enter/Space` 触发）。
- **数据结构（内联 JS `NODE_DETAILS` 词典）**：

```js
const NODE_DETAILS = {
  card_1: {
    title: "模块名称",
    tag: "左侧分类标签",
    usage: "补充使用说明：1–3 句讲清它什么时候触发、怎么实操或和上下游怎么配合。",
    eli5: "🧸 5岁版：1–2 句具象生活类比，不嵌套新术语。",
    boundary: "别误会：1 句点明该类比或模块的适用边界 / 常见误区。"
  }
};
```

- **浮层交互原则**：
  - 点击任意可交互节点时，在页面右侧或节点附近弹出干净的轻卡片（防视口溢出，支持点击空白处、关闭按钮或按 `Esc` 键关闭）；
  - 顶部工具栏附一句轻量提示（如 `点击图中任意模块或菱形，可查看补充说明与 🧸 ELI5 解释`），不增加额外复杂开关；
  - 导出 SVG / PNG 时只序列化 `<svg id="archSvg">`，浮层作为独立 HTML DOM 节点绝不污染导出的静态图。
