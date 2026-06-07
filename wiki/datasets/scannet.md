---
type: dataset
aliases: [ScanNet]
tags: [indoor, rgbd, 3d-reconstruction, pose-estimation, image-matching]
modality: [rgbd, multi-view]
tasks:
  - "[[image-matching]]"
related:
  - "[[datasets/megadepth]]"
sources:
  - "[[sources/2020-superglue]]"
  - "[[sources/2021-loftr]]"
  - "[[sources/2024-efficient-loftr]]"
  - "[[sources/2025-vggt]]"
year: 2017
updated: 2026-06-03
---

# ScanNet

**ScanNet**（Dai ら, CVPR 2017）は、**屋内シーンの RGB-D（カラー＋深度）映像**を大規模に集めた注釈付きデータセット。1613 本の単眼シーケンスから成り、各フレームに**正解のカメラ姿勢と深度マップ**、さらに 3 次元の表面再構成や意味ラベルが付く。屋内 3D Vision（3 次元復元・姿勢推定・[[image-matching]]）の標準ベンチマークとして広く使われる。

## なぜマッチング研究で重要か

ScanNet の屋内シーンは、**のっぺりした壁・床、反復する家具模様、広いベースライン（視点差の大きい画像対）**を多く含む。これは特徴点検出器が再現性のある点を出しにくい「難しい条件」であり、低テクスチャ耐性を測る格好の試験場になる。正解の姿勢・深度があるため、2 画像間の正解対応を再投影で機械的に生成でき、マッチング手法の教師信号にも評価にも使える。

## マッチング研究での使われ方

ScanNet の屋内姿勢推定設定を**現在の形に定義したのは [[methods/superglue]]**（[[sources/2020-superglue]]）である。

- **[[methods/superglue]]（2020）**: 時間差や SfM 共可視性で対を選ぶ従来流を「易しすぎる」と退け、正解姿勢・深度から計算した重なりスコアで**広ベースラインの困難な対**を選別。**230M 学習対・1500 テスト対**という設定を確立し、屋内マッチング/姿勢推定の標準ベンチマークにした。
- **[[methods/loftr]]（2021）**: 上の SuperGlue 設定を**そのまま踏襲**（学習 230M 対、評価 1500 対・640×480）。LoFTR はこの低テクスチャな屋内設定で検出器ベースの SuperGlue を大きく上回り、検出器フリー設計の効果が最も顕著に出た（[[sources/2021-loftr]] 表2）。
- **[[methods/efficient-loftr]]（2024）**: 屋外 MegaDepth 訓練モデルを **ScanNet-1500** で評価（データセット間の汎化）。LoFTR より約 2 倍速く同等精度（[[sources/2024-efficient-loftr]] 表1）。
- **[[methods/vggt]]（2025）**: ScanNet で訓練し、**ScanNet-1500** を 2 視点マッチング評価に使用。専用設計でないトラッキングヘッドが SuperGlue/LoFTR/Roma を上回った（[[sources/2025-vggt]] 表4）。

正解の姿勢・深度があるため、2 画像間の正解対応を再投影で機械的に生成でき、各手法とも教師信号にも評価にも使っている。

## 関連ページ

- 評価タスク: [[image-matching]]
- 対になる屋外データ: [[datasets/megadepth]]
- 使用した手法: [[methods/superglue]] ・ [[methods/loftr]] ・ [[methods/efficient-loftr]] ・ [[methods/vggt]]
