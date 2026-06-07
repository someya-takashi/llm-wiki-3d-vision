---
type: dataset
aliases: [HPatches]
tags: [homography, image-matching, local-features, benchmark, planar]
modality: [rgb]
tasks:
  - "[[image-matching]]"
related:
  - "[[datasets/megadepth]]"
sources:
  - "[[sources/2018-superpoint]]"
  - "[[sources/2021-loftr]]"
  - "[[sources/2023-lightglue]]"
  - "[[sources/2023-aliked]]"
  - "[[sources/2024-efficient-loftr]]"
year: 2017
updated: 2026-06-03
---

# HPatches

**HPatches**（Balntas ら, CVPR 2017）は、**局所特徴（検出器・記述子）とマッチングを評価する標準ベンチマーク**。同一平面シーンを撮った画像列に**正解のホモグラフィ（homography, 平面どうしを結ぶ 3×3 射影変換）**が付き、推定したホモグラフィの良し悪しで手法を測れる。約 116 シーン・696 枚から成り、**57 シーンが大きな照明変化、59 シーンが大きな視点変化**を持つ二系統に分かれる。正解がホモグラフィなので評価が明快で、[[image-matching]] 研究で繰り返し使われる。

## なぜ重要か

正解対応を「3D 復元＋深度」ではなく**1 枚の平面ホモグラフィ**で与えられるため、用意・評価が軽い。照明系と視点系に分かれているので、**「明るさ変化に強いか」「視点変化に強いか」を切り分けて**測れるのが利点。標準指標は、推定ホモグラフィで画像四隅を写したときのコーナー誤差 AUC（ε=1/3/5 画素）、検出器の再現性（Rep）・位置誤差（MLE）、記述子の NN mAP・Matching Score など。

ただし**平面シーン限定**なので、一般の 3D 視差・非平面の難しさは測れない。屋内外の本格的な姿勢推定は [[datasets/scannet]]・[[datasets/megadepth]] が補う、という役割分担になっている。

## 各手法での使われ方

- **[[methods/superpoint]]（2018）**: 主要評価ベンチマーク。再現性（表3: 照明変化下で最良）とホモグラフィ推定（表4: LIFT・ORB を上回り SIFT と同等）の両方を HPatches で測定。「ORB は再現性最高だがホモグラフィ推定は最低」という教訓もここで示された。
- **[[methods/loftr]]（2021）**: ホモグラフィ推定の評価に使用。MegaDepth 学習の LoFTR がコーナー誤差 AUC で SuperGlue や検出器フリーの先行手法を大きく上回った（[[sources/2021-loftr]] 表1）。
- **[[methods/superglue]]（2020）**: 本論文は合成ホモグラフィ（Oxford-Paris 由来）で主に評価し、HPatches は付録で汎化確認に使用。
- **[[methods/lightglue]]（2023）**: ホモグラフィ推定の評価に使用。疎マッチャー中で最高精度（P）を出し、軽い DLT ソルバでも高精度、粗い 5px 閾値では疎なのに LoFTR を上回った（[[sources/2023-lightglue]] 表1）。なお RANSAC/MAGSAC 閾値を手法ごとに調整する公平な評価作法を採用。
- **[[methods/aliked]]（2023）**: front-end の主要評価ベンチ。最重要指標 MHA@3（ホモグラフィ精度）で超軽量な ALIKED-T(16) が 78.70% と最高（DISK は MMA 最高だが MHA は劣る）＝「マッチ数より推定変換の正しさ」を示す例（[[sources/2023-aliked]] 表IV）。回転・スケール不変性の評価も HPatches を加工して実施。
- **[[methods/efficient-loftr]]（2024）**: ホモグラフィ推定の評価に使用（上位1000マッチ制限）。AUC@3px 66.5 と LoFTR（65.9）超えで、準密として疎手法を大きく上回る（[[sources/2024-efficient-loftr]] 表2）。

## 関連ページ

- 評価タスク: [[image-matching]]
- 使用した手法: [[methods/superpoint]] ・ [[methods/aliked]] ・ [[methods/superglue]] ・ [[methods/lightglue]] ・ [[methods/loftr]] ・ [[methods/efficient-loftr]]
- 本格的姿勢推定で補完するデータ: [[datasets/scannet]] ・ [[datasets/megadepth]]
