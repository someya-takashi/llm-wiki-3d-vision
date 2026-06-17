---
type: translation
source_path: raw/articles/Camera Calibration Explained_ Enhancing Accuracy in Computer Vision Applications.md
source_page: "[[sources/2024-camera-calibration-explained]]"
original_language: en
translated_to: ja
translated_at: 2026-06-17
---

# カメラ校正の解説: コンピュータビジョン応用における精度の向上

> 原題: Camera Calibration Explained: Enhancing Accuracy in Computer Vision Applications
> 著者: Md Faruk Alam
> 出典: Medium（Perceptron Perspectives, 2024-12-26） https://medium.com/perceptron-perspectives/camera-calibration-explained-enhancing-accuracy-in-computer-vision-applications-8ad1494cc5f2

まっすぐであるべき線が曲がって見えるなど、写真の一部が歪んで見えるのはなぜか、不思議に思ったことはないだろうか？

あるいは、物体が実際よりも近く、または遠くに見えるのはなぜだろうか？その答えはカメラ校正（camera calibration）にある。これは、カメラが世界をどう見るかと、世界が実際にどうあるかとのギャップを埋めるのに役立つ、魅力的なプロセスである。

## カメラ校正とは何か？

カメラ校正は、眼科で目の検査を受けることのようなものだと考えてほしい。眼科医があなたの目が視覚情報をどう処理するかを測るのとちょうど同じように、カメラ校正は、カメラが 3D の世界を 2D の画像へどう変換するかを理解する助けになる。この理解は、スマートフォンの写真撮影から自動運転車に至るまでの応用にとって極めて重要である。

> その核心において、カメラ校正は驚くほどエレガントな数式に依拠している: x = PX

<figure>

![](../../raw/assets/2024-camera-calibration-explained/fig1.png)

<figcaption>x = PX のベクトル表現</figcaption>
</figure>

- `x` は画像中の 2D 点を表す
- `P` はカメラ行列（camera matrix, すべてのカメラパラメータを含む）である
- `X` は実世界の 3D 点を表す

カメラ行列 `P` を、3D シーンを 2D 画像へ変換するためのカメラ独自の「レシピ」だと考えてほしい。この行列は、2 つの重要な材料のセットを含む。

### 1. 内部パラメータ（カメラの「個性」）

- 焦点距離（Focal Length）: あなたの視界がどれだけ「ズームイン」しているか
- 主点（Principal Point）: 画像の中心が本当はどこにあるか
- 歪み・スキュー（Skew）: 画素がどのような形で、どう整列しているか
- アスペクト比（Aspect Ratio）: 画素の幅と高さの関係

### 2. 外部パラメータ（カメラの「位置」）

- 回転（Rotation）: カメラがどちらを向いているか
- 並進（Translation）: カメラが空間のどこに位置しているか

## なぜカメラ校正が必要なのか？

2 つの建物の間の距離を、写真だけを使って測ろうとすることを想像してほしい。適切な校正がなければ、まったく誤った測定値を得てしまうかもしれない！カメラ校正が重要である理由は次のとおりである。

1. レンズ歪みの補正（Lens Distortion Correction）: 広角の自撮りが顔をわずかに歪んで見せることに気づいたことはないだろうか？それがレンズ歪みの働きである。
2. 正確な測定（Accurate Measurements）: 製造業や建設業のような産業にとって不可欠である。
3. コンピュータビジョンの強化（Enhanced Computer Vision）: AI システムがカメラを通して世界を正確に解釈する助けになる。
4. 拡張現実の改善（Improved Augmented Reality）: 仮想物体を実世界と適切に整合させる。

<figure>

![](../../raw/assets/2024-camera-calibration-explained/fig2.jpeg)

<figcaption>さまざまな種類のレンズ歪みが画像に影響を与える</figcaption>
</figure>

## カメラを校正する方法: ステップ・バイ・ステップガイド

カメラを校正するには、次の手順に従う。

**1. 校正ターゲットを準備する:** 最も一般的に使われるターゲットはチェスボードのパターンである。このパターンを紙に印刷するか、既知の寸法の正方形を持つ物理的なボードを使うことができる。

<figure>

![](../../raw/assets/2024-camera-calibration-explained/fig3.png)

<figcaption>チェスボードのパターン</figcaption>
</figure>

**2. 画像を撮影する:** チェスボードをさまざまな角度と距離から複数枚撮影する。各画像でパターン全体が見えていることを確認する。

<figure>

![](../../raw/assets/2024-camera-calibration-explained/fig4.png)

<figcaption>校正画像</figcaption>
</figure>

**3. コーナーを検出する:** ソフトウェアツールを使って、各画像でチェスボードの正方形のコーナーを検出する。

**4. パラメータを計算する:** 検出したコーナーと正方形の既知の寸法を使い、Zhang の手法（Zhang's method）や OpenCV の関数などのアルゴリズムを用いて、内部パラメータと外部パラメータを計算する。

**5. 校正を評価する:** 再投影誤差（reprojection errors）を計算することで、校正の精度を確認する。

## シンプルな Python による実装

OpenCV を使ってカメラを校正する実践的な例を以下に示す。

```sh
import cv2
import numpy as np
import glob

# Termination criteria for corner sub-pixel accuracy
criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 0.001)

# Prepare object points (3D points in real-world space)
objp = np.zeros((6*7, 3), np.float32)
objp[:, :2] = np.mgrid[0:7, 0:6].T.reshape(-1, 2)

# Arrays to store object points and image points
objpoints = []  # 3D point in real-world space
imgpoints = []  # 2D points in image plane

# Load images
images = glob.glob('path/to/calibration/images/*.jpg')  # Update with your path

for img in images:
    gray = cv2.imread(img)
    gray = cv2.cvtColor(gray, cv2.COLOR_BGR2GRAY)
    
    # Find the chessboard corners
    ret, corners = cv2.findChessboardCorners(gray, (7, 6), None)

    if ret:
        objpoints.append(objp)
        corners2 = cv2.cornerSubPix(gray, corners, (11, 11), (-1, -1), criteria)
        imgpoints.append(corners2)

# Calibrate the camera
ret, mtx, dist, rvecs, tvecs = cv2.calibrateCamera(objpoints, imgpoints, gray.shape[::-1], None, None)

print("Camera matrix:\n", mtx)
print("Distortion coefficients:\n", dist)
```

> **出典:** [OpenCV](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html)

## 自分の画像を準備する

自分の校正画像を準備するには：

1. チェスボードのパターンを印刷するか、デジタルで作成する。
2. 画像を撮影する際は、良好な照明条件を確保する。
3. 正確な結果を得るために、さまざまな角度から少なくとも 10〜15 枚の画像を撮影する。
4. これらの画像を、コーディング中に簡単にアクセスできるよう専用のフォルダに保存する。

## カメラ校正の実用的な応用

カメラ校正は、さまざまな分野にわたって数多くの実用的な応用を持つ。それが重要な役割を果たす主要な領域をいくつか挙げる。

### 1. 3D 復元

仮想現実（VR）や拡張現実（AR）のような応用では、正確な 3D 復元が不可欠である。カメラ校正によって、システムは異なる画像が三次元空間で互いにどう関係するかを理解し、複数の 2D 画像から精密な 3D モデルを作ることができる。これは、現実的な相互作用が要求されるゲームやシミュレーションの環境で特に重要である。

<figure>

![](../../raw/assets/2024-camera-calibration-explained/fig5.png)

<figcaption>3D 復元のための多視点システム</figcaption>
</figure>

### 2. ロボティクス

ロボットは、環境をナビゲートし相互作用するために視覚入力に大きく依存している。カメラ校正によって、ロボットは周囲の物体の距離やサイズを正確に知覚できるようになる。たとえば自動運転車では、校正されたカメラが障害物や他車両の位置を判断する助けとなり、安全なナビゲーションを促進する。

<figure>

![](../../raw/assets/2024-camera-calibration-explained/fig6.png)

<figcaption>ハンド・アイ／ロボット・ワールド校正</figcaption>
</figure>

### 3. 拡張現実

拡張現実の応用では、デジタル情報を実世界に重ね合わせるために、仮想要素と実世界の物体との精密な位置合わせが必要になる。カメラ校正は、仮想コンテンツが物理環境に対して正しく配置・スケーリングされて見えることを保証し、ユーザー体験を高める。

<figure>

![](../../raw/assets/2024-camera-calibration-explained/fig7.png)

<figcaption>視覚・AR・ハプティックビューのためのカメラ校正</figcaption>
</figure>

### 4. 医用画像

内視鏡検査（endoscopy）や放射線医学（radiology）などの医用画像技術では、カメラ校正は正確な診断と治療計画のために極めて重要である。画像が真の解剖学的寸法を反映することを保証し、医療従事者が情報に基づいた判断を下す助けとなる。

<figure>

![](../../raw/assets/2024-camera-calibration-explained/fig8.png)

<figcaption>医療用内視鏡におけるカメラ校正とリアルタイム画像歪み補正</figcaption>
</figure>

### 5. スポーツ分析

カメラ校正は、選手の動きや試合の展開を分析するためにスポーツ技術で用いられる。競技場やアリーナの周囲に配置されたカメラを校正することで、アナリストは選手や用具の精密な動きを捉えることができ、より良いトレーニング方法や戦略につながる。

<figure>

![](../../raw/assets/2024-camera-calibration-explained/fig9.jpeg)

<figcaption>スポーツ分析のための支援付きシーン校正</figcaption>
</figure>

## 結論

カメラ校正は最初は複雑に見えるかもしれないが、カメラから最も正確な情報を引き出す助けとなる基礎的なプロセスである。趣味の写真家であれ、コンピュータビジョンの応用を開発する者であれ、カメラ校正を理解することは精密な結果を得るために極めて重要である。

完璧な校正には練習が必要であることを忘れないでほしい。基礎から始め、提供されたコードで実験し、徐々により複雑な応用へと進んでいってほしい。
