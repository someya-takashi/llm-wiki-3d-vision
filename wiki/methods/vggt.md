---
type: method
aliases: [VGGT, Visual Geometry Grounded Transformer]
tags: [feed-forward-3d, structure-from-motion, multi-view-stereo, transformer, point-map, foundation-model]
concepts:
  - "[[structure-from-motion]]"
  - "[[multi-view-stereo]]"
related:
  - "[[methods/dust3r]]"
  - "[[methods/colmap]]"
sources:
  - "[[sources/2025-vggt]]"
year: 2025
updated: 2026-06-03
---

# VGGT（Visual Geometry Grounded Transformer）

**VGGT**（Wang ら, Oxford VGG / Meta AI, CVPR 2025）は、1〜数百枚の画像から**カメラ・深度マップ・点マップ・点トラックという 3D 復元の主要成果物を 1 回の順伝播（feed-forward）で 1 秒未満に予測する巨大 Transformer**（約 12 億パラメータ）。古典の [[structure-from-motion]]／[[multi-view-stereo]] が前提としてきた**反復最適化（[[bundle-adjustment]]）をほぼ捨て**、ニューラルネット 1 発で最適化ベース手法（COLMAP・DUSt3R・MASt3R・VGGSfM）を上回った、ニューラル優先 3D 復元の到達点。詳細な背景・全実験・限界は要約 [[sources/2025-vggt]] に、全文訳は [[translations/2025-vggt]] にある。

## 位置づけ

[[structure-from-motion]] と [[multi-view-stereo]] を**1 つの基盤モデルに統合**した手法。系譜は次のとおり。

| 段階 | 手法 | 特徴 |
|---|---|---|
| 古典 SfM/MVS | COLMAP（[[methods/colmap]]） | 幾何＋反復最適化（マッチ→三角測量→BA） |
| 微分可能 SfM | VGGSfM | 学習＋微分可能 BA で end-to-end 化（幾何最適化は残る） |
| 2 枚直接復元 | [[methods/dust3r]]（DUSt3R）/ MASt3R | カメラ無しで画像対から点群を直接（要・対ごと融合） |
| **多視点・多タスク feed-forward** | **VGGT (2025)** | 数百枚を 1 発で全 3D 属性、後処理ほぼ不要 |

DUSt3R が始めた「ニューラル 3D 復元」を、**多視点（2 枚→数百枚）・多タスク（カメラ＋深度＋点マップ＋トラック）**へ一般化した。

## 仕組み

- **入力**: N 枚の画像（最初の 1 枚が世界座標基準、以降は順不同・置換同変）。
- **バックボーン**: DINOv2 で各画像をトークン化＋カメラ/レジスタトークンを付加。**Alternating-Attention（AA）**＝「フレーム内注意」と「全画像横断の大域注意」を L=24 層交互に（cross-attention は不使用）。最小限の 3D 帰納バイアスで大量の 3D 注釈データから学習。
- **ヘッド**: カメラトークン→**カメラヘッド**（9 次元のカメラ）、画像トークン→**DPT ヘッド**（深度マップ・点マップ・不確実性・トラッキング特徴）。トラッキングは CoTracker2 流用。点マップは最初のカメラ座標系で**視点不変**。
- **多タスク学習がカギ**: カメラ・深度・点マップは互いに導出可能（冗長）だが、**全部を明示予測させると精度向上**。推論時は「深度＋カメラ→逆投影」で点群を作る方が点マップ直接より高精度。
- **訓練**: 多タスク損失。17 種の大規模 3D データ、64×A100×9 日、約 12 億パラメータ。

数式・全表は [[sources/2025-vggt]] / [[translations/2025-vggt]] を参照。

## 強みと弱み

**強み**: 反復最適化ほぼ無しで SfM/MVS/マッチング/トラッキングを SOTA（カメラ姿勢・DTU 深度・ETH3D 点マップ・ScanNet 2 視点マッチで [[methods/superglue]]/[[methods/loftr]]/Roma 超え）／0.2 秒の高速／未学習データに強い汎化／事前学習特徴が新規視点合成・動的トラッキングの汎用バックボーンに。BA を足せばさらに向上。

**弱み**: 魚眼/パノラマ非対応・極端回転や大きな非剛体変形で失敗／多フレームでメモリ急増（200 枚で 40GB）／後最適化 BA はまだ有効＝幾何最適化の利益が残る／巨大モデル・巨大データ・大計算資源依存／動的・時間構造は弱い。

## 関連ページ

- 中心概念: [[structure-from-motion]] ・ [[multi-view-stereo]]
- 関連概念: [[image-matching]] ・ [[bundle-adjustment]]
- 先行・比較: [[methods/dust3r]]（未作成, 起点）・[[methods/colmap]]（古典 SfM）・[[methods/superglue]] / [[methods/loftr]]（マッチング比較）・[[methods/aliked]]（評価 front-end）
- 原典: [[sources/2025-vggt]] ・ [[translations/2025-vggt]]
- データ: [[datasets/megadepth]] ・ [[datasets/scannet]] ほか
