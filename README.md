# Shunsuke

日本語 | [English](README.en.md)

**薬学 × データサイエンス・AIエンジニアリング**

創薬・構造生物学の領域で、**予測結果を鵜呑みにせず数値で確かめる解析パイプラインと、根拠をたどれる AI 支援ツール**を開発しています。

- **動かして試す**：[FoldLens ライブデモ](https://shunsuke-max.github.io/foldlens-portfolio/)（ブラウザ完結・実 AF3 データ搭載）
- **コードを見る**：[foldlens-core](https://github.com/Shunsuke-max/foldlens-core)（TypeScript・145テスト） / [VAMP721 解析](https://github.com/Shunsuke-max/vamp721-structural-ensemble)（Python・pytest）
- **サイトで見る**：[Morphē（ポートフォリオ）](https://shunsuke-max.github.io/)

---

## 主要プロジェクト

### 1. FoldLens — 根拠をたどれる AlphaFold 3 検証ツール

AlphaFold 3 の予測結果を、未公開データを外部送信せず端末内で比較・検証できる AI 研究支援ワークスペースです。

<a href="https://shunsuke-max.github.io/foldlens-portfolio/">
  <img src="https://raw.githubusercontent.com/Shunsuke-max/foldlens-portfolio/main/assets/real-af3-case1-overview.png" alt="FoldLens ライブデモ画面（実際の AlphaFold 3 出力をブラウザ内で解析）" width="100%" />
</a>

- **解決した課題**：総合スコア（例：`ipTM 0.79`）だけでは見落としやすい「形状は **5/5 一致** なのに界面の誤差予測（PAE）が高め（**11.0 Å**）」な例や、3鎖複合体での大きな配置ばらつき（全体 RMSD **60.3 Å**）、重複ファイルを自動検出
- **設計のポイント**：厳密な数値計算はローカルの Web Worker に任せ、6つの読み取り専用ツールを使う AI エージェント（最大4ステップ・Zod 4 検証）は観測結果をもとに説明する役割に分離
- **技術**：TypeScript, React, Express, Web Workers, 3Dmol.js, OpenAI Responses API, Zod, Electron, Vitest（**20ファイル・145テスト**）
- **リンク**：[ライブデモ](https://shunsuke-max.github.io/foldlens-portfolio/) · [コア実装](https://github.com/Shunsuke-max/foldlens-core) · [ケーススタディ](https://github.com/Shunsuke-max/foldlens-portfolio) · [macOS 配布](https://github.com/Shunsuke-max/foldlens-releases/releases)（認証・課金を含む製品本体は非公開）

---

### 2. VAMP721–PICALM1a — 構造アンサンブル解析パイプライン

拡散モデル BioEmu-2（`equilibrium` モード）でタンパク質複合体の候補構造をサンプリングし、事後検証まで一貫して組んだ Python パイプラインです。

<a href="https://github.com/Shunsuke-max/vamp721-structural-ensemble">
  <img src="https://raw.githubusercontent.com/Shunsuke-max/vamp721-structural-ensemble/main/assets/helix_and_contact_frequency.png" alt="VAMP721–PICALM1a の二次構造（DSSP αヘリックス率）と鎖間 Cα 接触頻度（<8 Å）" width="100%" />
</a>

- **見つけた課題**：BioEmu-2 の標準チェック（`check_physicality`）で **8/8 合格** した構造の中に、鎖間の原子衝突が残っていることを発見
- **設計と解決**：`SciPy cKDTree` による独自の重原子距離検査（`< 2.2 Å`）で **2フレーム（1.62 Å / 2.02 Å）** を特定。6/8/10 Å の感度分析・界面面積（平均 2,411.3 Å²）・`pytest` / `ruff` の GitHub Actions CI を整備
- **技術**：Python, Jupyter Notebook, BioEmu-2, PyTorch, MDTraj, SciPy, NumPy, pandas, Matplotlib, pytest
- **リンク**：[解析リポジトリ・実行済み Notebook](https://github.com/Shunsuke-max/vamp721-structural-ensemble)

---

### 3. AI 駆動のタンパク質設計ポートフォリオ

Anthropic × Adaptyv Protein Design Competition 2026（Open Track）に向けた、**EGFR / TfR1 / KRAS G12D pMHC** の設計条件整理・計算フロー構築・失敗ログの記録です。

- **取り組み**：文献・公開構造から要件を抽出し、生成・配列設計・再予測モデル（RFdiffusion3 / ProteinMPNN / LigandMPNN / Boltz-2 / AlphaFold 3 等）の役割分担と限界を整理
- **リンク**：[計算研究ポートフォリオ](https://github.com/Shunsuke-max/protein-design-portfolio)

---

## その他の制作物

| プロジェクト | 内容 | リンク |
| :--- | :--- | :--- |
| **Part5 Pro** | App Store 公開中の TOEIC Part 5 学習 iOS アプリ。復習間隔（SM-2）の登録・更新ロジックの仕様ずれを修正し回帰テストを追加。開発版の問題データ **3,966問（59ファイル）** を自動検査し、構造異常なしを確認したうえで内容面の改善課題を整理 | [詳細](https://github.com/Shunsuke-max/part5-pro-portfolio) · [App Store](https://apps.apple.com/jp/app/part5-pro/id6748593708) |
| **English Expressions** | 依存ライブラリなしの軽量 Web 学習サイト。実践会話（**108表現・168対話例**）と英検1級・議論（**300表現・900例文**）を収録し、検索・絞り込み・データ構造検証スクリプトを実装 | [リポジトリ](https://github.com/Shunsuke-max/eiken-grade1-speaking) |
| **Data Science Lab** | 直感・数式・実装・指導の4視点で学ぶバイリンガル教材（第1回：線形回帰。ブラウザ教材・理論・講師ノート・Notebook・テスト） | [リポジトリ](https://github.com/Shunsuke-max/data-science-lab) |
| **Hitokoto English** | 日常の英作文に AI フィードバックを返す個人開発 iOS アプリ（非公開） | — |

---

## 技術スタック

| 領域 | 主な技術・ツール |
| :--- | :--- |
| **データ分析・科学計算** | Python, Jupyter Notebook, Google Colab, NumPy, pandas, SciPy, Matplotlib, PyTorch, pytest |
| **構造生物学・分子解析** | MDTraj (DSSP / SASA / 接触解析), 3Dmol.js, py3Dmol |
| **生体分子 AI モデル** | AlphaFold 3, Boltz-2, BioEmu-2, RFdiffusion3, RFD4-Proteina, ProteinMPNN, LigandMPNN |
| **AI エージェント・Web** | TypeScript, React, Express, Web Workers, OpenAI Responses API, Zod, Electron, Supabase, Stripe |
| **モバイル・品質管理・CI** | Swift, SwiftUI, Core Data, Combine, Vitest, GitHub Actions, Fastlane |

---

## 設計ノート

- [AI 時代の科学ソフトウェア開発における UX ライティング](https://github.com/Shunsuke-max/foldlens-portfolio/blob/main/docs/ux-writing-in-scientific-ai.md)（FoldLens での改善実例・[8項目の文章品質チェックリスト](https://github.com/Shunsuke-max/foldlens-portfolio/blob/main/docs/ux-writing-checklist.md)）

---

## 研究・開発で大切にしていること

1. **予測と実験を混同しない**：予測信頼度や構造一致を結合の証明とみなさず、不確実性と反証条件を示す。
2. **検証を仕組みにする**：環境・パラメータ・失敗ログを残し、標準チェックの外側でも自動検査を走らせる。
3. **計算と AI の役割を分ける**：数値計算は決定論的コードに任せ、AI はその観測結果をもとに説明する。
4. **文章も品質として扱う**：自然さ・正確さ・用語の一貫性・情報量を、コードやテストと同じ基準でレビューする。
