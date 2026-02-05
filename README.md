# KATHERINE v1.0.0

**Knowledge Agent for Tactical Hypothesis, Expert Reasoning, Insight and Next-gen Evidence**

Strategic Intelligence Architect for APOLLO Patent Analysis Platform

---

## 概要

KATHERINEは、特許分析プラットフォーム「APOLLO」の上流工程を支援する分析設計アシスタントです。

「こんな分析がしたいんだけど、どうすればいいかな？」という漠然としたニーズを、AIとの対話を通じて具体的な**仮説**・**母集団設計**・**分析手順**へと落とし込みます。APOLLOでの分析を始める前に、KATHERINEで分析の設計図を描きましょう。

ツール名は、アポロ計画の成功を支えたNASAの数学者キャサリン・ジョンソン（Katherine Johnson）に敬意を表して名付けました。

## Overview

KATHERINE is an analysis design assistant that supports the upstream workflow of the APOLLO patent analysis platform. It leverages AI to transform users' vague analytical needs into concrete hypotheses, appropriate population designs, and recommended analysis workflows.

Named in honor of Katherine Johnson, the brilliant NASA mathematician whose calculations were critical to the success of the Apollo missions.

---

## 主な機能

- **3ステップのガイド付きフロー**: 仮説構築 → 母集団設計 → 分析設計を順番に進められます
- **AIによる仮説生成支援**: Google Gemini APIを活用し、対話形式で仮説を練り上げます
- **APOLLOモジュールの自動推奨**: 分析の目的に応じて、最適なモジュールと使い方を提案します
- **クイックスタート・テンプレート**: よくある分析シナリオ5種類をワンクリックで開始できます
- **Markdownエクスポート**: 作成した設計内容をコピーして、そのまま分析メモとして活用できます

## Key Features

- **3-Step Guided Flow**: Hypothesis Construction → Population Design → Analysis Planning
- **AI-Assisted Hypothesis Generation**: Interactive hypothesis building powered by Google Gemini API
- **Automatic APOLLO Module Recommendation**: Suggests optimal modules based on analysis objectives
- **Quick Start Templates**: 5 pre-configured analysis scenarios
- **Markdown Export**: Copy and use each design result

---

## クイックスタート・テンプレート

| テンプレート | 想定シーン |
|------------|----------|
| 🔍 競合ベンチマーキング | 「A社とうちの技術の違いを明らかにしたい」 |
| 🗺️ 技術ロードマップ作成 | 「この技術がどう発展してきたか知りたい」 |
| 🌱 新規参入領域の探索 | 「まだ誰も手をつけていない領域を見つけたい」 |
| 📦 自社技術の棚卸し | 「うちの特許ポートフォリオを整理したい」 |
| 📰 市場・技術環境分析 | 「論文やニュースも含めて動向を把握したい」 |

## Quick Start Templates

| Template | Description |
|----------|-------------|
| 🔍 Competitor Benchmarking | Technology comparison with specific competitors |
| 🗺️ Technology Roadmap | Understanding technology evolution over time |
| 🌱 Whitespace Exploration | Discovering untapped technology areas |
| 📦 Portfolio Audit | Understanding your patent portfolio |
| 📰 Environment Analysis | Integration with papers, news, and policies |

---

## 必要なもの

- モダンブラウザ（Chrome、Firefox、Safari、Edge）
- Google AI API Key（[Google AI Studio](https://aistudio.google.com/app/apikey)で無料取得可）

## Requirements

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Google AI API Key (obtain from [Google AI Studio](https://aistudio.google.com/app/apikey))

---

## 使い方

1. `katherine.html` をブラウザで開きます
2. 画面上部にGoogle AI API Keyを入力します
3. テンプレートを選ぶか、分析したいテーマを自由に入力します
4. KATHERINEとやりとりしながら、仮説・母集団・分析手順を詰めていきます
5. 完成したら、各タブの「コピー」ボタンでMarkdown形式で取得できます

## Usage

1. Open `katherine.html` in your browser
2. Enter your Google AI API Key
3. Select a template or enter your analysis theme
4. Complete hypothesis, population, and analysis design through conversation with KATHERINE
5. Use the "Copy" button in each tab to get results in Markdown format

---

## 対応するAPOLLOモジュール

KATHERINEは以下のAPOLLOモジュールについて、用途に応じた推奨と使い方の説明ができます。

| モジュール | できること |
|-----------|----------|
| 🌍 ATLAS | 出願件数推移、ランキング、ライフサイクル分析など基本統計 |
| 💡 CORE | 独自の分類ルールを定義してマトリクス分析 |
| 🚀 Saturn V | AIによる技術クラスタリングと2Dマップ生成 |
| 📈 MEGA | 特定出願人の技術ポジション変化を時系列で追跡 |
| 🧭 Explorer | キーワード分析、急上昇ワード検出、2社間比較 |
| 🔗 CREW | 発明者・出願人の共願ネットワーク分析 |
| 🦅 EAGLE | Saturn Vのマップをインタラクティブに探索 |
| 🌌 NEBULA | 特許＋論文＋ニュース＋政策の統合分析 |
| 📝 VOYAGER | 分析結果からAIレポートを自動生成 |

## APOLLO Module Support

KATHERINE can recommend and explain the following APOLLO modules:

| Module | Function |
|--------|----------|
| 🌍 ATLAS | Basic Statistics & Overview |
| 💡 CORE | Classification Rules & Matrix Analysis |
| 🚀 Saturn V | AI Semantic Clustering |
| 📈 MEGA | Time-Series Dynamic Analysis |
| 🧭 Explorer | Keyword Analysis & Competitor Comparison |
| 🔗 CREW | Human Network Analysis |
| 🦅 EAGLE | Interactive Technology Map |
| 🌌 NEBULA | Environment Analysis (Patent + NPL) |
| 📝 VOYAGER | AI Report Generation |

---

## 技術仕様

| 項目 | 内容 |
|-----|-----|
| フロントエンド | HTML / CSS / JavaScript（シングルファイル） |
| AI API | Google Gemini API (gemini-2.5-flash) |
| Markdown処理 | Marked.js |
| サーバー | 不要（ブラウザのみで動作） |

## Technical Specifications

- **Frontend**: HTML, CSS, JavaScript (single file)
- **AI API**: Google Gemini API (gemini-2.5-flash)
- **Markdown Processing**: Marked.js
- **No Server Required**: Runs entirely in the browser

---

## 制約事項

**APOLLOの特性に起因する制約があります：**

- **日本特許が主な分析対象です** — APOLLOはJ-PlatPat等から取得した日本特許に最適化されています。海外特許の分析には向いていません。
- **扱えないデータがあります** — パテントファミリー規模、被引用数、引用数、権利範囲の広さ、特許価値スコアなどはAPOLLOで分析できないため、KATHERINEもこれらを前提とした設計は提案しません。

**その他：**

- Google AI API Keyが必要です（無料枠で十分利用可能）

## Limitations

- **Japanese Patents as Main Target**: APOLLO is optimized for Japanese patents from J-PlatPat, etc. Not suitable for overseas patent analysis.
- **Unavailable Data**: Patent family size, forward/backward citations, claim scope, patent value scores are not supported.
- **API Key Required**: Google AI API Key is required (free tier available)

---

## ライセンス

MIT License

## License

MIT License

---

## 作者

© 2026 しばやま

## Author

© 2026 Shibayama

---

## 関連プロジェクト

- **APOLLO** — 特許分析プラットフォーム本体
- **VOYAGER** — AIレポート生成ツール

## Related Projects

- **APOLLO** — Patent Analysis Platform
- **VOYAGER** — AI Report Generator

---

## 更新履歴

### v1.0.0 (2026-02-05)
- 初回リリース
- 3ステップ・ガイド付きフローを実装
- クイックスタート・テンプレート5種類を搭載
- APOLLOモジュール自動推奨機能を搭載

## Changelog

### v1.0.0 (2026-02-05)
- Initial release
- Implemented 3-step guided flow
- Added 5 quick start templates
- Added APOLLO module auto-recommendation
