# 3D Vision LLM Wiki — スキーマ

このリポジトリは Andrej Karpathy が提唱した「LLM Wiki」パターンに基づく、**3D Vision（2D 画像・動画から 3 次元の幾何・運動・意味を復元／理解する一連のコンピュータビジョン分野）** 領域のパーソナル・ナレッジベースです。具体的には image matching（画像間対応付け）、video 認識、SfM（Structure-from-Motion, 複数視点の画像群からカメラ姿勢と疎な 3D 構造を同時推定する手法）、3D reconstruction（3 次元復元）、3D Gaussian Splatting / NeRF などの放射輝度場による新規視点合成、3D object detection（3 次元物体検出）、ロボティクス応用などを扱います。LLM（あなた）が wiki を**読み・書き・更新する側**、ユーザーは**情報源のキュレーションと質問**を担当します。ユーザーは wiki を直接編集することはほぼありません。

このファイルは「あなた（LLM）」のための運用ルール書（スキーマ）です。ingest / query / lint の各オペレーションは skill として切り出してあり（§3）、それらの skill は本ファイルのスキーマ規約に従って実行してください。

---

## 1. ディレクトリ構成

```
3D Vision/
├── CLAUDE.md                ← このファイル（スキーマ）
├── .claude/skills/          ← オペレーション skill（ingest / query / lint）
├── raw/                     ← 原典（immutable, LLM は読むだけ）
│   ├── papers/              ← 論文 PDF（arXiv 等）
│   ├── articles/            ← ブログ記事・Webクリップ等の markdown
│   ├── images/              ← 記事に紐づかない単独画像
│   └── assets/              ← 記事内画像のローカル保存先
└── wiki/                    ← LLM が完全所有する markdown 群
    ├── index.md             ← カタログ（全ページの一覧）
    ├── log.md               ← 時系列ログ（append-only）
    ├── overview.md          ← 3D Vision 全体の総括ページ（随時更新）
    ├── sources/             ← 原典 1 件につき 1 ページの要約・解説
    ├── translations/        ← 原典の全文翻訳（要約せず一文ずつ正確に）
    ├── concepts/            ← 概念・カテゴリ（抽象レベル）の解説ページ
    ├── methods/             ← landmark な個別手法・モデルの解説ページ
    ├── datasets/            ← データセット・ベンチマークの解説ページ
    └── questions/           ← query で得た成果物（比較表・分析等）を保存
```

### 命名規約

- ファイル名は `kebab-case.md`（例: `structure-from-motion.md`、`3d-gaussian-splatting.md`）
- 原典の wiki ページ（sources/translations）は元ファイル名にあわせる（例: `raw/papers/2023-3d-gaussian-splatting.pdf` → `wiki/sources/2023-3d-gaussian-splatting.md`, `wiki/translations/2023-3d-gaussian-splatting.md`）
- **概念ページ（concepts/）は「抽象的な概念・カテゴリ」を単位にする**。スラグは概念の英語正式名称（略称ではなくフルネーム）。
  - 例: `novel-view-synthesis`, `structure-from-motion`, `multi-view-stereo`, `radiance-fields`, `3d-object-detection`, `image-matching`。
- **landmark な個別手法・モデルは `methods/<slug>.md` に専用ページを作ってよい**（3D Vision は手法が分野の軸になるため、PFN 版の「個別手法ページを作らない」ルールはこのプロジェクトでは適用しない）。
  - 例: `nerf`, `3d-gaussian-splatting`, `colmap`, `dust3r`, `superglue`。
  - **手法ページは必ず、属する上位概念ページ（concepts）へリンクする**（frontmatter の `concepts` と本文の双方）。逆に概念ページからは、その分野の代表手法として methods/ のページへリンクする。詳細な仕組み・実験・限界は手法ページ側に書き、概念ページ側は俯瞰と位置づけに徹する。
  - 専用ページを作るほど確立していない手法は、関連する概念ページ内に「代表手法」として記述するに留めてよい。専用ページ化の判断に迷ったら概念ページ内記述から始め、言及が増えたら独立させる。
- **主要なデータセット・ベンチマークは `datasets/<slug>.md` に専用ページを作る**。
  - 例: `kitti`, `scannet`, `tanks-and-temples`, `nuscenes`, `mip-nerf-360`。
  - **データセットページは、それが評価対象とする主要タスクの概念ページ（concepts）へリンクする**（frontmatter の `tasks` と本文の双方）。
- **個別の人物・組織の専用ページは作らない**。それらは関連する concept / method / dataset、または該当する `sources/` ページ内で言及する。
- 略称（SfM, MVS, NVS, BA, NeRF, 3DGS 等）は専用ページを作らず、対応する正式名称ページ（structure-from-motion, multi-view-stereo, novel-view-synthesis, bundle-adjustment 等）／手法ページにリダイレクトする位置づけで `index.md` に併記する。

### 言語ポリシー

- **wiki 内の解説文（sources / concepts / methods / datasets / questions / overview / index / log）は日本語**で書く
- **translations のみ、原典が英語であれば日本語訳**を作成する（原典が日本語であれば翻訳は作成しない）
- 固有名詞・術語は無理に和訳せず、初出時に「Structure-from-Motion（SfM, 複数視点の 2D 画像群からカメラ姿勢と疎な 3D 構造を同時推定する手法）」のように原語＋略称＋短い注釈を添える

### リンク規約

- 内部リンクは Obsidian の `[[wikilink]]` 記法を使う（`[[structure-from-motion]]` のように slug を直接書く）
- まだ存在しないページへのリンク（dangling link）も許容する。`lint` 時に未作成ページとして検出する
- 原典への参照は `[[sources/2023-3d-gaussian-splatting]]` のようにディレクトリ込みで書く。手法・データセットへの参照も `[[methods/nerf]]` `[[datasets/kitti]]` のようにディレクトリ込みで書いてよい（同名スラグの衝突を避けるため）

---

## 2. Frontmatter 規約

すべての wiki ページに YAML frontmatter を付与する。Obsidian Dataview で集計できるようにする。

**重要（Obsidian 互換）**: frontmatter 内で `[[wikilink]]` を値に使うときは**必ず引用符で囲む**（`"[[...]]"`）。裸の `[[...]]` は YAML では入れ子配列と解釈され、Obsidian で「無効なプロパティ」になる。リンクが複数あるフィールド（`related` / `sources` / `sources_used` / `concepts` / `tasks` / `methods`）は **YAML ブロックリスト**（各行 `  - "[[...]]"`）にする。単一リンク（`translation` / `source_page`）は `key: "[[...]]"` と引用符付きの 1 行で書く。本文（frontmatter 外）の `[[wikilink]]` は引用符不要（通常どおり）。

### sources/*.md

```yaml
---
type: source
source_path: raw/papers/2023-3d-gaussian-splatting.pdf
source_kind: paper            # paper | article | blog | video | podcast
title: "3D Gaussian Splatting for Real-Time Radiance Field Rendering"
authors: [Bernhard Kerbl, Georgios Kopanas, Thomas Leimkühler, George Drettakis]
year: 2023
venue: SIGGRAPH 2023
ingested: 2026-06-03
tags: [novel-view-synthesis, radiance-fields, real-time-rendering, 3d-reconstruction]
translation: "[[translations/2023-3d-gaussian-splatting]]"
---
```

### translations/*.md

```yaml
---
type: translation
source_path: raw/papers/2023-3d-gaussian-splatting.pdf
source_page: "[[sources/2023-3d-gaussian-splatting]]"
original_language: en
translated_to: ja
translated_at: 2026-06-03
---
```

### concepts/*.md

```yaml
---
type: concept
aliases: [NVS, Novel View Synthesis]
tags: [rendering, 3d-reconstruction, radiance-fields]
related:
  - "[[radiance-fields]]"
  - "[[structure-from-motion]]"
methods:                        # この概念に属する代表手法（methods/）
  - "[[methods/nerf]]"
  - "[[methods/3d-gaussian-splatting]]"
sources:
  - "[[sources/2020-nerf]]"
  - "[[sources/2023-3d-gaussian-splatting]]"
updated: 2026-06-03
---
```

### methods/*.md

```yaml
---
type: method
aliases: [3DGS, 3D Gaussian Splatting]
tags: [novel-view-synthesis, radiance-fields, real-time-rendering]
concepts:                       # 属する上位概念（concepts/）
  - "[[novel-view-synthesis]]"
  - "[[radiance-fields]]"
related:
  - "[[methods/nerf]]"
sources:
  - "[[sources/2023-3d-gaussian-splatting]]"
year: 2023
updated: 2026-06-03
---
```

### datasets/*.md

```yaml
---
type: dataset
aliases: [KITTI]
tags: [autonomous-driving, 3d-object-detection, depth-estimation]
modality: [lidar, stereo-image]   # データ種別（lidar / rgb / stereo-image / rgbd / multi-view 等）
tasks:                            # 主な評価タスク（concepts/）
  - "[[3d-object-detection]]"
  - "[[depth-estimation]]"
related:
  - "[[datasets/nuscenes]]"
sources:
  - "[[sources/2012-kitti]]"
year: 2012
updated: 2026-06-03
---
```

### questions/*.md

```yaml
---
type: question
asked: 2026-06-03
question: "NeRF と 3D Gaussian Splatting は新規視点合成でどちらが優れているか？"
sources_used:
  - "[[sources/2020-nerf]]"
  - "[[sources/2023-3d-gaussian-splatting]]"
---
```

---

## 3. オペレーション（ingest / query / lint）

主要オペレーションは **skill として切り出してある**。実行時は対応する skill の手順に従うこと（手順の本体は各 SKILL.md にあり、本ファイルには重複させない）。

- **ingest（原典の取り込み）** — `.claude/skills/ingest/SKILL.md`
  raw/ に置かれた論文・記事を読み、翻訳ファイル（translations）・要約ページ（sources）・関連する概念ページ（concepts）・landmark 手法ページ（methods）・データセットページ（datasets）を作成／更新し、index/log を更新する。**翻訳・要約・画像の具体テンプレと書式もこの skill 内に置いてある**。
- **query（質問への回答）** — `.claude/skills/query/SKILL.md`
  index から関連ページを辿り、`[[wikilink]]` 引用付きで回答する。必要なら成果物を `questions/` として保存する。
- **lint（健康診断）** — `.claude/skills/lint/SKILL.md`
  矛盾・古い記述・孤立ページ・dangling link・欠落クロスリファレンス・概念/手法/データセット間のリンク不備・データギャップを点検し、一覧で提示する。

共通方針：

- ingest は基本 **1 件ずつ**、ユーザーと対話しながら進める（1 件の ingest で 5〜15 ページが触られるのが普通）。
- 下記 §4（「機械的なまとめ」にしないルール）は、`translations/` を除くすべてのページ生成、および query の回答に **常時適用**する。

---

## 4. 「機械的なまとめ」にしない（最重要ルール）

`wiki/translations/` 以外のすべてのページ（sources / concepts / methods / datasets / questions / overview）および query の回答で守ること：

1. **略称は必ず初出時に展開する**。`SfM` → `SfM（Structure-from-Motion, 複数視点の 2D 画像からカメラ姿勢と疎な 3D 構造を同時推定する手法）` のように、**展開＋短い意味付け**をセットで書く。3D Vision で頻出する略称の例：SfM, MVS（Multi-View Stereo）, NVS（Novel View Synthesis）, BA（Bundle Adjustment, 再投影誤差を最小化してカメラ姿勢と 3D 点を同時最適化する処理）, NeRF（Neural Radiance Fields）, 3DGS（3D Gaussian Splatting）, SLAM（Simultaneous Localization and Mapping）, BEV（Bird's-Eye View, 鳥瞰図表現）。
2. **難概念は補足を入れる**。専門用語（例: radiance field（放射輝度場）, photometric loss（測光損失）, epipolar geometry（エピポーラ幾何）, bundle adjustment, volumetric rendering（体積レンダリング）, point cloud（点群）, pose estimation（姿勢推定））が出てきたら、その場で 1 文の補足説明を付ける。リンクで概念ページに飛べる場合でも、文脈で必要なら補足を残す。
3. **初学者の読者を想定する**。学部高学年〜修士 1 年程度の機械学習・コンピュータビジョン初学者が読んで「何のことを言っているか分からない」段落を作らない。逆に、自明な内容を冗長に説明するのも避ける。
4. **原典の章立てをそのままコピーしない**。要約ページの構造は ingest skill の要約テンプレートに従い、原典の構造を「再解釈」した形にする。
5. **「研究の意義」を自分の言葉で説明する**。原典の Abstract をなぞるだけにしない。「なぜこの結果が 3D Vision／機械学習分野にとって重要なのか」を 1〜2 文加える。
6. **既存 wiki との接続を明示する**。「3D Gaussian Splatting は [[radiance-fields]] を陽な点群表現で表し、[[methods/nerf]] が抱えていた描画速度の問題を解いた手法であり、[[novel-view-synthesis]] をリアルタイムに引き上げた」のように、既存知識（概念・手法・データセット）と結びつける一文を必ず入れる。

逆に、`wiki/translations/` では上記ルールは **適用しない**。翻訳ファイルでは補足・解釈・接続づけは一切せず、原典に忠実に訳すことに専念する。

---

## 5. index.md と log.md の運用

### index.md

カテゴリ別の全ページカタログ。1 行 = 1 ページ。フォーマット：

```markdown
- [[<slug>]] — <一行の説明>
```

セクション：
- Overview
- Sources（さらに paper / article 等に分けてよい）
- Translations
- Concepts
- Methods
- Datasets
- Questions

略称リダイレクト（例: `SfM → [[structure-from-motion]]`、`3DGS → [[methods/3d-gaussian-splatting]]`）は対応するセクション内に併記してよい。ingest / query で新規ページを作るたびに必ず更新する。

### log.md

時系列の append-only ログ。

```markdown
## [YYYY-MM-DD] ingest | <タイトル>

- 取り込み: `raw/papers/2023-3d-gaussian-splatting.pdf`
- 作成: [[sources/2023-3d-gaussian-splatting]], [[translations/2023-3d-gaussian-splatting]], [[methods/3d-gaussian-splatting]]
- 更新: [[concepts/novel-view-synthesis]], [[concepts/radiance-fields]], [[overview]], [[index]]
- メモ: ...
```

`grep "^## \[" log.md | tail -10` で直近の動きを追えるよう、必ずこのプレフィックス形式を守る。スキーマ変更は `## [YYYY-MM-DD] schema-update | <要点>` で記録する（§7）。

---

## 6. ツール

- **Obsidian**：wiki の閲覧・グラフビュー確認。ユーザーが裏側で開いている。
- **Obsidian Web Clipper**：記事を markdown 化して `raw/articles/` に保存。
- **Marp**：スライド出力が必要な質問への回答に使う（任意）。
- **Dataview**：frontmatter ベースの動的集計（任意）。

検索は規模が小さいうちは index.md ベースで十分。ページ数が増えてきたら `qmd` 等の導入を検討する。

---

## 7. このスキーマ自体について

このスキーマはユーザーと共進化する。運用していく中で「このカテゴリが必要」「このルールは緩めたい」となったら、ユーザーに提案してこの CLAUDE.md（およびオペレーション手順を持つ `.claude/skills/` 配下の SKILL.md）を更新する。スキーマ変更は log.md にも `## [YYYY-MM-DD] schema-update | <要点>` として記録する。
