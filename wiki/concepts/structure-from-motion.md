---
type: concept
aliases: [SfM, Structure-from-Motion, Structure From Motion]
tags: [structure-from-motion, 3d-reconstruction, camera-pose, bundle-adjustment, multi-view-geometry]
related:
  - "[[image-matching]]"
  - "[[multi-view-stereo]]"
  - "[[simultaneous-localization-and-mapping]]"
  - "[[bundle-adjustment]]"
  - "[[camera-calibration]]"
methods:
  - "[[methods/colmap]]"
  - "[[methods/vggt]]"
sources:
  - "[[sources/2023-understanding-sfm]]"
updated: 2026-06-04
---

# Structure-from-Motion（SfM）

**Structure-from-Motion（SfM, 動きからの構造復元）** は、**同じシーンを別々の視点から撮った複数の 2D 画像から、各画像のカメラ姿勢（どこから・どの向きで撮ったか）と、シーンの疎な 3D 構造（点群）を同時に推定する**技術。3D Vision の最も基礎的なパイプラインの一つで、ロボティクス・AR・写真測量・文化財デジタル化などで広く使われる。本 wiki の [[image-matching]]（front-end・matcher）が最終的に対応点を供給する**出口**であり、復元結果は [[multi-view-stereo]] による密化や、放射輝度場（NeRF / 3D Gaussian Splatting）の初期化にも使われる。

## なぜ難しいか

3D 世界を撮影して 2D 画像にする過程は**情報を落とす不可逆な変換**である（奥行きが失われる）。だから 1 枚の写真から元の 3D は一意に決まらない。SfM の核心は「**複数視点の対応点を手がかりに、失われた奥行きとカメラ姿勢を逆算する**」こと。同じ 3D 点を 2 視点以上で観測し、その像の対応が取れれば、視線の交点として 3D 位置を復元できる（三角測量）。ただし各カメラの**較正と位置＝射影行列（projection matrix, 3D 点を 2D 画像座標へ写す 3×4 行列）**が必要で、SfM はこれと 3D 点を**対応点だけから同時に解く**。なお射影行列の内部成分（焦点距離・主点などの intrinsics）は、古典的には事前の [[camera-calibration]]（カメラ校正）で与えるのが前提で、そこで推定する外部パラメータ＝姿勢は [[pose-estimation]] と同じ量である。

## 標準パイプライン

1. **特徴抽出（feature extraction）**: 各画像でコーナーや SIFT 点などのキーポイントを検出。→ [[image-matching]] の検出段（現代は学習 front-end [[methods/superpoint]] / [[methods/aliked]]）。
2. **特徴マッチング（feature matching）**: 各キーポイントを別視点の同じ点に対応づける。→ [[image-matching]] のマッチング段（古典は最近傍＋RANSAC、現代は [[methods/superglue]] / [[methods/lightglue]]、検出器フリーの [[methods/loftr]]）。
3. **3D 復元（reconstruction）**: 2 視点の対応点から**エピポーラ幾何（epipolar geometry）**を計算。これを代数的に表す**基礎行列（fundamental matrix）**を分解すると 2 台のカメラの相対姿勢が得られ、**三角測量（triangulation）**で 3D 点を求める。3 枚目以降は逐次的に姿勢を推定して点群を増やす（incremental SfM）。
4. **バンドル調整（bundle adjustment, BA）**: 全カメラ姿勢と全 3D 点を**一括で精緻化**する反復非線形最適化。**再投影誤差（reprojection error, 推定 3D 点を画像へ投影し直した位置と観測点とのズレ）の二乗和**を最小化し、最尤推定を得る。外れ点の除去にも使う。SfM 精度の要。
5. **メッシュ化・テクスチャリング（任意）**: 疎点群からメッシュを生成しテクスチャを貼る。密な形状は [[multi-view-stereo]] が担う。

<figure>

![](../../raw/assets/2023-understanding-sfm/fig4.png)

<figcaption>図（[[sources/2023-understanding-sfm]] 図4 より）: エピポーラ幾何。3D 点 P、2 つのカメラ中心、各画像平面の対応点 x₁/x₂、エピポール e₁/e₂、ベースライン。この関係が基礎行列に符号化され、相対姿勢の復元に使われる。</figcaption>
</figure>

## [[image-matching]] との関係

SfM の最初の 2 段（特徴抽出＋マッチング）は**まさに [[image-matching]] そのもの**。本 wiki で扱ってきた手法群は、すべてこの SfM の入力（信頼できる対応点）を作るために存在する。

- **front-end（検出＋記述）**: [[methods/superpoint]]・[[methods/aliked]]（R2D2・DISK 等も）
- **matcher（対応づけ）**: [[methods/superglue]]・[[methods/lightglue]]（疎）、[[methods/loftr]]（検出器フリー・準密）

対応点の質が SfM 全体の精度を左右する。低テクスチャ・大視点変化に強いマッチングほど、頑健な SfM 復元につながる。

## 代表ツールと関連

- **COLMAP**（[[methods/colmap]]、未作成）: 事実上の標準 SfM／[[multi-view-stereo]] パイプライン。本 wiki の [[datasets/megadepth]] の正解姿勢・深度も COLMAP の SfM＋MVS で生成されている。OpenSfM も公開実装。
- **SLAM との違い**: [[simultaneous-localization-and-mapping]]（SLAM）は SfM と同じく姿勢と地図を推定するが、**逐次・リアルタイム**でロボット/カメラの自己位置追跡に重点。SfM は順不同の画像集合をまとめて**オフラインで高精度**に解くことが多い。SLAM は「SfM の長期追跡特化版」と整理され（[[methods/droid-slam]] の定義）、共通核は [[bundle-adjustment]]。
- **下流**: 疎な SfM 点群＋姿勢 →[[multi-view-stereo]] で密な形状、または NeRF / 3D Gaussian Splatting の初期カメラ姿勢として利用。
- **深層 SfM / feed-forward 3D 復元**: 近年はマッチングだけでなく SfM 全体を学習する流れ。微分可能 BA で end-to-end 化する VGGSfM を経て、**反復最適化をほぼ捨ててニューラルネット 1 発で全 3D 属性を出す**方向へ——DUSt3R（[[methods/dust3r]]、未作成）が 2 枚直接復元を開き、**[[methods/vggt]]（2025）** が多視点・多タスクの feed-forward Transformer で COLMAP・DUSt3R・VGGSfM を上回った。古典幾何（[[bundle-adjustment]]）と深層学習の主役交代が進む。

## サブ概念（今後ページ化しうる）

エピポーラ幾何（epipolar geometry）／基礎行列（fundamental matrix）／三角測量（triangulation）／[[bundle-adjustment]]／[[multi-view-stereo]]。本ページでは概説に留め、必要に応じて個別ページ化する。

## 関連ページ

- 入口: [[image-matching]]（[[methods/superpoint]] / [[methods/aliked]] / [[methods/superglue]] / [[methods/lightglue]] / [[methods/loftr]]）
- 逐次・リアルタイム版: [[simultaneous-localization-and-mapping]]（SLAM, [[methods/droid-slam]]）
- 密化: [[multi-view-stereo]]
- 代表ツール／手法: [[methods/colmap]]（古典, 未作成）・[[methods/vggt]]（feed-forward 深層）
- 関連データ: [[datasets/megadepth]]（COLMAP SfM で構築）
- 原典: [[sources/2023-understanding-sfm]]
- 全体像: [[overview]]
