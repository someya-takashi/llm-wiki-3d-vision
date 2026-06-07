---
type: concept
aliases: [Image Matching, Local Feature Matching, 局所特徴マッチング]
tags: [image-matching, correspondence, feature-matching, 3d-vision]
related:
  - "[[structure-from-motion]]"
methods:
  - "[[methods/superpoint]]"
  - "[[methods/aliked]]"
  - "[[methods/superglue]]"
  - "[[methods/lightglue]]"
  - "[[methods/loftr]]"
  - "[[methods/efficient-loftr]]"
sources:
  - "[[sources/2018-superpoint]]"
  - "[[sources/2020-superglue]]"
  - "[[sources/2021-loftr]]"
  - "[[sources/2023-lightglue]]"
  - "[[sources/2023-aliked]]"
  - "[[sources/2024-efficient-loftr]]"
updated: 2026-06-03
---

# Image Matching（画像マッチング / 局所特徴マッチング）

**Image matching（画像マッチング）**、とりわけ **local feature matching（局所特徴マッチング）** は、2 枚以上の画像の間で「同じ 3 次元の点を写している画素同士」を対応づける問題。求まった対応（correspondence）は、カメラ姿勢推定・[[structure-from-motion]]（SfM）・SLAM・視覚的位置推定（visual localization）・[[multi-view-stereo]] など、画像から 3 次元を復元するほぼすべてのタスクの**入り口**になる。3D Vision のパイプラインの最初の一歩であり、ここでの対応の質が後段すべての精度を左右する。

## なぜ難しいか

同じ点でも、視点・照明・スケール・ぼけが変われば見た目は大きく変わる。さらに「のっぺりした壁」や「反復する床模様」のような領域では、そもそも目印になる点が乏しい／紛らわしい。マッチングは、こうした変化に頑健（robust）で、かつ誤対応（outlier）を抑えた対応集合を作ることが目標になる。

## 2 つの設計系譜

### 1. 検出器ベース（detector-based）

古典的な「検出 → 記述 → マッチング」の 3 段パイプライン。

1. **検出（detection）**: コーナー等の関心点（interest point）を選ぶ。
2. **記述（description）**: 各点の周囲を記述子（descriptor）ベクトルにする。
3. **マッチング（matching）**: 記述子の近い点同士を最近傍探索などで対応づける。

代表例: **SIFT・ORB**（手作り特徴）。学習ベースの front-end（検出＋記述）には **[[methods/superpoint]]**（自己教師あり）をはじめ R2D2・DISK・ALIKE・**[[methods/aliked]]**（疎な変形記述子で軽量・幾何不変）など多くの系統がある。そして検出済みの点をグラフニューラルネットワーク＋注意で賢く対応づける matcher が **[[methods/superglue]]**。実務では「front-end（[[methods/superpoint]] / [[methods/aliked]] 等）で点と記述子を出し → matcher（[[methods/superglue]] / [[methods/lightglue]]）でマッチング」という組み合わせが定番。

とくに [[methods/superglue]]（2020）は、それまで最近傍探索＋手作りヒューリスティクス（比率テスト・相互チェック・RANSAC）に委ねられていた段階 3〜4 の**マッチング過程そのものを、最適輸送（optimal transport）を解くエンドツーエンド学習に置き換えた**転換点で、検出器（front-end）と SfM/SLAM（back-end）の間に座る「学習可能な middle-end」という整理を打ち出した。後継の [[methods/lightglue]]（2023）は、その SuperGlue を作り直し、**問題の難しさに応じて推論コストを変える適応計算**で大幅に高速・学習容易化した（SuperPoint+LightGlue が SuperPoint+SuperGlue を置き換えつつある）。これらが検出器ベース系譜の到達点と言える。

弱点は段階 1。検出器が両画像で「再現性のある（repeatable）」点を出せないと、後段がいかに優秀でも対応は取れない。低テクスチャ・反復パターン・大視点変化で破綻しやすい。次の検出器フリー系は、まさにこの段階 1 を取り除くことで弱点を断つ。

### 2. 検出器フリー（detector-free）

検出段階を捨て、画素単位の密な対応を直接求める。検出器の再現性問題を回避でき、目印の乏しい領域でも対応候補を持てる。

- **NCNet 系**: 全対応を 4D コストボリュームに並べ、4D 畳み込みで**近傍合意（neighborhood consensus）**を強制。受容野が局所に限られるのが弱点。
- **[[methods/loftr]]（2021）**: Transformer の自己注意・相互注意で**大域的合意（global consensus）**を取り、粗から細へ準密（semi-dense）マッチを生成。検出器フリー手法に注意機構を本格導入した転換点で、本概念ページの中心的な代表手法。
- **[[methods/efficient-loftr]]（2024）**: LoFTR を作り直し、**集約注意（トークン間引き）と 2 段階相関精緻化**で約 2.5 倍高速化しつつ高精度化。準密なのに疎の [[methods/lightglue]] を速度で上回り、検出器フリーを大規模・低遅延用途に届かせた。LoFTR→Efficient LoFTR は疎側の [[methods/superglue]]→[[methods/lightglue]] に対応する高速化。

### （補）3D 基盤モデルによるマッチング

近年は、3D 復元の基盤モデルが副産物としてマッチングも解く。**[[methods/vggt]]（2025）** は 2 視点マッチング専用ではないのに、その点トラッキングヘッドが ScanNet-1500 で [[methods/superglue]]・[[methods/loftr]]・Roma を上回る相対姿勢精度を出した。マッチングが「専用タスク」から「[[structure-from-motion]] 基盤モデルの一機能」へ吸収されつつある兆し。

## 評価のしかた

マッチング単体の指標（matching score, recall）は検出器ベース前提のものが多く、検出器フリー手法には素直に当てはまらない。そのため実務では、マッチを下流タスクに通した**結果**で測ることが多い: ホモグラフィ推定のコーナー誤差 AUC、相対姿勢推定の姿勢誤差 AUC（RANSAC で基本行列を解く）、視覚的位置推定の成功率など。データセットは屋内 [[datasets/scannet]]、屋外 [[datasets/megadepth]]、ホモグラフィの [[datasets/hpatches]]、位置推定の Aachen Day-Night / InLoc などが標準。なお [[methods/superpoint]] が示したように、検出器単体では「再現性（repeatability）が高いこと」と「下流のマッチング・推定が良いこと」は一致せず、点が均等に散ってマッチに繋がるかが重要。

## 関連ページ

- 代表手法: [[methods/superpoint]]・[[methods/aliked]]（front-end）／[[methods/superglue]]・[[methods/lightglue]]（matcher）／[[methods/loftr]]・[[methods/efficient-loftr]]（検出器フリー）
- データセット: [[datasets/hpatches]] ・ [[datasets/scannet]] ・ [[datasets/megadepth]]
- 下流タスク・関連概念: [[structure-from-motion]] ・ [[multi-view-stereo]]
- 原典: [[sources/2018-superpoint]] ・ [[sources/2020-superglue]] ・ [[sources/2021-loftr]] ・ [[sources/2023-lightglue]] ・ [[sources/2023-aliked]] ・ [[sources/2024-efficient-loftr]]
- 全体像: [[overview]]
