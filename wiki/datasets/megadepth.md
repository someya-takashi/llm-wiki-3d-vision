---
type: dataset
aliases: [MegaDepth]
tags: [outdoor, internet-photos, depth-estimation, pose-estimation, image-matching, sfm]
modality: [rgb, multi-view]
tasks:
  - "[[image-matching]]"
related:
  - "[[datasets/scannet]]"
sources:
  - "[[sources/2020-superglue]]"
  - "[[sources/2021-loftr]]"
  - "[[sources/2023-lightglue]]"
  - "[[sources/2023-aliked]]"
  - "[[sources/2024-efficient-loftr]]"
  - "[[sources/2025-vggt]]"
year: 2018
updated: 2026-06-03
---

# MegaDepth

**MegaDepth**（Li & Snavely, CVPR 2018）は、**インターネット上の屋外観光地写真**から構築された大規模データセット。196 の屋外シーンの約 100 万枚の画像から成り、**COLMAP による [[structure-from-motion]] の疎な再構成**と、[[multi-view-stereo]] から計算した深度マップが付随する。元々は単眼深度推定（single-view depth）のために作られたが、正解の姿勢・深度・3D 点が得られるため、屋外の [[image-matching]] や姿勢推定の標準ベンチマークとしても定着している。

## なぜマッチング研究で重要か

同じ観光地（例: Sacre Coeur、St. Peter's Square）を**バラバラな日時・カメラ・視点で撮った雑多な写真**の集まりなので、**極端な視点変化・スケール変化・照明変化・反復する建築模様**が自然に含まれる。屋内の [[datasets/scannet]] が「低テクスチャ」を突くのに対し、MegaDepth は「大視点変化と反復パターン」を突く相補的な難所になっている。

## マッチング研究での使われ方

MegaDepth は屋外マッチング手法の**学習データ**として定着している。

- **[[methods/superglue]]（2020）**: 屋外モデルの**学習データ**。深度マップを持つ MegaDepth で学習し、評価は PhotoTourism/YFCC100M（別データ）で行うことで汎化を測った（[[sources/2020-superglue]]）。
- **[[methods/loftr]]（2021）**: 同じく**屋外モデルの学習データ**（学習時 長辺 840、検証時 1200 にリサイズ）。屋外相対姿勢推定の評価では DISK に倣い "Sacre Coeur"・"St. Peter's Square" から 1500 対をサンプリングし、検出器フリーの DRC-Net を AUC@10° で +61%、検出器ベースの SuperGlue を +13% 上回った（[[sources/2021-loftr]] 表3）。HPatches でのホモグラフィ推定用 LoFTR もこの MegaDepth 学習モデルを使う。
- **[[methods/lightglue]]（2023）**: 合成ホモグラフィで事前学習した後、MegaDepth で**微調整**。評価は **MegaDepth-1500**（St. Peters Square・Reichstag）での相対姿勢推定が中心で、後継として SuperGlue を 30% 高速で同等以上に上回る（[[sources/2023-lightglue]] 表2）。SuperGlue と学習が重ならない自前の **MegaDepth-1800** split（Sagrada Familia 等）でも優位を再確認。

- **[[methods/aliked]]（2023）**: front-end の**学習データ**として MegaDepth（DISK の対分割）＋ホモグラフィデータを併用。透視（遠近）画像対の教師信号として深度・姿勢を使う。
- **[[methods/efficient-loftr]]（2024）**: LoFTR と同じく MegaDepth で**訓練**し、その単一モデルで全タスク評価。MegaDepth-1500 の相対姿勢推定で最良準密 AspanFormer を約 2 倍速で上回る（[[sources/2024-efficient-loftr]] 表1）。
- **[[methods/vggt]]（2025）**: 17 種の大規模 3D データの 1 つとして MegaDepth を**訓練に使用**（feed-forward 3D 復元基盤モデルの訓練源）。

## 関連ページ

- 評価タスク: [[image-matching]]
- 関連概念: [[structure-from-motion]] ・ [[multi-view-stereo]]
- 対になる屋内データ: [[datasets/scannet]]
- 使用した手法: [[methods/superglue]] ・ [[methods/lightglue]] ・ [[methods/aliked]] ・ [[methods/loftr]] ・ [[methods/efficient-loftr]] ・ [[methods/vggt]]
