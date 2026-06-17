---
type: translation
source_path: raw/articles/Using ChArUco boards in OpenCV.md
source_page: "[[sources/2023-charuco-boards-opencv]]"
original_language: en
translated_to: ja
translated_at: 2026-06-17
---

# OpenCV で ChArUco ボードを使う

> 原題: Using ChArUco boards in OpenCV
> 著者: Ed Twomey
> 出典: Medium（2023-08-12） https://medium.com/@ed.twomey1/using-charuco-boards-in-opencv-237d8bc9e40d

## カメラ校正と姿勢推定

> 要点（TLDR）: 現時点でオンラインにある ChArUco のサンプルコードの多くは古く、間違った方向に導く。もし ChatGPT や Stack Exchange が `cv2.aruco.CharucoBoard_create(length, width, ...)` を使うよう勧めてきたら、正しい構文は今や `cv2.aruco.CharucoBoard((length, width), ...)` であることが分かるだろう。以下のサンプル関数が役に立つことを願う。

もしあなたが以前 OpenCV を使ったことがあれば、カメラ校正に使う古典的なチェスボード（chessboard）に馴染みがあるだろう。また、ロボティクス応用で姿勢推定（pose estimation）に使われる Aruco マーカーにも馴染みがあるかもしれない。これらのマーカーは一意の識別子（identifier）を持ち、チェスボードと同様に、そのコーナーを使って座標系（coordinate frame）を割り出すことができる。Charuco ボードは、それらを 1 つに組み合わせる便利な方法であり、図に示すとおりである。

これにより、チェスボードのどのコーナーがどれであるかを一意に識別できるようになる。コーナーを一意に識別できることは、2 つの理由で役に立つ。

- チェスボードは一部が隠れていると検出されない。Charuco ボードではそうはならない。
- コーナーを識別できることで、ボードの座標系をより正確に記述できる。

最近のいくつかの OpenCV リリース（執筆時点での最新は 4.8.0）以降、Aruco ライブラリにはかなり大きな変更がいくつか加えられており——現時点でオンラインに出回っているコードの大部分は時代遅れになっている。本ガイドがより最新のウォークスルーを提供し、私が Charuco ボードを画像の整流（image rectification）と姿勢推定（標準のチェッカーボードでは難しいタスク）にどう使っているかも示せればと思う。

最新版の Python を実行していること、そして OpenCV の `contrib` 版を使っていることを確認してほしい。このステップは非常に重要で、正しいライブラリへのアクセスを与えてくれる。

```c
pip install opencv-contrib-python
```

ライブラリにアクセスするには `contrib` 版を使うことが重要だ——そして headless 版（GUI の表示をブロックする）をインストールしないよう注意すること。Aruco や ChAruco のライブラリ関数を実行しようとしてエラーが出る場合、それはおそらくインストールに関するエラーである。

次に、スクリプトを書き始められる。

### Charuco ボードを作成する

まず最初に取りかかるべきは、Charuco ボードを自分で作成することだ。以下のスクリプトは、あなたの要件に応じたボードを作成するのに役立つ。画像は 2 秒間表示されてから、現在のフォルダに保存される。

```c
import os
import numpy as np
import cv2

# ------------------------------
# ENTER YOUR PARAMETERS HERE:
ARUCO_DICT = cv2.aruco.DICT_6X6_250
SQUARES_VERTICALLY = 7
SQUARES_HORIZONTALLY = 5
SQUARE_LENGTH = 0.03
MARKER_LENGTH = 0.015
LENGTH_PX = 640   # total length of the page in pixels
MARGIN_PX = 20    # size of the margin in pixels
SAVE_NAME = 'ChArUco_Marker.png'
# ------------------------------

def create_and_save_new_board():
    dictionary = cv2.aruco.getPredefinedDictionary(ARUCO_DICT)
    board = cv2.aruco.CharucoBoard((SQUARES_VERTICALLY, SQUARES_HORIZONTALLY), SQUARE_LENGTH, MARKER_LENGTH, dictionary)
    size_ratio = SQUARES_HORIZONTALLY / SQUARES_VERTICALLY
    img = cv2.aruco.CharucoBoard.generateImage(board, (LENGTH_PX, int(LENGTH_PX*size_ratio)), marginSize=MARGIN_PX)
    cv2.imshow("img", img)
    cv2.waitKey(2000)
    cv2.imwrite(SAVE_NAME, img)

create_and_save_new_board()
```

チェスボードに何行・何列ほしいか、そして正方形（square）とマーカー（marker）のサイズを指定できる（ドキュメントではメートル単位で指定すべきとされているが、この場合は画像サイズを指定するので、実際に関心があるのは両者の比だけである）。上記の関数では：

- `Dictionary` は使用される Aruco マーカーの辞書（dictionary）を表す、
- `Board` は Charuco オブジェクトである、
- `img` はボードの描画（cv の Image オブジェクト）である。

<figure>

![](../../raw/assets/2023-charuco-boards-opencv/fig1.png)

<figcaption>上記の関数から得られたボード。</figcaption>
</figure>

### ボードで校正する

このステップでは、今保存したばかりの画像を印刷し、その写真を（おそらく何らかの面に貼り付けて）撮影しておくことになる。カメラ校正のためには、ボードを数種類の角度から撮った画像が少なくとも 10 枚はほしい。これは、校正がレンズの放射方向（radial）・接線方向（tangential）の歪みを補正し、画像を「理想的なピンホール（ideal pinhole）」カメラモデルへ変換するものだからである。校正は、画像上の点と期待される世界座標の点との間の最小二乗投影誤差（least squares projection error）を最小化する最適化問題を解くことでこれを行う——したがって画像が多いほど、最適化のためのデータ点が多くなる。

もしすべての画像が 1 つのフォルダに入っているなら、以下のスクリプトで画像に対して校正を実行し、結果を保存できる。

```c
# ------------------------------
# ENTER YOUR REQUIREMENTS HERE:
ARUCO_DICT = cv2.aruco.DICT_6X6_250
SQUARES_VERTICALLY = 7
SQUARES_HORIZONTALLY = 5
SQUARE_LENGTH = 0.03
MARKER_LENGTH = 0.015
# ...
PATH_TO_YOUR_IMAGES = '/Users/Ed/Downloads/Calibration_Images'
# ------------------------------

def calibrate_and_save_parameters():
    # Define the aruco dictionary and charuco board
    dictionary = cv2.aruco.getPredefinedDictionary(ARUCO_DICT)
    board = cv2.aruco.CharucoBoard((SQUARES_VERTICALLY, SQUARES_HORIZONTALLY), SQUARE_LENGTH, MARKER_LENGTH, dictionary)
    params = cv2.aruco.DetectorParameters()

    # Load PNG images from folder
    image_files = [os.path.join(PATH_TO_YOUR_IMAGES, f) for f in os.listdir(PATH_TO_YOUR_IMAGES) if f.endswith(".png")]
    image_files.sort()  # Ensure files are in order

    all_charuco_corners = []
    all_charuco_ids = []

    for image_file in image_files:
        image = cv2.imread(image_file)
        image_copy = image.copy()
        marker_corners, marker_ids, _ = cv2.aruco.detectMarkers(image, dictionary, parameters=params)
        
        # If at least one marker is detected
        if len(marker_ids) > 0:
            cv2.aruco.drawDetectedMarkers(image_copy, marker_corners, marker_ids)
            charuco_retval, charuco_corners, charuco_ids = cv2.aruco.interpolateCornersCharuco(marker_corners, marker_ids, image, board)
            if charuco_retval:
                all_charuco_corners.append(charuco_corners)
                all_charuco_ids.append(charuco_ids)

    # Calibrate camera
    retval, camera_matrix, dist_coeffs, rvecs, tvecs = cv2.aruco.calibrateCameraCharuco(all_charuco_corners, all_charuco_ids, board, image.shape[:2], None, None)

    # Save calibration data
    np.save('camera_matrix.npy', camera_matrix)
    np.save('dist_coeffs.npy', dist_coeffs)

    # Iterate through displaying all the images
    for image_file in image_files:
        image = cv2.imread(image_file)
        undistorted_image = cv2.undistort(image, camera_matrix, dist_coeffs)
        cv2.imshow('Undistorted Image', undistorted_image)
        cv2.waitKey(0)

    cv2.destroyAllWindows()

calibrate_and_save_parameters()
```

この関数で起きていることは：

- 依然として `dictionary`（Aruco マーカー用）と `board`（理想的なボード）を作成するが、加えて `params`（マーカーの検出のされ方を変えるために変更できるオブジェクト。例えば閾値処理（thresholding）を変更できる）も作る。
- 各画像について、期待されるマーカーと探索パラメータを与えて、まずマーカーを検出する。
- 鍵となるステップ `cv2.aruco.interpolateCornersCharuco` が、チェッカーボードのコーナーを見つけ、対応する Aruco の ID をそれらに対応づける。
- コーナーが見つかり識別されたなら、それらが収集されて関数に渡される。

<figure>

![](../../raw/assets/2023-charuco-boards-opencv/fig2.png)

<figcaption>レンズ歪みを補正するために、画像のコーナーが今やワープしている（warped）のが見て取れる。</figcaption>
</figure>

### ボードで姿勢を求める

ここが Charuco ボードの本当に有用な部分だ——チェッカーボードの校正能力と、Aruco マーカーの姿勢推定の両方を活用できる。

もちろん、姿勢推定のためには 1 枚の画像（あるいは動画がソースならフレーム）だけが必要である。以下の `detect_pose` 関数は 1 枚の画像を取るが、すべての校正画像を反復処理するために main 関数を追加した。コードはかなり自明だと思う。

```c
def detect_pose(image, camera_matrix, dist_coeffs):
    # Undistort the image
    undistorted_image = cv2.undistort(image, camera_matrix, dist_coeffs)

    # Define the aruco dictionary and charuco board
    dictionary = cv2.aruco.getPredefinedDictionary(ARUCO_DICT)
    board = cv2.aruco.CharucoBoard((SQUARES_VERTICALLY, SQUARES_HORIZONTALLY), SQUARE_LENGTH, MARKER_LENGTH, dictionary)
    params = cv2.aruco.DetectorParameters()

    # Detect markers in the undistorted image
    marker_corners, marker_ids, _ = cv2.aruco.detectMarkers(undistorted_image, dictionary, parameters=params)

    # If at least one marker is detected
    if len(marker_ids) > 0:
        # Interpolate CharUco corners
        charuco_retval, charuco_corners, charuco_ids = cv2.aruco.interpolateCornersCharuco(marker_corners, marker_ids, undistorted_image, board)

        # If enough corners are found, estimate the pose
        if charuco_retval:
            retval, rvec, tvec = cv2.aruco.estimatePoseCharucoBoard(charuco_corners, charuco_ids, board, camera_matrix, dist_coeffs, None, None)

            # If pose estimation is successful, draw the axis
            if retval:
                cv2.drawFrameAxes(undistorted_image, camera_matrix, dist_coeffs, rvec, tvec, length=0.1, thickness=15)
    return undistorted_image

def main():
    # Load calibration data
    camera_matrix = np.load['camera_matrix.npy']
    dist_coeffs = np.load['dist_coeffs.npy']

    # Iterate through PNG images in the folder
    image_files = [os.path.join(PATH_TO_YOUR_IMAGES, f) for f in os.listdir(PATH_TO_YOUR_IMAGES) if f.endswith(".png")]
    image_files.sort()  # Ensure files are in order

    for image_file in image_files:
        # Load an image
        image = cv2.imread(image_file)

        # Detect pose and draw axis
        pose_image = detect_pose(image, camera_matrix, dist_coeffs)

        # Show the image
        cv2.imshow('Pose Image', pose_image)
        cv2.waitKey(0)

main()
```

これにより、ボードの姿勢を取得できるはずだ（これはロボットの位置決め（localise）や、平面座標系の検出などに使える）。

<figure>

![](../../raw/assets/2023-charuco-boards-opencv/fig3.png)

<figcaption>座標系は、元画像の「左上（top left）」コーナーを基準としている。</figcaption>
</figure>
