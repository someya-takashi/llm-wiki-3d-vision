---
type: concept
aliases: [pose estimation, 姿勢推定, camera pose, extrinsics, PnP]
tags: [pose-estimation, camera-pose, fiducial-markers, multi-view-geometry, robotics]
related:
  - "[[camera-calibration]]"
  - "[[structure-from-motion]]"
  - "[[simultaneous-localization-and-mapping]]"
  - "[[image-matching]]"
  - "[[human-pose-estimation]]"
sources:
  - "[[sources/2023-charuco-boards-opencv]]"
  - "[[sources/2020-aruco-camera-pose]]"
updated: 2026-06-17
---

# Pose Estimation（姿勢推定）

**Pose estimation（姿勢推定）** は、カメラ（または物体）が世界に対して**どこに・どの向きで**あるかを推定する技術。「姿勢（pose）」は **回転 $R$（向き）＋並進 $t$（位置）** の 6 自由度で表され、これはカメラの**外部パラメータ（extrinsics）**にあたる。

> **混同注意**: ここでいう「姿勢」は**カメラ/剛体物体の 6-DOF 位置・向き**である。**人体の関節配置**を推定する [[human-pose-estimation]]（human pose estimation）は、英語で同じ "pose" を使うが**別タスク・別概念**。本ページは前者（カメラ姿勢）を扱う。3D Vision の幾何処理（[[structure-from-motion]]・[[simultaneous-localization-and-mapping]]）の中心的な出力であり、ロボットの自己位置決め・AR のオブジェクト配置・把持（manipulation）など応用が広い。

## 姿勢の表現と前提

- **回転 $R$**: 3×3 回転行列、または等価な**回転ベクトル（rotation vector, `rvec`）**（Rodrigues 表現。軸×角度を 1 本のベクトルに圧縮）。
- **並進 $t$**: カメラ中心の位置を表す**並進ベクトル（translation vector, `tvec`）**。
- **前提**: 多くの姿勢推定は、カメラの**内部パラメータ（intrinsics）が校正済み**であることを必要とする（→ [[camera-calibration]]）。内部行列 $K$ と歪み係数で画像を正規化してから、外部パラメータ $R, t$ を解く。
- **回転表現の相互変換**: 回転は等価な複数の表現を持つ——回転行列 $R$（3×3）、回転ベクトル `rvec`（Rodrigues 表現、`cv2.Rodrigues` で $R$ と相互変換）、**オイラー角（roll/pitch/yaw, RPY）**（各軸回転 $R_x, R_y, R_z$ の積で $R$ を構成）、四元数（quaternion）など。RPY は `cv2.RQDecomp3x3`（RQ 分解）等で $R$ から取り出せる。用途に応じて使い分ける（[[sources/2020-aruco-camera-pose]] が ArUco の `rvec` を題材に各変換を実演）。

## 外部パラメータと世界座標でのカメラ位置

姿勢推定が出す $R, t$ は、世界座標系の点 $X_w$ をカメラ座標系の点 $X_c$ へ写す**外部パラメータ（extrinsics）**で、$X_c = R\,X_w + t$ を満たす。ところが応用では「では**カメラ自身は世界のどこにいるのか**」を知りたいことが多い。$R$ は回転行列で $R^{-1} = R^{\top}$ なので逆に解くと $X_w = R^{\top}(X_c - t)$ となり、カメラ中心はカメラ座標系で原点 $X_c = 0$ だから

$$O_w = R^{\top}(-t)$$

が**世界座標系でのカメラ位置**になる。カメラの向きベクトルも $R^{\top}$ を各軸単位ベクトルに掛けて得られる（正面 $= R^{\top}[0,0,1]^\top$）。「マーカー/シーンに対するカメラ姿勢」から「世界の中でのカメラ位置・向き」へ読み替えるこの**転置 $R$ による座標変換**が、自己位置推定（self-localization）の実務的な肝である（具体例: [[sources/2020-aruco-camera-pose]] が単一 ArUco マーカーで軌跡を復元）。なお世界座標系（マーカー系: 上が y 正）と OpenCV カメラ座標系（画像下が y 正）は y 軸の向きが逆など**座標系規約の取り違え**が頻出のつまずき所。

## 解き方の二系統

姿勢推定は「どの 3D-2D 対応を手がかりにするか」で大別できる。

1. **既知 3D 構造からの姿勢（PnP / fiducial marker）**: シーン中に**形状が既知の対象**があれば、その 3D 点と画像上の 2D 投影の対応から直接姿勢を解ける。これが **PnP（Perspective-n-Point, n 個の 3D-2D 対応からカメラ姿勢を解く問題）**。代表が **fiducial marker（基準マーカー, 既知形状の人工目印）** ——ArUco / ChArUco ボードは一意 ID とコーナーの 3D 配置が既知なので、1 枚の画像から `estimatePoseCharucoBoard` で `rvec`/`tvec` が求まる（→ [[sources/2023-charuco-boards-opencv]]）。粒度は用途次第で、**単一マーカー**（`estimatePoseSingleMarkers`、手軽だが部分遮蔽・斜め視に弱い。→ [[sources/2020-aruco-camera-pose]]）から、**複数マーカー＋チェスボードを融合した ChArUco ボード**（遮蔽に強く高精度）まで選べる。

<figure>

![](../../raw/assets/2023-charuco-boards-opencv/fig3.png)

<figcaption>図（[[sources/2023-charuco-boards-opencv]] より）: ChArUco ボードの推定姿勢から描いた 3 軸（R=x, G=y, B=z）。既知の board 3D 構造と検出コーナーの対応から rvec・tvec を解いている。</figcaption>
</figure>

2. **未知シーンでの相対姿勢（SfM / SLAM）**: 既知マーカーがない一般のシーンでは、複数画像の**対応点**（→ [[image-matching]]）からエピポーラ幾何・基礎行列を解いて 2 視点間の**相対姿勢**を復元する。これを積み上げて全カメラ姿勢を求めるのが [[structure-from-motion]]、逐次・リアルタイムに行うのが [[simultaneous-localization-and-mapping]]（SLAM）。これらは最終的に [[bundle-adjustment]] で姿勢を精緻化する。

## 既存 wiki との関係

- **[[camera-calibration]] と一対**: 校正が内部パラメータ（intrinsics）を固定し、姿勢推定が外部パラメータ（extrinsics）を求める。ChArUco ボードは両者を 1 枚の板で扱える点が便利（[[sources/2023-charuco-boards-opencv]]）。
- **[[structure-from-motion]] の本質**: SfM の出力そのものが各画像のカメラ姿勢（＋疎な 3D 点）であり、姿勢推定の多視点・大規模版といえる。
- **[[simultaneous-localization-and-mapping]] は連続姿勢推定**: SLAM はカメラ/ロボットの姿勢を時系列で逐次推定し続ける処理であり、フレームごとの姿勢推定の連鎖に地図構築を結合したものと整理できる。
- **[[image-matching]] が入力**: マーカーのない一般シーンでの相対姿勢は、信頼できる対応点（[[methods/superpoint]] / [[methods/superglue]] / [[methods/loftr]] など）に支えられる。

## サブ概念（今後ページ化しうる）

PnP（P3P・EPnP 等の解法）／RANSAC によるロバスト姿勢推定／相対姿勢（基礎行列・本質行列分解）／物体 6DoF 姿勢推定／**回転表現（rotation representation: 回転行列・回転ベクトル(Rodrigues)・オイラー角(RPY)・四元数）**／座標系規約（世界系 vs カメラ系の軸の取り方）。言及が増えれば個別ページ化する。

## 関連ページ

- 一対の概念: [[camera-calibration]]（内部パラメータの推定）
- 多視点・大規模版: [[structure-from-motion]]・[[simultaneous-localization-and-mapping]]
- 対応点の供給: [[image-matching]]
- 精緻化: [[bundle-adjustment]]
- 原典: [[sources/2023-charuco-boards-opencv]]（ChArUco ボードによる姿勢推定）・[[sources/2020-aruco-camera-pose]]（単一 ArUco マーカーで世界座標カメラ位置を逆算）
- 全体像: [[overview]]
