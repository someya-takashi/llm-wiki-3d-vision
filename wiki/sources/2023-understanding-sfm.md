---
type: source
source_path: raw/articles/Understanding Structure From Motion Algorithms.md
source_kind: blog
title: "Understanding Structure From Motion Algorithms"
authors: [Teresa Lobo]
year: 2023
venue: Medium (Sngular)
ingested: 2026-06-03
tags: [structure-from-motion, sfm, 3d-reconstruction, epipolar-geometry, bundle-adjustment, introductory]
translation: "[[translations/2023-understanding-sfm]]"
---

# Understanding Structure From Motion Algorithms（SfM アルゴリズム入門）

> 原典: [[translations/2023-understanding-sfm]] ・ `raw/articles/Understanding Structure From Motion Algorithms.md`（Medium, 2023-12-18）
> 著者・媒体: Teresa Lobo（Sngular）・Medium ブログ記事

## 一言まとめ

**Structure from Motion（SfM, 複数視点の 2D 画像群からカメラ姿勢と 3D 構造を同時に復元する技術）の標準パイプライン**を、数式を最小限にして 5 段階（特徴抽出 → 特徴マッチング → 3D 復元 → バンドル調整 → メッシュ化）で平易に解説した**入門ブログ記事**。本 wiki では、これまで多くの手法が「下流応用」として参照してきた [[structure-from-motion]] 概念ページの土台として取り込む。

## 背景と問題意識

2D 画像から 3D を復元するのは本質的に難しい。**画像形成（3D 世界 → 2D 画像）は情報を落とす不可逆な過程**だからである（奥行きが失われる）。1 枚の写真からは元の 3D は一意に決まらない。

SfM の鍵となる発想は「**複数視点の対応点を使えば 3D を解ける**」こと。同じ 3D 点を 2 つ以上の視点で観測し、その像の対応が分かれば、**三角測量（triangulation, 各カメラから対象点へ伸ばした視線の交点として 3D 位置を求める）**で点を復元できる。ただし前提として**各カメラの較正と位置（＝射影行列 projection matrix, 3D 点を 2D 画像座標へ写す 3×4 行列）**が要る。SfM の巧妙さは、**対応点だけから射影行列（カメラ姿勢）と 3D 点を同時に推定する**点にある。

> なぜこの記事を取り込むか: SfM は [[image-matching]] の真の「出口」であり、本 wiki の front-end（[[methods/superpoint]] / [[methods/aliked]]）も matcher（[[methods/superglue]] / [[methods/lightglue]] / [[methods/loftr]]）も、最終的にこの SfM パイプラインへ対応点を供給するために存在する。データセット [[datasets/megadepth]] の正解姿勢・深度も COLMAP という SfM ツールで作られている。

## 提案手法 / 主張

記事は SfM の標準 5 段パイプラインを順に説明する（初学者向けに各段を補足）。

1. **特徴抽出（feature extraction）**: 各画像で目印になるキーポイント（コーナーや SIFT 点、最低 8 個）を検出。→ まさに [[image-matching]] の検出段。
2. **特徴マッチング（feature matching）**: 各キーポイントを別視点の同じ点に対応づける。→ [[image-matching]] のマッチング段（記事はテンプレートマッチング/オプティカルフローを挙げるが、現代は [[methods/superglue]] / [[methods/lightglue]] 等の学習マッチャーが主流）。
3. **3D 復元（3D reconstruction）**: 2 視点の対応点から**エピポーラ幾何（epipolar geometry）**を計算。これを代数的に表すのが**基礎行列（fundamental matrix, 一方の画像の点に対応する他方の画像上の直線＝エピポーラ線を与える 3×3 行列）**で、分解すると両立する射影行列の対（＝2 台のカメラの相対姿勢）が得られる。その姿勢を使って三角測量で 3D 点を出す。測定ノイズで視線は厳密には交わらないので、適切な誤差を最小化する点を選ぶ。
4. **バンドル調整（bundle adjustment, BA）**: 得られた全カメラ姿勢と全 3D 点を**一括で精緻化**する反復非線形最適化。**再投影誤差（reprojection error, 推定 3D 点を各画像へ投影し直した位置と、実際に観測された画像点とのズレ）の二乗和**を最小化する。最尤推定に相当し、外れ値（再投影誤差が大きすぎる点）の除去にも使う。
5. **メッシュ化・テクスチャリング（任意）**: 疎な点群からメッシュを張りテクスチャを貼る（密化は [[multi-view-stereo]] が担う）。

<figure>

![](../../raw/assets/2023-understanding-sfm/fig4.png)

<figcaption>図4（再掲）: エピポーラ幾何の設定。3D 点 P、2 つのカメラ中心、各画像平面の対応点 x₁/x₂、エピポール e₁/e₂、ベースライン（2 カメラ中心を結ぶ線）。この幾何が基礎行列に符号化される。</figcaption>
</figure>

実用ツールとして **COLMAP**（[[methods/colmap]]、未作成）と **OpenSfM** を挙げ、著者自身がオフィスのソファを 3D 復元した例（図5）を示す。

## 実験結果と知見

入門記事のため定量評価はない。示されるのは**定性的な可視化**のみ:
- 図1: SfM 出力（点群＋赤点＝復元されたカメラ位置）。
- 図2/3: 2 視点間の特徴抽出と特徴マッチングの例。
- 図5: OpenSfM によるオレンジソファの 3D 復元結果。

得られる主な教訓は「**SfM ＝対応点から姿勢と構造を同時に解き、最後にバンドル調整で全体を磨く**」という骨格を掴むこと。

## 限界・批判的視点

- **入門記事であり浅い**: 基礎行列・三角測量・BA の数式や実装の詳細は踏み込まない（記事自身が外部 PDF/講義ノートへ誘導）。厳密な理論は原典の参考文献に委ねる。
- **古典 SfM が中心**: 特徴マッチングに「テンプレートマッチング/オプティカルフロー」を挙げるが、現代の主流は学習ベース（[[methods/superglue]] / [[methods/lightglue]] / 検出器フリーの [[methods/loftr]]）。本 wiki 側で補う必要がある。
- **深層 SfM は展望のみ**: 結論で Gaussian splatting や Oxford/Meta の論文（arxiv 2312.04563 ≒ 学習ベース SfM）に触れるが、解説はしない。
- 商用ブログ（Sngular）の宣伝的文脈を含む（本翻訳では購読・SNS・関連記事プロモは除外済み）。

## 用語と略称

- **SfM** = Structure-from-Motion（複数視点画像からカメラ姿勢と 3D 構造を同時推定）→ [[structure-from-motion]]
- **projection matrix（射影行列）** = 3D 点を 2D 画像座標へ写す 3×4 行列。カメラの較正＋姿勢を表す
- **triangulation（三角測量）** = 複数視点の視線の交点として 3D 点を求める
- **epipolar geometry（エピポーラ幾何）** = 2 カメラ・3D 点・その投影の間の幾何関係
- **fundamental matrix（基礎行列）** = 対応点を結ぶエピポーラ線を与える 3×3 行列。分解で相対姿勢が出る
- **bundle adjustment（BA, バンドル調整）** = 再投影誤差を最小化して全姿勢・全 3D 点を一括精緻化する非線形最適化
- **reprojection error（再投影誤差）** = 推定 3D 点を画像へ再投影した位置と観測点とのズレ
- **MVS** = Multi-View Stereo（疎点群を密に復元）→ [[multi-view-stereo]]
- **COLMAP / OpenSfM** = 代表的な SfM 実装（[[methods/colmap]]）

## 関連ページ

- 中心概念: [[structure-from-motion]]（本記事を土台に作成）
- 入力を供給する段: [[image-matching]]（front-end [[methods/superpoint]] / [[methods/aliked]]、matcher [[methods/superglue]] / [[methods/lightglue]] / [[methods/loftr]]）
- 関連概念: [[multi-view-stereo]]（密化）
- 代表ツール: [[methods/colmap]]（未作成）
- 関連データ: [[datasets/megadepth]]（COLMAP SfM で構築）
- 全体像: [[overview]]
