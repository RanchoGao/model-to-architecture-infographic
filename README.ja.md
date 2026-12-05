# Model to Architecture Infographic

[简体中文](./README.md) | [English](./README.en.md) | [**日本語**](./README.ja.md) | [한국어](./README.ko.md)

AI Agent（Claude Code、Codex、Cursor、Antigravity など）向けのオープンソーススキルです。非構造化ドキュメント、システム設計、業務フロー、方法論を、**「4次元ロジック分解 → ビジュアル生成 → 品質セルフチェック」** というワークフローを通じて、**ByteByteGo 風のモダンなベクター技術アーキテクチャ図**へと安定して変換します。

> AI にアーキテクチャ図を直接描かせるときにありがちな3つの課題を解決します。**文字化け**、**孤立したモジュールだけで判断のクローズドループがない**、そして **「カードの文字が少ないと詳細が伝わらず、多すぎると画面が汚れる」という圧縮のパラドックス**です。

![デモプレビュー：モジュールをクリックして ELI5 を表示するインタラクティブなアーキテクチャ図](./examples/demo-preview.gif)

---

## 主な特徴

- **まずモデリング、それから作図（4次元ロジック分解）**：長い原文をそのままキャンバスに流し込むのではなく、まず「メタ情報 / コアコンポーネント（3〜6枚）/ メインフローとひし形の判断クローズドループ / 全体のサポート層（左のガバナンス縦バー＋下部の可観測性横バー）」を抽出します。
- **2つのルートを用途に応じて出力**：
  - **ルートA（AI 作図プロンプト）**：構造化プロンプトのテンプレートに入力し、文字数を厳格に管理（1カード15〜25文字）。WeChat 公式アカウント、Xiaohongshu、PPT 用の画像を素早く作るのに適しています。
  - **ルートB（単一ファイル・依存ゼロの HTML/SVG）**：100% 正確な中国語、誤字なし、ダブルクリックで開けます。ワンクリックの **SVG ダウンロード**（Figma/PPT で再編集可能）と **2x 高解像度 PNG 書き出し**を標準搭載。
- **表層と深層のレイヤリング（静的な共有＋クリックで ELI5）**：
  - **表層はクリーン**：キャンバスは 100% クリーンな ByteByteGo スタイルを保ち、書き出した静的画像にはノイズが一切入りません。
  - **深層は展開**：モジュールカード、ひし形の判断ノード、サポート層をクリックすると軽量なオーバーレイが開き、**補足の使い方説明＋🧸 5歳児版（ELI5）の日常アナロジー＋「勘違いしないで」/境界の注意点**を確認できます。

---

## プレビューとケースギャラリー

以下の4つのケースはすべて、本スキルの **ルートB** で直接生成したものです（単一ファイル・依存ゼロの HTML。ダブルクリックで開き、インタラクションと書き出しができます）：

### ケース1 · AI エンジニアリング：「1枚のアーキテクチャ図で AI Agent のすべてがわかる」

AI 開発者、技術ブロガー、アーキテクチャドキュメント向け — [インタラクティブ例を開く (ai-agent-architecture.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/ai-agent-architecture.html)

| クリーンな静的アーキテクチャ図（ワンクリックで 2x PNG 書き出し） | モジュールをクリックして補足説明＋🧸 ELI5 オーバーレイ |
| :---: | :---: |
| ![AI Agent 静的アーキテクチャ図](./examples/ai-agent-static.png) | ![AI Agent ELI5 オーバーレイ](./examples/ai-agent-eli5.png) |

### ケース2 · B2B 業務：「AI スマートカスタマーサービス：人と AI の協働とチケットのクローズドループアーキテクチャ」

プロダクトマネージャー、ソリューションアーキテクト、報告用 PPT 向け — [インタラクティブ例を開く (ai-customer-service.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/ai-customer-service.html)

| クリーンな静的アーキテクチャ図（ワンクリックで 2x PNG 書き出し） | ひし形の判断をクリックして補足説明＋🧸 ELI5 オーバーレイ |
| :---: | :---: |
| ![AI スマートカスタマーサービス静的アーキテクチャ図](./examples/ai-customer-service-static.png) | ![AI スマートカスタマーサービス ELI5 オーバーレイ](./examples/ai-customer-service-eli5.png) |

### ケース3 · コンテンツと方法論：「高品質な長文記事の SOP 生産クローズドループ」

ナレッジクリエイター、講師、PKM 愛好家向け — [インタラクティブ例を開く (longform-writing-sop.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/longform-writing-sop.html)

| クリーンな静的アーキテクチャ図（ワンクリックで 2x PNG 書き出し） | モジュールをクリックして補足説明＋🧸 ELI5 オーバーレイ |
| :---: | :---: |
| ![長文執筆 SOP 静的アーキテクチャ図](./examples/longform-writing-sop-static.png) | ![長文執筆 SOP ELI5 オーバーレイ](./examples/longform-writing-sop-eli5.png) |

### ケース4 · メタケース：「情報図 × インタラクティブ認知ラボ：2つのスキルのコアコンセプト」

本スキルで複雑な概念とフレームワークの関係を整理する方法を紹介します — [インタラクティブ例を開く (demo.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/demo.html)

| クリーンな静的アーキテクチャ図（ワンクリックで 2x PNG 書き出し） | モジュールをクリックして補足説明＋🧸 ELI5 オーバーレイ |
| :---: | :---: |
| ![2つのスキルのコアコンセプト静的アーキテクチャ図](./examples/preview-static.png) | ![2つのスキルのコアコンセプト ELI5 オーバーレイ](./examples/preview-eli5.png) |

---

## クイックインストール

### 方法1：`skills` CLI で1行インストール（推奨）

```bash
npx skills add RanchoGao/model-to-architecture-infographic
```

Claude Code、Codex、Cursor、Antigravity など、Agent Skills 仕様に対応するツールへ自動でインストールされます。

### 方法2：手動インストール

本リポジトリの `SKILL.md` と `references/` フォルダを、グローバルなスキルディレクトリ（例：`~/.agents/skills/model-to-architecture-infographic/` または `~/.claude/skills/model-to-architecture-infographic/`）にコピーするだけです。

---

## 使用例

インストール後、会話の中でドキュメントやメモ、アイデアをそのまま Agent に渡し、次のような指示を添えると起動します：

- **インタラクティブで書き出し可能な単一ファイル HTML/SVG を直接生成**：
  > `model-to-architecture-infographic` を使って、この RAG アーキテクチャ文書を4次元モデルに分解し、ルートBで ELI5 説明をクリックで見られる単一ファイル HTML のアーキテクチャ図を生成してください。
- **AI 作図プロンプトを素早く生成（WeChat 公式アカウント / Xiaohongshu の挿絵向け）**：
  > `model-to-architecture-infographic` のルートAで、この AI Agent ワークフローを 3:4 縦長の ByteByteGo 風アーキテクチャ図生成プロンプトにまとめてください。
- **ロジックを確認してから作図**：
  > まず `model-to-architecture-infographic` のステップ1に従って4次元モデリングの分解リストを出してください。確認したらベクター図を生成してください。

---

## リポジトリ構成

```text
model-to-architecture-infographic/
├── SKILL.md                          # スキル本体の定義（4次元モデリング＋2ルートのワークフロー＋セルフチェック）
├── references/
│   ├── image-prompt-template.md      # ルートA：8色の役割マッピング表と AI 作図プロンプトのテンプレート
│   └── svg-html-spec.md              # ルートB：デザイントークン、ベクター仕様、表層/深層レイヤーの ELI5 オーバーレイ仕様
├── examples/
│   ├── ai-agent-architecture.html    # ケース1：AI Agent の汎用アーキテクチャ（プレビュー画像2枚付き）
│   ├── ai-customer-service.html      # ケース2：AI スマートカスタマーサービスの人と AI の協働クローズドループ（プレビュー画像2枚付き）
│   ├── longform-writing-sop.html     # ケース3：長文執筆 SOP のクローズドループ（プレビュー画像2枚付き）
│   └── demo.html                     # ケース4：2つのスキルのコアコンセプト関係図（プレビュー画像2枚付き）
├── README.md                         # 簡体字中国語
├── README.en.md                      # 英語
├── README.ja.md                      # 日本語
├── README.ko.md                      # 韓国語
└── LICENSE
```

---

## ライセンス

[MIT](./LICENSE) © 2026 [RanchoGao](https://github.com/RanchoGao)
