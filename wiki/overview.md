---
type: overview
updated: 2026-06-03
---

# Overview — 3D Vision 全体の総括

このページは 3D Vision（2D 画像・動画から 3 次元の幾何・運動・意味を復元／理解する一連のコンピュータビジョン分野）の俯瞰図。原典を取り込む（ingest）たびに、分野の潮流やパラダイムシフトを反映して随時更新する。

> まだ原典を 1 件も取り込んでいないため、本ページは枠組みのみ。最初の ingest 後に各セクションを埋めていく。

## このリポジトリが扱う範囲

- **Image matching（画像間対応付け）** — 複数画像間で同じ 3D 点に対応する画素を見つける。SfM・SLAM・retrieval の土台。
- **Structure-from-Motion（SfM）/ SLAM** — 複数視点の画像群からカメラ姿勢と 3D 構造を推定する。
- **Multi-View Stereo（MVS）/ 3D reconstruction** — 既知のカメラ姿勢から密な 3D 形状（点群・メッシュ）を復元する。
- **Novel View Synthesis（NVS, 新規視点合成）** — NeRF・3D Gaussian Splatting 等の放射輝度場（radiance field）表現で未観測視点の画像を生成する。
- **3D object detection（3 次元物体検出）** — LiDAR・画像から 3D バウンディングボックスを推定する。自動運転で中心的。
- **Video 認識** — 時系列の動画から動き・行動・3D 構造を理解する。
- **ロボティクス応用** — 上記を統合した知覚・地図構築・操作（manipulation）への展開。

## 主要な系譜（取り込みに応じて加筆）

### Image matching（画像マッチング）

3D Vision パイプラインの最初の一歩。2 画像間の対応点を求め、その質が後段（姿勢推定・SfM・位置推定）すべてを左右する（→ [[image-matching]]）。設計は 2 系譜に分かれる。

- **検出器ベース（detector-based）**: 「検出 → 記述 → マッチング」。SIFT/ORB（手作り）→ **[[methods/superpoint]]（2018）**（自己教師あり Homographic Adaptation で検出＋記述を学ぶ深層 front-end）→ **[[methods/superglue]]（2020）**（マッチング過程を GNN＋自己/相互注意＋最適輸送で**エンドツーエンド学習**に置き換えた「learnable middle-end」）→ **[[methods/lightglue]]（2023）**（SuperGlue を作り直し、**問題の難易度に応じた適応計算**で 2〜4 倍高速・学習容易化）。実務では「SuperPoint＋SuperGlue/LightGlue」が定番。弱点は、低テクスチャ・反復パターンで再現性のある特徴点を出せないこと。
- **検出器フリー（detector-free）**: 検出を捨て密な対応を直接出す。NCNet 系（4D コストボリューム＋近傍合意）→ **[[methods/loftr]]（2021）** が、SuperGlue の自己/相互注意を継承しつつ**検出器を外し**、Transformer の大域受容野で大域的合意を取って低テクスチャ耐性を大きく改善。検出器フリー研究の転換点。

評価は屋内 [[datasets/scannet]]・屋外 [[datasets/megadepth]] での姿勢推定 AUC などで行う。

## 関連ページ

- カタログは [[index]] を参照。
