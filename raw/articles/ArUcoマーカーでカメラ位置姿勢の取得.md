---
title: "ArUcoマーカーでカメラ位置姿勢の取得"
source: "https://qiita.com/namahoge/items/69b4e2c66f5446dc8798"
author:
  - "[[namahoge]]"
published: 2020-09-05
created: 2026-06-17
description: "記事のお引越しを考えてるので近々非公開にするかもしれないです… ChArUco マーカーボードで位置推定 も参考になるかもしれないです (この記事のコードめちゃくちゃ雑です・・・悪しからず・・・) はじめに ArUcoマーカーってカメラの自己位置推定に便利な気がし..."
tags:
  - "clippings"
---
この記事は最終更新日から3年以上が経過しています。

- 記事のお引越しを考えてるので近々非公開にするかもしれないです…
- [ChArUco マーカーボードで位置推定](https://qiita.com/namahoge/items/552da5f2495d0daef3d6) も参考になるかもしれないです
- (この記事のコードめちゃくちゃ雑です・・・悪しからず・・・)

## はじめに

- ArUcoマーカーってカメラの自己位置推定に便利な気がしてたんですが、探してもいいサンプルがなくて詰まったのでメモ
	- (もっといい書き方あれば教えてほしいです、、、)
- コード、素材、カメラパラメータ等はここに置いてます ⇨ [https://github.com/naruya/aruco](https://github.com/naruya/aruco)

## 環境

- python3.7

## 素材

- shisa.mp4

[![shisa.gif](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2F1d855f77-bf99-5871-b6c1-332fe946f36b.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=554265d95a0d9c65af5f2b02b091ffff)](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2F1d855f77-bf99-5871-b6c1-332fe946f36b.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=554265d95a0d9c65af5f2b02b091ffff)

## 出力

[![sample1 (1).gif](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2F88c53333-d509-65a8-cc89-a91b9b1be2fe.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=90d9d900ad44edcaa8fe815e6a4cfe65)](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2F88c53333-d509-65a8-cc89-a91b9b1be2fe.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=90d9d900ad44edcaa8fe815e6a4cfe65) [![sample2 (1).gif](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2Fef0cc55e-0e8d-be8d-6380-e300034283d0.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=2e84827bb163bdc3de264eb5d7d25c71)](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2Fef0cc55e-0e8d-be8d-6380-e300034283d0.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=2e84827bb163bdc3de264eb5d7d25c71)

## 理論的な

- この方の記事がわかりやすかったです
	- [https://mem-archive.com/2018/10/28/post-962/](https://mem-archive.com/2018/10/28/post-962/)
- カメラの外部パラメータ( $R$ と $T$ )は以下を満たす
	- c: カメラ( **画像** )座標系
		- w: 世界座標系
$$
\left[\right. X_{c} \\ Y_{c} \\ Z_{c} \left]\right. = R \left[\right. X_{w} \\ Y_{w} \\ Z_{w} \left]\right. + T
$$
- 世界座標系でのカメラの座標 $O_{w}$ を求めるには、まず $R^{- 1} = R^{\top}$ を使って、
$$
\left[\right. X_{w} \\ Y_{w} \\ Z_{w} \left]\right. = R^{\top} \left(\right. \left[\right. \begin{matrix}X_{c} \\ Y_{c} \\ Z_{c}\end{matrix} \left]\right. - T \left.\right)
$$
- 次に、 $O_{w}$ はカメラ座標系では原点なので、上の式に $\left(\left[\right. X_{c} Y_{c} Z_{c} \left]\right.\right)^{\top} = \left(\left[\right. 0 0 0 \left]\right.\right)^{\top}$ を代入して、
$$
O_{w} = \left[\right. O_{w}^{x} \\ O_{w}^{y} \\ O_{w}^{z} \left]\right. = R^{\top} \left(\right. - T \left.\right)
$$
- また、カメラの正面向き $v z_{w}$ ( $v z_{c} = \left(\left[\right. 0 0 1 \left]\right.\right)^{\top}$ )は、カメラ座標 $\left(\left[\right. X_{c} Y_{c} Z_{c} \left]\right.\right)^{\top} = \left(\left[\right. 0 0 1 \left]\right.\right)^{\top}$ を考えることで、
$$
v z_{w} = R^{\top} \left(\right. \left[\right. \begin{matrix}0 \\ 0 \\ 1\end{matrix} \left]\right. - T \left.\right) - O_{w} = R^{\top} \left[\right. 0 \\ 0 \\ 1 \left]\right.
$$
- 他のカメラの向き $v x_{w}$ ( $v x_{c} = \left(\left[\right. 1 0 0 \left]\right.\right)^{\top}$: カメラ右向き)、 $v y_{w}$ ( $v y_{c} = \left(\left[\right. 0 1 0 \left]\right.\right)^{\top}$: カメラ下向き) も同様

### 注意ポイント

- 座標系の取り方の微妙な違い(どっちも右手座標系＆それはそう感はあるけど一応)
	- 世界座標系(アルコマーカーの座標系):
		- マーカー自体がxy平面上にあって、右がx軸正、 **上** がy軸正、マーカー上空がz軸正
		- カメラ座標系(OpenCVのカメラ画像に対する座標系):
		- 画像右がx軸正、画像 **下** がy軸正、画像奥がz軸正
- え、カメラの歪みとか使わずにRとTで世界座標系での位置求めちゃっていいの？と思ったけどたぶんRとTはカメラの歪みとか考慮して求められてるし問題ない気がしている(とりあえず経験的には実用上問題ない)

## コード

## 1\. 準備

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
from skvideo.io import vread
import moviepy.editor as mpy
from tqdm import tqdm
from mpl_toolkits.mplot3d import axes3d, Axes3D

def npy_to_gif(npy, filename):
    clip = mpy.ImageSequenceClip(list(npy), fps=10)
    clip.write_gif(filename)

vid = vread("src/shisa.mp4")
print(vid.shape)
```

(524, 1920, 1080, 3)

## 2\. アルコマーカー

```python
aruco_dict = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
aruco = cv2.aruco.drawMarker(aruco_dict, 0, 256)
cv2.imwrite("aruco.png", aruco)
```

[![aruco.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/188173/c47466e8-60f3-e2aa-229a-2c361b8e9c11.png)](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2Fc47466e8-60f3-e2aa-229a-2c361b8e9c11.png?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=abc8db3f36a9132024459c5340d74102)

- これを印刷して脚立に貼り付けました

## 3\. カメラの設定

- Google Pixel3 の録画モード、倍率1、で撮りました

```python
marker_length = 0.07 # [m] ### 注意！
mtx = np.load("camera/mtx.npy")
dist = np.load("camera/dist.npy")
```

## 4\. メイン

- 画像をリサイズすると `xyz` や `rpy` の値(スケール?)も変わるので注意してください
- rpy(roll pitch yaw)はplotには使わないですが一応

```python
XYZ = []
RPY = []
V_x = []
V_y = []
V_z = []

for frame in vid[:500:25]:  # 全部処理すると重いので…
    frame = frame[...,::-1]  # BGR2RGB
    corners, ids, _ = cv2.aruco.detectMarkers(frame, aruco_dict)

    if len(corners) == 0:
        continue

    rvec, tvec, _ = cv2.aruco.estimatePoseSingleMarkers(corners, marker_length, mtx, dist)

    R = cv2.Rodrigues(rvec)[0]  # 回転ベクトル -> 回転行列
    R_T = R.T
    T = tvec[0].T

    xyz = np.dot(R_T, - T).squeeze()
    XYZ.append(xyz)

    rpy = np.deg2rad(cv2.RQDecomp3x3(R_T)[0])
    RPY.append(rpy)
    
    V_x.append(np.dot(R_T, np.array([1,0,0])))
    V_y.append(np.dot(R_T, np.array([0,1,0])))
    V_z.append(np.dot(R_T, np.array([0,0,1])))

    # ---- 描画
    cv2.aruco.drawDetectedMarkers(frame, corners, ids, (0,255,255))
    cv2.aruco.drawAxis(frame, mtx, dist, rvec, tvec, marker_length/2)
    cv2.imshow('frame', frame)
    cv2.waitKey(1)
    # ----

cv2.destroyAllWindows()
```

- こんな感じ

[![shisa.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/188173/7b9cc4ee-5076-080c-ada8-97ec78540a09.png)](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2F7b9cc4ee-5076-080c-ada8-97ec78540a09.png?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=f3c58935dfffa0a3295e2b48890e363a)

- ちなみに `rpy` は、
	- `cv2.RQDecomp3x3()` を使う方法
		- `cv2.decomposeProjectionMatrix()` を使う方法
		- `arctan()` やら `arcsin()`
- を使う方法などなどありそう(後述)

## 5\. カメラ位置の描画

```python
def plot_all_frames(elev=90, azim=270):
    frames = []

    for t in tqdm(range(len(XYZ))):
        fig = plt.figure(figsize=(4,3))
        ax = Axes3D(fig)
        ax.view_init(elev=elev, azim=azim)
        ax.set_xlim(-2, 2); ax.set_ylim(-2, 2); ax.set_zlim(-2, 2)
        ax.set_xlabel("x"); ax.set_ylabel("y"); ax.set_zlabel("z")

        x, y, z = XYZ[t]
        ux, vx, wx = V_x[t]
        uy, vy, wy = V_y[t]
        uz, vz, wz = V_z[t]

        # draw marker
        ax.scatter(0, 0, 0, color="k")
        ax.quiver(0, 0, 0, 1, 0, 0, length=1, color="r")
        ax.quiver(0, 0, 0, 0, 1, 0, length=1, color="g")
        ax.quiver(0, 0, 0, 0, 0, 1, length=1, color="b")
        ax.plot([-1,1,1,-1,-1], [-1,-1,1,1,-1], [0,0,0,0,0], color="k", linestyle=":")

        # draw camera
        ax.quiver(x, y, z, ux, vx, wx, length=0.5, color="r")
        ax.quiver(x, y, z, uy, vy, wy, length=0.5, color="g")
        ax.quiver(x, y, z, uz, vz, wz, length=0.5, color="b")

        # save for animation
        fig.canvas.draw()
        frames.append(np.array(fig.canvas.renderer.buffer_rgba()))
        plt.close()

    return frames
```

```python
frames = plot_all_frames(elev=105, azim=270)
npy_to_gif(frames, "src/sample1.gif")

frames = plot_all_frames(elev=165, azim=270)
npy_to_gif(frames, "src/sample2.gif")
```

[![sample1 (1).gif](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2F88c53333-d509-65a8-cc89-a91b9b1be2fe.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=90d9d900ad44edcaa8fe815e6a4cfe65)](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2F88c53333-d509-65a8-cc89-a91b9b1be2fe.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=90d9d900ad44edcaa8fe815e6a4cfe65) [![sample2 (1).gif](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2Fef0cc55e-0e8d-be8d-6380-e300034283d0.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=2e84827bb163bdc3de264eb5d7d25c71)](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2Fef0cc55e-0e8d-be8d-6380-e300034283d0.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=2e84827bb163bdc3de264eb5d7d25c71)

### デフォルトの向き

```python
ax.quiver(x, y, z, 1,0,0, length=0.5, color="r")
ax.quiver(x, y, z, 0,1,0, length=0.5, color="g")
ax.quiver(x, y, z, 0,0,1, length=0.5, color="b")
```

- ってやると、

[![sample3.gif](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2F9f9df930-8f76-4006-cde1-e16506440079.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=10c725147b6fbad836fe8c51ee371539)](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F188173%2F9f9df930-8f76-4006-cde1-e16506440079.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=10c725147b6fbad836fe8c51ee371539)

- アルコマーカー使った回転ベクトル/回転行列は、⇧からの回転(の逆変換)を求めてくれてる
	- `R.T` とかする必要あるので
		- (どっちが逆と言われるべきなのかはよくわからない)

## おまけ

### roll pitch yaw を求める他の方法

```python
rpy = np.deg2rad(cv2.RQDecomp3x3(R_T)[0])
print(rpy)

# Tはなんでもいい & この用途だとあんまよくない方法だと思う
rpy = cv2.decomposeProjectionMatrix(np.hstack([R_T, -T]))[6]  # [0~5]は使わない
rpy = np.deg2rad(rpy.squeeze())
print(rpy)

r = np.arctan2(-R_T[2][1], R_T[2][2])
p = np.arcsin(R_T[2][0])
y = np.arctan2(-R_T[1][0], R_T[0][0])
rpy = - np.array([r, p, y])
print(rpy)
```

- 全部同じ
- 以上、回転行列 ⇨ 回転ベクトルでした

### roll pitch yaw と回転行列の関係

```python
def eulerAnglesToRotationMatrix(euler):
    R_x = np.array([[                1,                 0,                 0],
                    [                0,  np.cos(euler[0]), -np.sin(euler[0])],
                    [                0,  np.sin(euler[0]),  np.cos(euler[0])]])
    R_y = np.array([[ np.cos(euler[1]),                 0,  np.sin(euler[1])],
                    [ 0,                                1,                 0],
                    [-np.sin(euler[1]),                 0,  np.cos(euler[1])]])
    R_z = np.array([[ np.cos(euler[2]), -np.sin(euler[2]),                 0],
                    [ np.sin(euler[2]),  np.cos(euler[2]),                 0],
                    [                0,                 0,                 1]])
    R = np.dot(R_z, np.dot(R_y, R_x))
    return R

diff = eulerAnglesToRotationMatrix(rpy) - R_T
print(diff.astype(np.float16))

from scipy.spatial.transform import Rotation
diff = Rotation.from_euler('xyz', rpy).as_matrix() - R_T
print(diff.astype(np.float16))
```

- (diff は 0)
- `eulerAnglesToRotationMatrix()` を使えば回転行列になる(戻せる)
	- それぞれの成分の回転行列の積
- `eulerAnglesToRotationMatrix()` を `scipy` でやったverが2個目
- 以上、回転ベクトル ⇨ 回転行列の変換でした

## 以上！

よければLGTMを～

[3](#comments)

コメント一覧へ移動

X（Twitter）でシェアする

Facebookでシェアする

はてなブックマークに追加する

新規登録して、もっと便利にQiitaを使ってみよう

1. あなたにマッチした記事をお届けします
2. 便利な情報をあとで効率的に読み返せます
3. ダークテーマを利用できます
[ログインすると使える機能について](https://help.qiita.com/ja/articles/qiita-login-user)

## @namahogeのピックアップ記事

## 今日のトレンド記事

[この記事誰得？ 私しか得しないニッチな技術で記事投稿！](https://qiita.com/official-events/3af9413ea59cb9f9b1d8)

## 「正規表現が0.002ミリ秒遅かった」という理由だけで、全角/半角判定をすべて『ビット演算』で実装した話

## 技術力だけでは選ばれない。未経験エンジニアが現場で差をつける「対話の技術」5選

## VRAM 12GBでQwen 35Bを動かす — エキスパートをGPUに載せないほど速くなった話

## 未経験からエンジニアを目指すなら知っておきたい、職種の広がり方と成長を続けるコツ

この記事は以下の記事からリンクされています

- [「3D位置のわかっているターゲット点の画像から、ガウス・ニュートン法でカメラ位置・向きを推定」のシミュレーション](https://qiita.com/nguti/items/6161f2ccd1a0cc75c898)
- [Raspberry PiでArUcoを使ってみる](https://qiita.com/h-kiyo/items/764673e6dafafc19eb14)