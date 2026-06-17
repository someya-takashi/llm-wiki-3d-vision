---
type: source
source_path: raw/articles/Using ChArUco boards in OpenCV.md
source_kind: article
title: "Using ChArUco boards in OpenCV"
authors: [Ed Twomey]
year: 2023
venue: Medium
ingested: 2026-06-17
tags: [camera-calibration, pose-estimation, fiducial-markers, opencv, image-rectification]
translation: "[[translations/2023-charuco-boards-opencv]]"
---

# Using ChArUco boards in OpenCV

> 原典: [[translations/2023-charuco-boards-opencv]] ・ `raw/articles/Using ChArUco boards in OpenCV.md`
> 著者・媒体・年: Ed Twomey ・ Medium ・ 2023

## 一言まとめ

OpenCV（オープンソースのコンピュータビジョンライブラリ）の **ChArUco ボード**を使って、(1) カメラを校正し（[[camera-calibration]]）、(2) ボードの姿勢を推定する（[[pose-estimation]]）までを、最新 API のコード付きで通す実務チュートリアル記事。研究論文ではなく、3D Vision パイプラインの**最上流にある「カメラ校正」という前提**を実際に作る手順を示すハンズオン。

## 背景と問題意識

3D Vision の幾何パイプライン（[[structure-from-motion]]・[[multi-view-stereo]]・[[simultaneous-localization-and-mapping]]）は、暗黙のうちに「カメラの**内部パラメータ（intrinsics, 焦点距離や主点などレンズ・センサ固有の量）**が既知で、レンズ歪みが補正済み」という前提に立つことが多い。その前提を満たす作業が **camera calibration（カメラ校正）** であり、本記事はその最も実務的な入口を扱う。

校正に使う「板」には系譜がある。

- **チェスボード（chessboard）**: 古典的な校正ターゲット。白黒の格子コーナーを検出して使う。ただし**一部でも隠れると検出に失敗**し、しかも各コーナーが「どのコーナーか」を一意に区別できない（格子は対称なので取り違えが起きる）。
- **ArUco マーカー（Aruco marker）**: 白黒の正方形に符号化された**一意の ID** を持つ人工マーカー（fiducial marker, 既知形状の目印）。ロボティクスで姿勢推定に使われ、ID から座標系を確定できる。
- **ChArUco ボード**: 上記 2 つを融合したもの——チェスボードの各白マスに ArUco マーカーを埋め込む。これにより「サブピクセル精度で出るチェスボードのコーナー」と「ArUco の一意 ID」の長所を両取りでき、**部分遮蔽に強く**、各コーナーの同定が一意になる。校正にも姿勢推定にも使える。

記事はもう 1 つ実用上重要な注意を主題にしている。**OpenCV 4.8 前後で aruco ライブラリの API が大きく変わり、ネット上の旧コードが軒並み動かなくなった**点だ（例: 旧 `cv2.aruco.CharucoBoard_create(w, h, ...)` → 新 `cv2.aruco.CharucoBoard((w, h), ...)`）。利用には `opencv-contrib-python`（拡張モジュール入り）が必要で、`headless` 版は GUI 表示ができない。

## 提案手法 / 手順の要点

記事は 3 段構成で、各段に完結したスクリプトが付く。

1. **ボードの生成**: `cv2.aruco.getPredefinedDictionary(DICT_6X6_250)` で ArUco 辞書を作り、`cv2.aruco.CharucoBoard((7,5), square_len, marker_len, dictionary)` でボード定義、`generateImage(...)` で印刷用画像を出力。サイズはメートル指定だが、実質的に効くのは正方形長とマーカー長の**比**。生成画像を印刷し、面に貼って撮影しておく。

<figure>

![](../../raw/assets/2023-charuco-boards-opencv/fig1.png)

<figcaption>図1（[[translations/2023-charuco-boards-opencv]] より）: 生成された 7×5 の ChArUco ボード。白マスに一意 ID を持つ ArUco マーカーが埋め込まれている。</figcaption>
</figure>

2. **校正（calibration）**: 異なる角度から撮った**最低 10 枚**のボード画像を用意。各画像で `detectMarkers` → 鍵となる `interpolateCornersCharuco` でチェスボードコーナーを補間し各コーナーに ArUco ID を対応づけ → 全画像のコーナー集合を `calibrateCameraCharuco` に渡すと、**カメラ行列 `camera_matrix`（内部パラメータ）** と **歪み係数 `dist_coeffs`** が得られる。校正は「画像上の点と、ボード上の既知 3D 点を投影した点との**最小二乗再投影誤差（least squares projection error）**を最小化する最適化問題」を解いており、画像枚数が多いほど最適化のデータ点が増えて安定する。得た `camera_matrix` / `dist_coeffs` で `cv2.undistort` するとレンズ歪みが除去できる。

<figure>

![](../../raw/assets/2023-charuco-boards-opencv/fig2.png)

<figcaption>図2（[[translations/2023-charuco-boards-opencv]] より）: 歪み補正（undistort）後の画像。レンズ歪みを打ち消すため画像の縁が外側へワープしている。これが「理想的なピンホールカメラ」へ近づけた状態。</figcaption>
</figure>

3. **姿勢推定（pose estimation）**: 校正済みパラメータを読み込み、1 枚の画像（または動画 1 フレーム）で十分。`undistort` → `detectMarkers` → `interpolateCornersCharuco` → `estimatePoseCharucoBoard` で、ボードに対するカメラの姿勢——**回転ベクトル `rvec`** と**並進ベクトル `tvec`**——が求まる。`drawFrameAxes` で座標軸を重畳描画する。座標系の原点は元画像の「左上」コーナー。用途はロボットの自己位置決めや平面座標系の検出など。

<figure>

![](../../raw/assets/2023-charuco-boards-opencv/fig3.png)

<figcaption>図3（[[translations/2023-charuco-boards-opencv]] より）: 推定姿勢から描いた 3 軸（R=x, G=y, B=z）。ボード平面に対するカメラの回転 rvec・並進 tvec が得られている。</figcaption>
</figure>

## 実験結果と知見

実務記事のため定量ベンチマークはない。示されるのは「ボード生成 → 多角度撮影 → 校正で `camera_matrix`/`dist_coeffs` を得る → undistort で歪みが消える → 単一画像から姿勢（rvec, tvec）が取れて座標軸が正しく描かれる」という end-to-end の動作確認である。知見として重要なのは、**ChArUco が「チェスボードの精密コーナー」と「ArUco の一意 ID・遮蔽耐性」を両立**するため、標準チェッカーボードでは難しい「校正と姿勢推定を 1 枚の板で両立する」ことを可能にしている点。

## 限界・批判的視点

- **API バージョン依存が主題**: 記事自体が「OpenCV 4.8 で API が変わり旧コードが壊れた」ことへの対処であり、将来のバージョンで再び陳腐化しうる（コード中 `np.load[...]` は本来 `np.load(...)` の誤記など、細部の正確性は割り引いて読む必要がある）。
- **平面ターゲット前提**: ChArUco は平面の校正ターゲット。広視野・魚眼など強い歪みでは別モデル（fisheye 校正）が要る。
- **定量評価なし**: 再投影誤差の実数値や精度比較は示されない。校正品質（reprojection error の RMS）は本来確認すべき指標。
- 学術的新規性はなく、あくまで「3D Vision の前段として誰もが踏む校正作業」の実装ガイドである。

## 既存 wiki との接続

この記事が扱う **camera calibration は、本 wiki が暗黙の前提にしてきた「カメラ内部パラメータ既知」を実際に満たす作業**である。[[structure-from-motion]] が「射影行列が必要」と述べる、その射影行列の内部成分を与えるのが校正であり、[[multi-view-stereo]] の「既知カメラ姿勢」も校正＋[[pose-estimation]]の産物だ。さらに、校正が解く**最小二乗再投影誤差の最小化は [[bundle-adjustment]]（再投影誤差最小化で姿勢と 3D 点を同時最適化）と同じ原理**であり、規模（数枚の平面ボード vs 全シーンの姿勢・点群）が違うだけと整理できる。姿勢推定 `rvec`/`tvec` は SfM・SLAM が画像対応から推定するカメラ外部パラメータと同種の量であり、ここでは既知 3D-2D 対応（マーカー）から直接解いている点が異なる（[[pose-estimation]] 参照）。

## 用語と略称

- **ChArUco**: Chessboard + ArUco。チェスボードに ArUco マーカーを埋め込んだ校正・姿勢推定用ボード。
- **ArUco**: 一意 ID を符号化した正方形の人工マーカー（fiducial marker, 既知形状の目印）。
- **fiducial marker（基準マーカー）**: 既知の形状・配置を持ち、画像から検出して座標系の基準に使う人工目印。
- **camera intrinsics（内部パラメータ）**: 焦点距離・主点など、カメラ固有でシーンに依存しない量。`camera_matrix`（3×3）に格納。
- **distortion coefficients（歪み係数, `dist_coeffs`）**: レンズの放射方向・接線方向の歪みを表す係数。
- **pinhole camera model（ピンホールカメラモデル）**: 1 点を通る理想的な投影モデル。校正はレンズ歪みを補正してこのモデルへ近づける。
- **reprojection error（再投影誤差）**: 推定パラメータで 3D 点を画像へ投影し直した位置と、実観測点とのズレ。校正・[[bundle-adjustment]] の最小化対象。
- **undistort / rectification（歪み補正 / 整流）**: 校正結果でレンズ歪みを除去し、直線が直線に写る画像へ変換すること。
- **rvec / tvec**: 姿勢を表す回転ベクトル（Rodrigues 表現）と並進ベクトル。カメラの外部パラメータ（extrinsics）。
- **PnP（Perspective-n-Point）**: 既知の 3D 点群とその 2D 投影の対応から、カメラ姿勢を解く問題（[[pose-estimation]] の基本）。

## 関連ページ

- [[camera-calibration]] — 本記事の主題（カメラ校正の概念）
- [[pose-estimation]] — ボード姿勢推定（rvec/tvec, PnP, fiducial マーカー）
- [[structure-from-motion]] — 校正済み内部パラメータを前提に姿勢・3D を推定
- [[multi-view-stereo]] — 既知カメラ（校正＋姿勢）下で密な復元
- [[bundle-adjustment]] — 再投影誤差最小化の同根の最適化
- [[translations/2023-charuco-boards-opencv]] — 全文訳
- 全体像: [[overview]]
