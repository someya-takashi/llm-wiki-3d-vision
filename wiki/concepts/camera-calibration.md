---
type: concept
aliases: [camera calibration, カメラ校正, カメラキャリブレーション, intrinsics, camera intrinsics, camera resectioning]
tags: [camera-calibration, pinhole-camera, lens-distortion, fisheye, multi-view-geometry, opencv]
related:
  - "[[pose-estimation]]"
  - "[[structure-from-motion]]"
  - "[[multi-view-stereo]]"
  - "[[simultaneous-localization-and-mapping]]"
  - "[[bundle-adjustment]]"
sources:
  - "[[sources/2023-charuco-boards-opencv]]"
  - "[[sources/2020-aruco-camera-pose]]"
  - "[[sources/2024-camera-calibration-explained]]"
  - "[[sources/mathworks-camera-calibration]]"
updated: 2026-06-17
---

# Camera Calibration（カメラ校正）

**Camera calibration（カメラ校正、別名 camera resectioning＝カメラ・リセクショニング）** は、カメラがどのように 3D 世界を 2D 画像へ写すかを表す**内部パラメータ（intrinsics）**と、**レンズ歪み（lens distortion）**を実測から推定する作業。3D Vision の幾何パイプライン（[[structure-from-motion]]・[[multi-view-stereo]]・[[simultaneous-localization-and-mapping]]）は、ほぼ例外なく「カメラが校正済み（内部パラメータ既知・歪み補正済み）」を前提に組まれており、校正はそれらの**最上流にある前提づくり**にあたる。

## なぜ必要か — ピンホールモデルと現実のレンズ

理想的なカメラは **ピンホールカメラモデル（pinhole camera model, 1 点を通る理想投影）** で記述できる。3D 点 $X$ を画像点 $x$ へ写す関係は、内部パラメータ行列 $K$ と外部パラメータ（回転 $R$・並進 $t$）で

$$x \sim K [R \mid t] X$$

と書ける。$K$（**カメラ行列 camera_matrix**、3×3）は焦点距離 $f_x, f_y$ と主点 $c_x, c_y$ を並べた、**カメラ固有でシーンに依存しない量**である。内部パラメータには厳密にはスキュー（skew, 画素軸の傾き）やアスペクト比（aspect ratio, 画素の幅高さ比）も含まれる。なお内部 $K$ と外部 $[R\mid t]$ をまとめた 3×4 の射影行列を $P = K[R\mid t]$ と書き、同次座標で **$x = PX$**（3D 同次点 $X$ を画像同次点 $x$ へ写す）と表すことも多い（→ [[sources/2024-camera-calibration-explained]]）。$P$ は内部・外部の両方を含む点で、内部単体の $K$ と混同しないよう注意。

現実のレンズはこの理想からズレる。光線が中心から離れるほど曲がる**放射方向歪み（radial distortion, 樽型・糸巻き型）**や、レンズと撮像面の非平行による**接線方向歪み（tangential distortion）**が生じ、直線が画像上で曲がって写る。これらは**歪み係数（distortion coefficients, `dist_coeffs`）**で表す。校正の目的は $K$ と歪み係数を求め、画像を「理想ピンホール」へ補正できるようにすることである。

<figure>

![](../../raw/assets/2024-camera-calibration-explained/fig2.jpeg)

<figcaption>図（[[sources/2024-camera-calibration-explained]] より）: 代表的なレンズ歪み。樽型歪み（barrel, 中心が膨らむ）と糸巻き型歪み（pincushion, 中心がへこむ）。本来まっすぐな格子が曲がって写るのを校正で補正する。</figcaption>
</figure>

## パラメータの数式 — 内部行列 K と歪み係数

具体的なパラメータの形を [[sources/mathworks-camera-calibration]]（MATLAB ドキュメント）に沿って示す。内部行列 $K$ は焦点距離 $f_x, f_y$、主点 $c_x, c_y$、スキュー $s$ からなる（MATLAB は行ベクトル規約のため下式のように転置形で書く。OpenCV／本 wiki 標準の列ベクトル規約ではこの転置をとる点に注意）。

$$K = \begin{bmatrix} f_x & 0 & 0 \\ s & f_y & 0 \\ c_x & c_y & 1 \end{bmatrix}, \qquad f_x = F/p_x,\ f_y = F/p_y,\ s = f_x\tan\alpha$$

ここで $F$ は世界単位（mm 等）の焦点距離、$(p_x, p_y)$ は画素サイズ、$s$（スキュー）は画像軸が直交しないとき非ゼロ。

歪みは**正規化画像座標**（画素座標を主点へ移し焦点距離で割った無次元の $x, y$。$r^2 = x^2 + y^2$）の上で、放射方向（係数 $k_1, k_2, k_3$）と接線方向（係数 $p_1, p_2$）に分けてモデル化する（標準は計 5 係数、複雑なレンズで最大 15）。

$$x_{dist} = x(1 + k_1 r^2 + k_2 r^4 + k_3 r^6), \quad y_{dist} = y(1 + k_1 r^2 + k_2 r^4 + k_3 r^6) \quad \text{(放射方向)}$$

$$x_{dist} = x + [2 p_1 x y + p_2(r^2 + 2x^2)], \quad y_{dist} = y + [p_1(r^2 + 2y^2) + 2 p_2 x y] \quad \text{(接線方向)}$$

通常 $k_1, k_2$ の 2 係数で足り、広角の激しい歪みで $k_3$ を加える。**魚眼レンズ（fisheye, FOV 195 度級）はこのピンホール歪みモデルでは表せず**、Scaramuzza モデルなど専用の魚眼校正を使う。これら歪み係数が、OpenCV/ChArUco・ArUco 記事で `dist`／`dist_coeffs` と呼ばれていた量の中身である（→ [[sources/2023-charuco-boards-opencv]]・[[sources/2020-aruco-camera-pose]]）。

校正の古典的系譜としては、平面ターゲットからの **Zhang の手法（2000）**、Heikkilä-Silvén の 4 ステップ手順、それらを統合した Bouguet の Camera Calibration Toolbox があり、OpenCV/MATLAB の実装はこれらに基づく。

## 校正の原理 — 再投影誤差の最小化

校正は、形状が既知の校正ターゲット（後述）を様々な角度から撮った複数画像を使い、**再投影誤差（reprojection error, 推定パラメータで 3D 点を画像へ投影し直した位置と実観測点とのズレ）の二乗和を最小化**する非線形最適化問題を解く。ターゲット上の点の 3D 配置は既知なので、その投影が観測コーナーに最もよく合うように $K$・歪み係数・各画像の姿勢を同時に推定する。画像枚数が多いほど最適化のデータ点が増え、推定が安定する（実用上は最低 10〜15 枚程度を多角度から）。定番アルゴリズムが **Zhang の手法（Zhang's method）**——平面チェスボードを複数姿勢で撮り、各画像の平面ホモグラフィから内部パラメータを閉形式で初期化し、非線形最適化で精緻化する。OpenCV の `calibrateCamera`（`findChessboardCorners` → `cornerSubPix` → `calibrateCamera` の流れ）はこの方法に基づく（→ [[sources/2024-camera-calibration-explained]]）。

> この「再投影誤差の二乗和最小化」という枠組みは [[bundle-adjustment]]（BA, 全カメラ姿勢と全 3D 点を一括最適化）と**同じ原理**である。校正は対象が「数枚の平面ターゲット」に限定された小規模版、BA は「シーン全体の姿勢・点群」を解く大規模版、と整理できる。

校正で得た $K$・`dist_coeffs` を使うと、`undistort`（歪み補正）／rectification（整流）で、直線が直線に写る歪みのない画像へ変換できる。

## 校正ターゲットの系譜（chessboard → ArUco → ChArUco）

校正には形状既知の**校正ターゲット**を使う。代表的な板には系譜がある（→ [[sources/2023-charuco-boards-opencv]]）。

- **チェスボード（chessboard）**: 古典的ターゲット。白黒格子のコーナーをサブピクセル精度で検出する。難点は、**一部でも遮蔽されると検出に失敗**し、対称な格子なので「どのコーナーがどれか」の同定が一意でないこと。
- **ArUco マーカー（fiducial marker, 既知形状の人工目印）**: 白黒正方形に**一意 ID** を符号化したマーカー。ID から座標系を確定でき、姿勢推定（[[pose-estimation]]）に強い。
- **ChArUco ボード**: チェスボードの白マスに ArUco マーカーを埋め込み、両者を融合。**チェスボードの精密コーナー**と**ArUco の一意 ID・部分遮蔽耐性**を両取りでき、校正にも姿勢推定にも使える。OpenCV（`cv2.aruco`）の `interpolateCornersCharuco` / `calibrateCameraCharuco` / `estimatePoseCharucoBoard` で扱う。実装の具体は [[sources/2023-charuco-boards-opencv]] を参照。

<figure>

![](../../raw/assets/2023-charuco-boards-opencv/fig1.png)

<figcaption>図（[[sources/2023-charuco-boards-opencv]] より）: ChArUco ボード。チェスボードの白マスに一意 ID を持つ ArUco マーカーを埋め込み、精密コーナーと一意同定・遮蔽耐性を両立する。</figcaption>
</figure>

## 既存 wiki との関係

- **[[structure-from-motion]] / [[multi-view-stereo]] / [[simultaneous-localization-and-mapping]] の前提**: これらが推定・利用するカメラの**内部パラメータ**を与えるのが校正。SfM は「射影行列が必要」と述べるが、その射影行列の内部成分（$K$）は校正の産物。MVS の「既知カメラ」も校正＋[[pose-estimation]]で満たされる。古典パイプラインでは校正を**事前**に済ませる（uncalibrated SfM では焦点距離を復元から自己推定する場合もある）。
- **[[bundle-adjustment]] と同根**: 上述のとおり、校正の最小二乗再投影誤差最小化は BA と同じ最適化原理。
- **[[pose-estimation]] と一対**: 校正で内部パラメータ（intrinsics）を固定したうえで、外部パラメータ（extrinsics, 姿勢 $R, t$）を求めるのが姿勢推定。ChArUco ボードは「校正」と「姿勢推定」を 1 枚の板で両立させる。単一 ArUco マーカーでの姿勢推定も、校正済みの `mtx`（カメラ行列）／`dist`（歪み係数）を入力前提とする（→ [[sources/2020-aruco-camera-pose]]）。

## サブ概念（今後ページ化しうる）

ピンホールカメラモデル／放射・接線歪み（lens distortion）／rectification（整流）／**fisheye 校正（Scaramuzza モデル）**／ステレオ校正（stereo calibration）／手持ち自己校正（self-calibration）。本ページでは概説に留め、言及が増えれば個別ページ化する。

## 関連ページ

- 一対の概念: [[pose-estimation]]（外部パラメータ＝姿勢の推定）
- 下流の前提: [[structure-from-motion]]・[[multi-view-stereo]]・[[simultaneous-localization-and-mapping]]
- 同根の最適化: [[bundle-adjustment]]
- 原典: [[sources/mathworks-camera-calibration]]（K・歪み式 k₁k₂k₃/p₁p₂・ピンホール/魚眼の厳密な定義）・[[sources/2024-camera-calibration-explained]]（x = PX・Zhang の手法・応用の俯瞰）・[[sources/2023-charuco-boards-opencv]]（ChArUco による校正・姿勢推定の実装）・[[sources/2020-aruco-camera-pose]]（単一 ArUco 姿勢、校正済み mtx/dist 前提）
- 全体像: [[overview]]
