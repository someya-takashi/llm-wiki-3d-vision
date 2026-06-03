# Index — 3D Vision LLM Wiki カタログ

全ページの一覧。1 行 = 1 ページ（`- [[<slug>]] — <一行の説明>`）。ingest / query で新規ページを作るたびに更新する（CLAUDE.md §5）。

## Overview

- [[overview]] — 3D Vision 全体の総括ページ

## Sources

### Papers

- [[sources/2018-superpoint]] — SuperPoint: 自己教師ありの関心点検出と記述（CVPRW 2018）
- [[sources/2020-superglue]] — SuperGlue: GNN＋最適輸送による検出器ベース特徴マッチング（CVPR 2020）
- [[sources/2021-loftr]] — LoFTR: Transformer による検出器フリーな局所特徴マッチング（CVPR 2021）
- [[sources/2023-lightglue]] — LightGlue: 適応計算で高速化した SuperGlue 後継の深層マッチャー（ICCV 2023）

### Articles

## Translations

- [[translations/2018-superpoint]] — SuperPoint 全文訳（appendix 含む）
- [[translations/2020-superglue]] — SuperGlue 全文訳
- [[translations/2021-loftr]] — LoFTR 全文訳
- [[translations/2023-lightglue]] — LightGlue 全文訳（appendix 含む）

## Concepts

- [[image-matching]] — 画像マッチング／局所特徴マッチング（検出器ベース vs 検出器フリー）

略称リダイレクト（例: `SfM → [[structure-from-motion]]`）はここに併記する。

- 未作成（dangling）: [[structure-from-motion]], [[multi-view-stereo]]

## Methods

- [[methods/superpoint]] — SuperPoint（自己教師あり検出＋記述の深層 front-end、Homographic Adaptation）
- [[methods/superglue]] — SuperGlue（GNN＋attention＋最適輸送の検出器ベース matcher、learnable middle-end）
- [[methods/lightglue]] — LightGlue（SuperGlue 後継、適応計算で高速・学習容易な深層 matcher）
- [[methods/loftr]] — LoFTR（Local Feature TRansformer, 検出器フリーな準密マッチング）

略称リダイレクト（例: `3DGS → [[methods/3d-gaussian-splatting]]`）はここに併記する。

## Datasets

- [[datasets/hpatches]] — HPatches（平面ホモグラフィ・ベンチマーク。検出器/記述子/マッチング評価）
- [[datasets/scannet]] — ScanNet（屋内 RGB-D、姿勢・深度付き。屋内マッチング/姿勢推定の標準）
- [[datasets/megadepth]] — MegaDepth（屋外インターネット写真、SfM 再構成・深度付き）

- 未作成（dangling）: [[datasets/ms-coco]]（SuperPoint の自己教師学習に使う一般画像群）

## Questions

（query で得た比較表・分析等の成果物。まだありません）
