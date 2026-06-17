---
type: source
source_path: raw/articles/Camera Calibration Explained_ Enhancing Accuracy in Computer Vision Applications.md
source_kind: article
title: "Camera Calibration Explained: Enhancing Accuracy in Computer Vision Applications"
authors: [Md Faruk Alam]
year: 2024
venue: Medium (Perceptron Perspectives)
ingested: 2026-06-17
tags: [camera-calibration, pinhole-camera, lens-distortion, zhang-method, computer-vision]
translation: "[[translations/2024-camera-calibration-explained]]"
---

# Camera Calibration Explained — コンピュータビジョン応用における精度の向上

> 原典: [[translations/2024-camera-calibration-explained]] ・ `raw/articles/Camera Calibration Explained_ Enhancing Accuracy in Computer Vision Applications.md`
> 著者・媒体・年: Md Faruk Alam ・ Medium（Perceptron Perspectives） ・ 2024

## 一言まとめ

カメラ校正（[[camera-calibration]]）を初学者向けに俯瞰した解説記事。**射影式 x = PX** を出発点に、カメラ行列 P が含む**内部パラメータ（intrinsics）・外部パラメータ（extrinsics）**を整理し、チェスボードを使った校正手順（Zhang の手法・OpenCV `calibrateCamera`）と、3D 復元・ロボティクス・AR・医用画像・スポーツ分析という応用の広がりを示す。

## 背景と問題意識

「まっすぐな線が曲がって写る」「物体が実際より近く／遠く見える」——こうした写真の歪みやスケールの食い違いは、カメラが 3D 世界を 2D 画像へ落とす過程で生じる。記事はこれを**眼科での視力検査**にたとえ、「カメラがどう世界を見るか」を測って補正するのがカメラ校正だと導入する。スマホ撮影から自動運転まで、画像から正確な幾何情報を取り出すあらゆる応用の前提になる、という動機づけ。

本 wiki ではすでに [[camera-calibration]] 概念ページを持つが、本記事はそこに**射影式 x = PX の明示**と**Zhang の手法**という具体を補強する位置づけ。

## 提案手法 / 主張（記事の骨子）

### 射影式 x = PX とカメラ行列

校正の核心は、3D 世界の点 X を 2D 画像の点 x へ写す関係 **x = PX**。P が**カメラ行列（camera matrix）**で、3×4 の行列としてカメラの全パラメータを担う。

<figure>

![](../../raw/assets/2024-camera-calibration-explained/fig1.png)

<figcaption>図1（[[translations/2024-camera-calibration-explained]] より）: x = PX のベクトル表現。左の同次座標の画像点（3×1）＝ 中央のカメラ行列（3×4, 要素 p₁…p₁₂）× 右の同次座標の世界点（4×1, [X Y Z 1]ᵀ）。3D 点を 2D 画像へ写す射影をひとつの行列で表す。</figcaption>
</figure>

カメラ行列 P は 2 種類のパラメータからなる。

- **内部パラメータ（intrinsics, カメラの「個性」）**: 焦点距離（focal length, ズーム度合い）／主点（principal point, 画像中心の真の位置）／スキュー（skew, 画素の形・整列）／アスペクト比（aspect ratio, 画素の幅と高さの比）。カメラ固有でシーンに依存しない。
- **外部パラメータ（extrinsics, カメラの「位置」）**: 回転（rotation, カメラの向き）／並進（translation, 空間中の位置）。シーン／世界座標に対するカメラの姿勢（→ [[pose-estimation]]）。

> 補足: 本 wiki の [[camera-calibration]] では内部パラメータを 3×3 のカメラ行列 K、射影全体を `x ~ K[R|t]X` と書いた。記事の P はこの `K[R|t]` をまとめた 3×4 射影行列にあたり、内部（K）と外部（R, t）を一体で含む点に注意。

### なぜ必要か（レンズ歪み）

校正の用途として、レンズ歪み補正・正確な測定（製造・建設）・コンピュータビジョン強化・AR の整合を挙げる。広角自撮りで顔が歪むのが**レンズ歪み**の典型。

<figure>

![](../../raw/assets/2024-camera-calibration-explained/fig2.jpeg)

<figcaption>図2（[[translations/2024-camera-calibration-explained]] より）: 代表的なレンズ歪み。樽型歪み（barrel distortion, 中心が膨らむ）と糸巻き型歪み（pincushion distortion, 中心がへこむ）。直線が曲がって写るのを校正で補正する。</figcaption>
</figure>

### 校正手順とコード

5 ステップ: (1) チェスボードの校正ターゲットを用意 → (2) 多角度・多距離で複数撮影（パターン全体が写るように。記事は 10〜15 枚以上を推奨） → (3) コーナー検出 → (4) **Zhang の手法**や OpenCV で内部・外部パラメータを計算 → (5) **再投影誤差（reprojection error）**で精度を評価。

<figure>

![](../../raw/assets/2024-camera-calibration-explained/fig4.png)

<figcaption>図4（[[translations/2024-camera-calibration-explained]] より）: 校正画像。チェスボードをさまざまな姿勢で撮った複数枚を、2 台のカメラ座標系（各 X/Y/Z 軸）から見た配置として可視化したもの。多角度のショットが最適化のデータ点を増やす。</figcaption>
</figure>

OpenCV 実装は `cv2.findChessboardCorners`（コーナー検出）→ `cv2.cornerSubPix`（サブピクセル精緻化）→ `cv2.calibrateCamera`（`mtx`＝カメラ行列, `dist`＝歪み係数, `rvecs`/`tvecs`＝各画像の姿勢を返す）という定番の流れ。3D の物体点 `objpoints`（チェスボードの既知格子座標）と 2D の画像点 `imgpoints` の対応から解く。

### 応用

3D 復元（[[multi-view-stereo]]・VR/AR）、ロボティクス（自動運転の障害物測距、ハンド・アイ校正）、拡張現実、医用画像（内視鏡・放射線）、スポーツ分析（選手追跡）。いずれも「校正済みカメラが正確な距離・サイズ・位置を与える」ことが要、という横断的な位置づけ。

## 実験結果と知見

解説記事のため定量実験はない。要点は、**カメラ校正を x = PX の一式に集約して説明し、内部／外部パラメータの分解・チェスボード校正・Zhang の手法・再投影誤差評価という標準フローを、初学者でも追える粒度で通した**こと。応用の広さ（製造・自動運転・AR・医療・スポーツ）を具体的に列挙して「なぜ校正が要るのか」を腑に落とさせる。

## 限界・批判的視点

- **入門記事で深さは浅い**: 歪みモデル（放射・接線の係数 k₁,k₂,p₁,p₂…）の数式、Zhang の手法の中身（平面ホモグラフィからの閉形式初期化＋非線形精緻化）には踏み込まない。
- **x の次元表記の揺れ**: 本文は「x は 2D 点」と書くが、図1 は同次座標の 3×1（同次画像座標）で描かれる。射影は同次座標で表すのが正確で、最後に正規化して 2D 画素を得る。
- **P と K[R|t] の関係が暗黙**: 内部 K と外部 [R|t] を分けて説明しつつ、図の P は両者を含む 3×4。初学者は K（intrinsics 単体）と P（全射影）を混同しやすい。
- **応用図はイラスト**: 応用節の図（ロボット・AR・医療・スポーツ）は出典明示のない解説用イラストで、定量的裏づけはない。
- 校正の精度を左右する実務（ボードの平面度、姿勢の多様性、画面全体のカバレッジ）は軽く触れる程度。

## 既存 wiki との接続

本記事は [[camera-calibration]] 概念の**良い入門的裏づけ**であり、既存ページに無かった**射影式 x = PX の明示**と**Zhang の手法という具体的アルゴリズム名**を補う。内部パラメータ（intrinsics）と外部パラメータ（extrinsics, [[pose-estimation]] が求める姿勢 R, t）の対比は、先に取り込んだ [[sources/2023-charuco-boards-opencv]]（ChArUco による校正・姿勢）や [[sources/2020-aruco-camera-pose]]（単一マーカー姿勢）と整合する。再投影誤差での評価は [[bundle-adjustment]] と同根（規模違い）であり、応用節の 3D 復元は [[multi-view-stereo]]・[[structure-from-motion]] の前提としての校正の位置づけを補強する。チェスボードという古典ターゲットは、ChArUco 記事で触れた「遮蔽に弱い／コーナー同定が非一意」という弱点の対象でもある。

## 用語と略称

- **x = PX**: 3D 世界点 X（同次 4×1）をカメラ行列 P（3×4）で画像点 x（同次 3×1）へ写す射影式。
- **camera matrix（カメラ行列, P）**: 内部＋外部パラメータを含む 3×4 射影行列。本 wiki の K[R|t] に相当。
- **intrinsics（内部パラメータ）**: 焦点距離・主点・スキュー・アスペクト比などカメラ固有量。
- **extrinsics（外部パラメータ）**: 回転 R・並進 t＝世界に対するカメラ姿勢（→ [[pose-estimation]]）。
- **lens distortion（レンズ歪み）**: 樽型（barrel）・糸巻き型（pincushion）など、直線を曲げる歪み。
- **Zhang's method（Zhang の手法）**: 平面チェスボードを複数姿勢で撮り、ホモグラフィから内部パラメータを閉形式で初期化し非線形最適化で精緻化する、定番のカメラ校正法（OpenCV `calibrateCamera` の基盤）。
- **reprojection error（再投影誤差）**: 推定パラメータで 3D 点を投影し直した位置と観測点とのズレ。校正の評価指標。
- **skew（スキュー）/ aspect ratio（アスペクト比）**: 画素の傾き・形と、幅高さ比を表す内部パラメータ。

## 関連ページ

- [[camera-calibration]] — 本記事の主題（カメラ校正の概念）
- [[pose-estimation]] — 外部パラメータ（R, t）を求める一対の概念
- [[bundle-adjustment]] — 再投影誤差最小化の同根の最適化
- [[multi-view-stereo]] ・ [[structure-from-motion]] — 校正を前提とする下流の 3D 復元
- [[sources/2023-charuco-boards-opencv]] ・ [[sources/2020-aruco-camera-pose]] — ChArUco／単一 ArUco による校正・姿勢推定の実装
- [[translations/2024-camera-calibration-explained]] — 全文訳
- 全体像: [[overview]]
