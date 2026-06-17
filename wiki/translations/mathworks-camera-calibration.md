---
type: translation
source_path: raw/articles/What Is Camera Calibration_ - MATLAB & Simulink.md
source_page: "[[sources/mathworks-camera-calibration]]"
original_language: en
translated_to: ja
translated_at: 2026-06-17
---

# カメラ校正とは何か？（MATLAB & Simulink）

> 原題: What Is Camera Calibration? - MATLAB & Simulink
> 出典: MathWorks ドキュメント（Computer Vision Toolbox） https://www.mathworks.com/help/vision/ug/camera-calibration.html

## カメラ校正とは何か？

**幾何カメラ校正（geometric camera calibration）**は、**カメラ・リセクショニング（camera resectioning）**とも呼ばれ、画像カメラまたはビデオカメラのレンズと画像センサのパラメータを推定する。これらのパラメータは、レンズ歪みを補正したり、物体の大きさを世界単位（world units）で測定したり、シーン内でのカメラの位置を決定したりするために使える。これらのタスクは、物体を検出・測定するマシンビジョン（machine vision）のような応用で使われる。ロボティクス、ナビゲーションシステム、3 次元シーン復元（3-D scene reconstruction）でも使われる。

カメラを校正した後にできることの例:

<figure>

![](../../raw/assets/mathworks-camera-calibration/fig1.jpg)

<figcaption>例: 校正後にできること</figcaption>
</figure>

カメラパラメータには、内部パラメータ（intrinsics）、外部パラメータ（extrinsics）、歪み係数（distortion coefficients）が含まれる。カメラパラメータを推定するには、3 次元の世界点（3-D world points）と、それに対応する 2 次元の画像点（2-D image points）が必要である。これらの対応は、チェッカーボード（checkerboard）のような校正パターンを複数枚撮影することで得られる。この対応を使って、カメラパラメータを解くことができる。カメラを校正した後、推定したパラメータの精度を評価するには、次のことができる:

- カメラと校正パターンの相対位置をプロットする
- 再投影誤差（reprojection errors）を計算する
- パラメータ推定誤差（parameter estimation errors）を計算する

[Camera Calibrator](https://www.mathworks.com/help/vision/ref/cameracalibrator-app.html) を使って、カメラ校正を実行し、推定したパラメータの精度を評価する。

### カメラモデル

Computer Vision Toolbox™ には、ピンホールカメラモデル（pinhole camera model）と魚眼カメラモデル（fisheye camera model）の校正アルゴリズムが含まれている。魚眼モデルは、視野（field of view, FOV）が 195 度までのカメラで使用できる。

ピンホール校正アルゴリズムは、Jean-Yves Bouguet が提案したモデル[3] に基づく。このモデルには、ピンホールカメラモデル[1] とレンズ歪み[2] が含まれる。ピンホールカメラモデルはレンズ歪みを考慮しない。理想的なピンホールカメラはレンズを持たないからである。実際のカメラを正確に表現するため、アルゴリズムが用いるフルカメラモデルには放射方向（radial）と接線方向（tangential）のレンズ歪みが含まれる。

魚眼レンズが生み出す極端な歪みのため、ピンホールモデルでは魚眼カメラをモデル化できない。魚眼モデルを使ったカメラ校正の詳細については、[Fisheye Calibration Basics](https://www.mathworks.com/help/vision/ug/fisheye-calibration-basics.html) を参照のこと。

### ピンホールカメラモデル

ピンホールカメラ（pinhole camera）は、レンズを持たず、1 つの小さな開口（aperture）を持つ単純なカメラである。光線が開口を通り、カメラの反対側に反転した像を投影する。仮想画像平面（virtual image plane）が、カメラの前方にあってシーンの正立像を含むものと考えてほしい。

<figure>

![](../../raw/assets/mathworks-camera-calibration/fig2.png)

<figcaption>ラベル付きのピンホールカメラ。木の像を 2D 画像、画像平面、焦点（ピンホール）、カメラ前方の仮想平面、そしてその先の 3D 物体として示す。また、焦点距離がカメラ内の 2D 画像からピンホールまでとしてラベル付けされ、その同じ距離が画像平面まで示されている。</figcaption>
</figure>

ピンホールカメラのパラメータは、**カメラ行列（camera matrix）**と呼ばれる 3×4 の行列で表される。この行列は 3D の世界シーンを画像平面へ写す。校正アルゴリズムは、外部パラメータと内部パラメータを使ってカメラ行列を計算する。外部パラメータは 3D シーン内でのカメラの位置を表す。内部パラメータはカメラの光学中心（optical center）と焦点距離（focal length）を表す。

<figure>

![](../../raw/assets/mathworks-camera-calibration/fig3.png)

<figcaption>行列演算。w（スケール係数）×列ベクトル [x, y, 1]（画像点）＝ P ×列ベクトル [x, y, z, 1]（世界点）。また、P（カメラ行列）＝ K（内部パラメータ行列）×行ベクトル [R, t]（外部パラメータ、回転と並進）。</figcaption>
</figure>

世界点は外部パラメータを使ってカメラ座標へ変換される。カメラ座標は内部パラメータを使って画像平面へ写される。

<figure>

![](../../raw/assets/mathworks-camera-calibration/fig4.png)

<figcaption>世界からカメラ、画像へ。視線が、世界からカメラへの変換に外部ベクトル [R t] が使われ、カメラから画像への変換に内部パラメータ K が使われることを示す。</figcaption>
</figure>

### カメラ校正パラメータ

校正アルゴリズムは、外部パラメータと内部パラメータを使ってカメラ行列を計算する。外部パラメータは、3D 世界座標系から 3D カメラ座標系への剛体変換（rigid transformation）を表す。内部パラメータは、3D のカメラ座標から 2D の画像座標への射影変換（projective transformation）を表す。

#### 外部パラメータ

外部パラメータは、回転 *R* と並進 *t* からなる。カメラ座標系の原点はその光学中心にあり、その *x* 軸と *y* 軸が画像平面を定義する。

#### 内部パラメータ

内部パラメータには、焦点距離、**主点（principal point）**としても知られる光学中心、そしてスキュー係数（skew coefficient）が含まれる。カメラ内部行列 *K* は次のように定義される:

$$K = \begin{bmatrix} f_x & 0 & 0 \\ s & f_y & 0 \\ c_x & c_y & 1 \end{bmatrix}$$

画素スキュー（pixel skew）は次のように定義される:

<figure>

![](../../raw/assets/mathworks-camera-calibration/fig5.png)

<figcaption>画素スキューの図。</figcaption>
</figure>

- $[c_x \quad c_y]$ — 光学中心（主点）、画素単位。
- $(f_x, f_y)$ — 画素単位の焦点距離。$f_x = F/p_x$、$f_y = F/p_y$。
- $F$ — 世界単位での焦点距離。通常はミリメートルで表される。
- $(p_x, p_y)$ — 世界単位での画素のサイズ。
- $s$ — スキュー係数。画像軸が直交していない場合に非ゼロになる。$s = f_x \tan\alpha$。

### カメラ校正における歪み

カメラ行列はレンズ歪みを考慮しない。理想的なピンホールカメラはレンズを持たないからである。実際のカメラを正確に表現するため、カメラモデルには放射方向と接線方向のレンズ歪みが含まれる。

一部のカメラ校正モデルは、より複雑なレンズ歪みをモデル化するために最大 15 個の歪み係数を使う。このページで説明するカメラモデルは 5 個の歪み係数を使う。ほとんどのカメラレンズは 5 個の歪み係数でモデル化できる。魚眼レンズには、Scaramuzza モデル（[Intrinsic Parameters](https://www.mathworks.com/help/vision/ug/fisheye-calibration-basics.html#mw_56c36d8b-0c51-4aaa-a733-a29847445f9d)）を使う。

#### 放射方向歪み

放射方向歪み（radial distortion）は、光線がレンズの光学中心よりも端の近くでより大きく曲がるときに生じる。レンズが小さいほど歪みは大きくなる。

<figure>

![](../../raw/assets/mathworks-camera-calibration/fig6.png)

<figcaption>3 つの格子がそれぞれ歪みの種類を表す。糸巻き型歪み（pincushion distortion, 正の放射方向変位）、歪みなし、樽型歪み（barrel distortion, 負の放射方向変位）。</figcaption>
</figure>

放射方向歪み係数がこの種類の歪みをモデル化する。歪んだ点を $(x_{distorted}, y_{distorted})$ と表す:

$$x_{distorted} = x(1 + k_1 r^2 + k_2 r^4 + k_3 r^6)$$

$$y_{distorted} = y(1 + k_1 r^2 + k_2 r^4 + k_3 r^6)$$

- $x, y$ — 歪んでいない画素位置。$x$ と $y$ は正規化画像座標（normalized image coordinates）にある。正規化画像座標は、画素座標を光学中心へ平行移動し、画素単位の焦点距離で割ることで計算される。したがって $x$ と $y$ は無次元である。
- $k_1, k_2, k_3$ — レンズの放射方向歪み係数。
- $r^2 = x^2 + y^2$

通常、校正には 2 つの係数で十分である。広角レンズのような激しい歪みには、$k_3$ を含めて 3 つの係数を選べる。

#### 接線方向歪み

接線方向歪み（tangential distortion）は、レンズと画像平面が平行でないときに生じる。接線方向歪み係数がこの種類の歪みをモデル化する。

<figure>

![](../../raw/assets/mathworks-camera-calibration/fig7.png)

<figcaption>接線方向歪みがゼロの場合と、接線方向歪みがある場合の比較。</figcaption>
</figure>

歪んだ点を $(x_{distorted}, y_{distorted})$ と表す:

$$x_{distorted} = x + [2 p_1 x y + p_2 (r^2 + 2x^2)]$$

$$y_{distorted} = y + [p_1 (r^2 + 2y^2) + 2 p_2 x y]$$

- $x, y$ — 歪んでいない画素位置。$x$ と $y$ は正規化画像座標にある。正規化画像座標は、画素座標を光学中心へ平行移動し、画素単位の焦点距離で割ることで計算される。したがって $x$ と $y$ は無次元である。
- $p_1, p_2$ — レンズの接線方向歪み係数。
- $r^2 = x^2 + y^2$
