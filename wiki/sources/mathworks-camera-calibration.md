---
type: source
source_path: raw/articles/What Is Camera Calibration_ - MATLAB & Simulink.md
source_kind: article
title: "What Is Camera Calibration? - MATLAB & Simulink"
authors: [MathWorks]
year: 2024
venue: MathWorks Documentation (Computer Vision Toolbox)
ingested: 2026-06-17
tags: [camera-calibration, pinhole-camera, lens-distortion, fisheye, intrinsics, extrinsics]
translation: "[[translations/mathworks-camera-calibration]]"
---

# What Is Camera Calibration?（MATLAB ドキュメント）

> 原典: [[translations/mathworks-camera-calibration]] ・ `raw/articles/What Is Camera Calibration_ - MATLAB & Simulink.md`
> 媒体: MathWorks 公式ドキュメント（Computer Vision Toolbox）。著者は MathWorks（個人著者なし）

## 一言まとめ

MATLAB の Computer Vision Toolbox 公式ドキュメントによるカメラ校正（[[camera-calibration]]）の解説。**ピンホール／魚眼の 2 モデル**、内部・外部パラメータの厳密な定義、そして**放射方向・接線方向の歪みモデルの具体的な数式（k₁,k₂,k₃ / p₁,p₂）**まで踏み込む、三者の中で最も数式的に厳密なリファレンス。

## 背景と問題意識

本 wiki にはすでに [[camera-calibration]] 概念と 2 つの解説ソース（[[sources/2024-camera-calibration-explained]] の x=PX 入門、[[sources/2023-charuco-boards-opencv]]・[[sources/2020-aruco-camera-pose]] の OpenCV 実装）がある。本ドキュメントはそこに**歪みモデルの実体（係数 k₁,k₂,k₃,p₁,p₂ の入った方程式）**と**スキュー係数の定義**、**ピンホール vs 魚眼の使い分け**、そして校正の古典的系譜（Zhang・Heikkilä-Silvén・Bouguet）という、教科書的に正確な土台を与える。冒頭で「幾何カメラ校正＝**camera resectioning（カメラ・リセクショニング）**」という別名も示す。

## 提案手法 / 主張（ドキュメントの骨子）

### カメラモデル — ピンホールと魚眼

校正アルゴリズムはピンホールモデルと魚眼モデルを持つ。ピンホール校正は **Bouguet のモデル**（さらに Zhang のピンホールモデル＋Heikkilä-Silvén のレンズ歪み）に基づく。理想ピンホールはレンズを持たず歪みを生まないため、実カメラ表現には放射・接線歪みを加える。**魚眼（FOV 195 度まで）はピンホールでは表せず、Scaramuzza モデル**を使う。

<figure>

![](../../raw/assets/mathworks-camera-calibration/fig2.png)

<figcaption>図2（[[translations/mathworks-camera-calibration]] より）: ピンホールカメラモデル。開口（焦点＝ピンホール）を光線が通り反転像が画像平面にできる。実装上は正立像を持つ「仮想画像平面」をカメラ前方に置いて考える。焦点距離はピンホール〜像平面の距離。</figcaption>
</figure>

### カメラ行列 P = K[R|t]

ピンホールパラメータは 3×4 の**カメラ行列 P** で表され、3D 世界点を画像平面へ写す。MATLAB は行ベクトル規約で

$$w\,[x\ y\ 1] = [X\ Y\ Z\ 1]\,P, \qquad P = [R;\ t]\,K$$

と書く（$w$ はスケール係数）。本 wiki や OpenCV の列ベクトル規約 $x \sim K[R\mid t]X$ とは**転置の関係**にある点に注意。いずれも「外部パラメータ [R|t] で世界→カメラ座標へ剛体変換し、内部パラメータ K でカメラ座標→画像へ射影変換する」という 2 段構成は同じ。

<figure>

![](../../raw/assets/mathworks-camera-calibration/fig3.png)

<figcaption>図3（[[translations/mathworks-camera-calibration]] より）: w·[x y 1]ᵀ ＝ P·[X Y Z 1]ᵀ、かつ P ＝ K[R t]。スケール係数・画像点・世界点・カメラ行列・内部行列・外部（回転と並進）のラベル付き。</figcaption>
</figure>

<figure>

![](../../raw/assets/mathworks-camera-calibration/fig4.png)

<figcaption>図4（[[translations/mathworks-camera-calibration]] より）: 世界→カメラ→画像の 2 段変換。外部パラメータ [R t] が世界→カメラ、内部パラメータ K がカメラ→画像を担う。各座標系の原点 Oₚ/Oᵢ/O_c/O_w を示す。</figcaption>
</figure>

### 内部パラメータと内部行列 K（スキュー含む）

内部パラメータは焦点距離・主点（principal point, 光学中心）・スキュー係数からなり、内部行列は（MATLAB 規約で）

$$K = \begin{bmatrix} f_x & 0 & 0 \\ s & f_y & 0 \\ c_x & c_y & 1 \end{bmatrix}$$

- $(c_x, c_y)$: 主点（画素単位）。$(f_x, f_y)$: 画素単位の焦点距離で $f_x = F/p_x,\ f_y = F/p_y$（$F$ はミリメートル等の世界単位の焦点距離、$(p_x, p_y)$ は画素サイズ）。
- $s$: **スキュー係数**。画像の軸が直交しないとき非ゼロで、$s = f_x \tan\alpha$。多くのカメラでは 0 に近い。

### 歪みモデル（このページの核心）

カメラ行列は歪みを含まないので、実カメラには 5 係数（最大 15 まで）の歪みモデルを足す。

- **放射方向歪み（radial）**: 光線がレンズ端でより曲がる。係数 $k_1, k_2, k_3$ で

$$x_{distorted} = x(1 + k_1 r^2 + k_2 r^4 + k_3 r^6), \quad y_{distorted} = y(1 + k_1 r^2 + k_2 r^4 + k_3 r^6)$$

ここで $x, y$ は**正規化画像座標**（画素座標を主点へ移し焦点距離で割った無次元量）、$r^2 = x^2 + y^2$。通常 2 係数で十分、広角の激しい歪みは $k_3$ を加える。

<figure>

![](../../raw/assets/mathworks-camera-calibration/fig6.png)

<figcaption>図6（[[translations/mathworks-camera-calibration]] より）: 放射方向歪み。糸巻き型（pincushion, 正の放射変位）／歪みなし／樽型（barrel, 負の放射変位）。</figcaption>
</figure>

- **接線方向歪み（tangential）**: レンズと画像平面が平行でないときに生じる。係数 $p_1, p_2$ で

$$x_{distorted} = x + [2 p_1 x y + p_2(r^2 + 2x^2)], \quad y_{distorted} = y + [p_1(r^2 + 2y^2) + 2 p_2 x y]$$

### 評価

校正後の精度評価として、カメラと校正パターンの相対位置プロット・**再投影誤差**・パラメータ推定誤差を計算する。

## 実験結果と知見

リファレンス文書のため実験はない。価値は、**カメラ校正の数学的実体を正確に固定**した点——P=K[R|t] の 2 段変換、スキュー込みの K の定義、そして放射 $k_1,k_2,k_3$・接線 $p_1,p_2$ の歪み方程式を、正規化画像座標の定義つきで明示する。これにより本 wiki の [[camera-calibration]] は「概念図と直感」から「実装で使う具体式」まで一貫して辿れるようになる。

## 限界・批判的視点

- **MATLAB 規約依存**: カメラ行列を $[X Y Z 1]P$（行ベクトル）で書くため、$K$ も OpenCV／本 wiki の標準 $K$ の**転置**になる。他資料と突き合わせる際は転置の有無に注意が必要。
- **製品ドキュメント**: Computer Vision Toolbox（有償）の App（Camera Calibrator）前提の記述が多く、アルゴリズム内部（Zhang のホモグラフィ初期化や非線形最適化の詳細）は外部参照に委ねる。
- **歪みモデルの限界**: 5 係数モデルは多くのレンズに有効だが、極端な広角・魚眼は別モデル（Scaramuzza）が要る、と自ら断る。
- 校正画像の質（姿勢の多様性・画面カバレッジ・ボード平面度）が精度を左右する実務面は、評価指標の列挙に留まる。

## 既存 wiki との接続

本ドキュメントは [[camera-calibration]] の**最も厳密な裏づけ**で、[[sources/2024-camera-calibration-explained]] が直感的に示した x=PX を、$P=K[R\mid t]$ の 2 段変換と具体的歪み式へと精密化する。スキューや正規化画像座標の定義は、[[sources/2023-charuco-boards-opencv]]・[[sources/2020-aruco-camera-pose]] が前提にしていた `mtx`（K）／`dist`（k,p 係数）の中身そのものである。外部パラメータ R, t は [[pose-estimation]] が求める姿勢に一致し、再投影誤差での評価は [[bundle-adjustment]] と同根。末尾の関連トピックが [[structure-from-motion]]（2 視点・多視点 SfM）や視覚 [[simultaneous-localization-and-mapping]] を挙げるとおり、校正はこれら幾何パイプラインの前提として位置づく。

## 用語と略称

- **camera resectioning（カメラ・リセクショニング）**: 幾何カメラ校正の別名。画像と世界の対応から内部・外部パラメータを解く。
- **camera matrix P（カメラ行列）**: 3×4 の射影行列 $P = K[R\mid t]$。内部 K と外部 [R|t] を含む。
- **intrinsics K（内部行列）**: 焦点距離 $f_x,f_y$・主点 $c_x,c_y$・スキュー $s$ を持つ。$s = f_x\tan\alpha$。
- **extrinsics [R|t]（外部パラメータ）**: 世界→カメラ座標の剛体変換（回転 R・並進 t）。→ [[pose-estimation]]。
- **radial distortion（放射方向歪み）**: 係数 $k_1,k_2,k_3$。樽型/糸巻き型。
- **tangential distortion（接線方向歪み）**: 係数 $p_1,p_2$。レンズと撮像面の非平行で生じる。
- **normalized image coordinates（正規化画像座標）**: 画素座標を主点へ移し焦点距離で割った無次元座標。
- **pinhole / fisheye model**: 標準ピンホール vs 広 FOV 魚眼（Scaramuzza モデル、195 度まで）。
- **Zhang's method / Bouguet model**: チェッカーボード複数姿勢からの定番校正法（OpenCV/MATLAB の基盤）。

## 関連ページ

- [[camera-calibration]] — 本ドキュメントの主題（カメラ校正の概念）
- [[pose-estimation]] — 外部パラメータ R, t を求める一対の概念
- [[bundle-adjustment]] — 再投影誤差最小化の同根の最適化
- [[structure-from-motion]] ・ [[multi-view-stereo]] ・ [[simultaneous-localization-and-mapping]] — 校正を前提とする下流の幾何パイプライン
- [[sources/2024-camera-calibration-explained]] ・ [[sources/2023-charuco-boards-opencv]] ・ [[sources/2020-aruco-camera-pose]] — 校正・姿勢の他ソース
- [[translations/mathworks-camera-calibration]] — 全文訳
- 全体像: [[overview]]
