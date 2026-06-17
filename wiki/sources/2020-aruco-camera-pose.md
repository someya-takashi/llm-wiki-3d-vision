---
type: source
source_path: raw/articles/ArUcoマーカーでカメラ位置姿勢の取得.md
source_kind: article
title: "ArUcoマーカーでカメラ位置姿勢の取得"
authors: [namahoge]
year: 2020
venue: Qiita
ingested: 2026-06-17
tags: [pose-estimation, camera-extrinsics, fiducial-markers, aruco, opencv, rotation-representation]
---

# ArUcoマーカーでカメラ位置姿勢の取得

> 原典: `raw/articles/ArUcoマーカーでカメラ位置姿勢の取得.md`（Qiita, 2020-09-05）
> 著者・媒体・年: namahoge ・ Qiita ・ 2020
> 原典が日本語のため翻訳ページ（translations）は作成していない（CLAUDE.md 言語ポリシー）。コード・素材は著者リポジトリ https://github.com/naruya/aruco

## 一言まとめ

OpenCV で**単一の ArUco マーカー**からカメラ姿勢（回転ベクトル `rvec`・並進ベクトル `tvec`）を推定し、そこから**世界座標系（マーカー基準）でのカメラの位置と向きを逆算**して、動画全フレームのカメラ軌跡を 3D 可視化する実践メモ。姿勢推定（[[pose-estimation]]）の「マーカー → カメラ姿勢 → 世界座標でのカメラ位置」という座標変換の具体例。

## 背景と問題意識

**ArUco マーカー（fiducial marker, 一意 ID を符号化した白黒正方形の人工目印）** は、1 個を撮るだけでカメラとマーカーの相対姿勢が取れるため、カメラの自己位置推定（self-localization）に便利。ただし当時「単一マーカーからカメラの世界座標位置を求める」良いサンプルが乏しく、その手順を書き残したのが本記事。先に ingest した [[sources/2023-charuco-boards-opencv]] が**ボード（複数マーカー＋チェスボード）**で校正と姿勢推定を行うのに対し、本記事は**単一マーカー**で姿勢だけを取り、さらに**外部パラメータ R, T を使った座標変換の数学**を明示する点が補完的。

前提として、カメラの**内部パラメータ（intrinsics）`mtx` と歪み係数 `dist` は校正済み**（`np.load` で読み込む）。これらは [[camera-calibration]] の産物であり、本記事はその下流にあたる。

<figure>

![](../../raw/assets/2020-aruco-camera-pose/fig1.png)

<figcaption>図1（原典より）: 生成した ArUco マーカー（辞書 DICT_4X4_50 の id=0）。これを印刷して被写体（脚立）に貼り付け、動画に写し込む。</figcaption>
</figure>

## 提案手法 / 手順

1. **マーカー生成**: `cv2.aruco.getPredefinedDictionary(DICT_4X4_50)` で辞書を作り、`drawMarker` で画像化・印刷。
2. **カメラ設定**: スマホ録画。マーカーの一辺長 `marker_length`（メートル）と校正済み `mtx`/`dist` を用意。
3. **姿勢推定（各フレーム）**: `cv2.aruco.detectMarkers` でマーカー検出 → `cv2.aruco.estimatePoseSingleMarkers(corners, marker_length, mtx, dist)` で **`rvec`（回転ベクトル）・`tvec`（並進ベクトル）** を取得。`cv2.Rodrigues(rvec)` で回転ベクトルを**回転行列 R** に変換。
4. **世界座標でのカメラ位置を逆算**: 下記の数学で `O_w = Rᵀ(-T)` を計算し、軌跡として蓄積。
5. **可視化**: matplotlib の 3D プロットで、マーカー座標系（原点＋RGB 軸＋点線の枠）と各フレームのカメラ位置・向きをアニメーション GIF 化。

<figure>

![](../../raw/assets/2020-aruco-camera-pose/fig2.png)

<figcaption>図2（原典より）: 1 フレームでの検出結果。貼り付けた ArUco マーカーが検出され、`drawAxis` でマーカー上に座標軸（姿勢）が描かれている。上に乗っているのは被写体のシーサー。</figcaption>
</figure>

### 核心の数学 — 外部パラメータと世界座標でのカメラ位置

カメラの**外部パラメータ（extrinsics, 回転 R と並進 T）** は、世界座標系の点 $X_w$ をカメラ座標系の点 $X_c$ へ写す変換として次を満たす（ここで世界座標系＝マーカーの座標系）。

$$X_c = R\,X_w + T$$

これを逆に解くと、世界座標系での点は

$$X_w = R^{\top}\,(X_c - T) \quad (\because R^{-1} = R^{\top},\ R \text{ は回転行列})$$

カメラ中心 $O_w$ は**カメラ座標系では原点** $X_c = [0,0,0]^\top$ なので、代入して

$$O_w = R^{\top}(-T)$$

が**世界座標系（マーカー基準）でのカメラ位置**。同様に、カメラの正面向き（カメラ座標で $[0,0,1]^\top$）を世界座標系で表すと向きベクトルは $v_z = R^{\top}[0,0,1]^\top$ となり、右向き・下向きも $R^{\top}$ を各軸単位ベクトルに掛けて得られる。これが「マーカーに対するカメラの姿勢」から「世界の中でカメラがどこにいて・どこを向くか」を出す、姿勢推定の実務的な肝である。

> 補足: `estimatePoseSingleMarkers` が返す `rvec`/`tvec` は「マーカーを基準としたカメラの姿勢の逆変換」に相当し、カメラ位置を出すには `R.T`（転置＝逆回転）が要る——という点が原典の注意ポイント。

### 座標系の規約（つまずきやすい点）

- **世界座標系（ArUco マーカーの座標系）**: マーカーが xy 平面上にあり、右が x 軸正、**上**が y 軸正、マーカー上空が z 軸正。
- **カメラ座標系（OpenCV の画像座標系）**: 画像の右が x 軸正、画像**下**が y 軸正、画像の奥が z 軸正。
- 両者とも右手系だが y 軸の上下向きが逆になっている点に注意。原典は「歪みを使わず R, T だけで世界座標位置を求めてよいのか？」という疑問に、R, T が校正済みパラメータの下で求まっているため実用上問題ない、と経験則で答えている。

### 回転表現と RPY（おまけ）

- `rvec`（回転ベクトル, Rodrigues 表現）⇄ 回転行列 R は `cv2.Rodrigues` で相互変換。
- **roll/pitch/yaw（RPY, オイラー角）** は複数の出し方がある: `cv2.RQDecomp3x3`（RQ 分解）、`cv2.decomposeProjectionMatrix`、`arctan2`/`arcsin` を直接使う方法——いずれも同じ結果。
- 逆に RPY から回転行列へは、各軸回転 $R_x, R_y, R_z$ の積（`scipy.spatial.transform.Rotation` でも可）で戻せる。

<figure>

![](../../raw/assets/2020-aruco-camera-pose/fig3.gif)

<figcaption>図3（原典 sample1 より）: 推定したカメラ軌跡の 3D 可視化。原点＋点線枠がマーカー座標系（RGB 軸）、離れた位置の小さな矢印群が各フレームのカメラ位置と姿勢（Rᵀ で世界座標へ変換した向き）。</figcaption>
</figure>

## 実験結果と知見

定量評価のない個人メモだが、示されるのは「単一マーカーから `estimatePoseSingleMarkers` で姿勢を取り、`O_w = Rᵀ(-T)` でカメラ位置を逆算すれば、動画を通じたカメラの 3D 軌跡が再構成できる」という end-to-end の動作。知見の核は、**姿勢推定の出力（マーカー基準のカメラ姿勢）を、転置 R による座標変換で「世界座標系でのカメラ位置・向き」へ読み替える**手続きを具体的なコードと数式で固定した点にある。

## 限界・批判的視点

- **カジュアルな個人メモ**: 著者自身「コードがめちゃくちゃ雑」と断り、`np.load[...]`（本来 `np.load(...)`）等の誤記もある。コードは雰囲気を掴む用途。
- **単一マーカーの弱さ**: マーカー 1 個は部分遮蔽・斜め視・小ささに弱く、姿勢が不安定になりやすい。遮蔽耐性・精度を上げるには ChArUco ボード（[[sources/2023-charuco-boards-opencv]]）の方が堅牢。
- **歪み補正の扱いが経験則**: 「R, T で世界座標を求めてよいか」を理論で詰めず経験的に問題なしとしている。
- **定量評価なし**: 再投影誤差や軌跡精度の数値はない。
- **原典の永続性**: 著者が記事の非公開化を予告しており、本要約とローカル保存画像が将来の参照点になる。

## 用語と略称

- **ArUco マーカー**: 一意 ID を符号化した白黒正方形の fiducial marker（基準マーカー）。
- **extrinsics（外部パラメータ）**: カメラの世界に対する姿勢＝回転 R・並進 T。intrinsics（内部パラメータ）と対をなす（→ [[camera-calibration]]）。
- **rvec / tvec**: 回転ベクトル（Rodrigues 表現）・並進ベクトル。`estimatePoseSingleMarkers` の出力。
- **Rodrigues 変換**: 回転ベクトル ⇄ 回転行列の相互変換（`cv2.Rodrigues`）。
- **RPY（roll/pitch/yaw）**: 3 軸まわりの回転で姿勢を表すオイラー角表現。
- **RQ 分解（RQDecomp3x3）**: 回転行列を各軸回転に分解しオイラー角を得る手法。
- **fiducial marker（基準マーカー）**: 既知の形状・ID を持ち、画像から検出して座標系の基準に使う人工目印。

## 関連ページ

- [[pose-estimation]] — 本記事は単一マーカー版の姿勢推定＋世界座標カメラ位置の逆算を具体化
- [[camera-calibration]] — 前提となる `mtx`/`dist`（内部パラメータ・歪み）の供給元
- [[sources/2023-charuco-boards-opencv]] — ボード版（estimatePoseCharucoBoard）。単一マーカー vs ボードの対比
- [[structure-from-motion]] ・ [[simultaneous-localization-and-mapping]] — R, T はこれらが画像対応から推定するカメラ外部パラメータと同種の量
- 全体像: [[overview]]
