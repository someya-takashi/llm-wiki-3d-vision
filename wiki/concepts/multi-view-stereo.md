---
type: concept
aliases: [MVS, Multi-View Stereo, Multi-view Stereo]
tags: [multi-view-stereo, 3d-reconstruction, depth, dense-reconstruction, point-cloud]
related:
  - "[[structure-from-motion]]"
  - "[[image-matching]]"
  - "[[camera-calibration]]"
methods:
  - "[[methods/vggt]]"
  - "[[methods/colmap]]"
sources:
  - "[[sources/2025-vggt]]"
updated: 2026-06-03
---

# Multi-View Stereo（MVS）

**Multi-View Stereo（MVS, 多視点ステレオ）** は、**複数の重なり合う画像からシーンの幾何を「密に（dense）」復元する**問題。典型的には**カメラパラメータが既知**（内部パラメータは事前の [[camera-calibration]]、姿勢は [[structure-from-motion]] / [[pose-estimation]] で推定）であることを前提とし、各画素の深度や 3D 点を求めて密な点群・メッシュを作る。SfM が出す**疎な**点群を、MVS が**密な**形状へと肉付けする——両者は 3D 復元パイプラインの前後段をなす。

## SfM との関係（パイプライン上の位置）

典型的な古典的 3D 復元の流れ:

1. **[[structure-from-motion]]（SfM）**: 画像群から**カメラ姿勢＋疎な 3D 点**を推定（[[image-matching]] で対応点 → 三角測量 → [[bundle-adjustment]]）。
2. **Multi-View Stereo（MVS）**: SfM が出した既知カメラの下で、**各画素の深度を密に推定**し、密な点群／メッシュを復元。
3. （任意）メッシュ化・テクスチャリングで仕上げ。

事実上の標準実装 **COLMAP**（[[methods/colmap]]、未作成）は SfM と MVS の両方を提供し、[[datasets/megadepth]] の密な深度もこの COLMAP MVS で作られている。

## 復元の考え方

MVS の中心は「ある画素の正しい深度は、他視点に投影したとき**測光的に整合する（見えが一致する）**はず」という手がかり。代表的な戦略:

- **深度仮説のスコアリング（plane-sweep / cost volume）**: 各画素について複数の深度候補を立て、他視点へ投影した見えの一致度（コスト）を評価して最良の深度を選ぶ。深層 MVS（MVSNet 系）はこのコストボリュームをニューラルネットで処理する。
- **PatchMatch 系**: 近傍から深度・法線を伝播させて反復改善する。
- **学習ベース MVS**（MVSNet, GeoMVSNet 等）: 既知カメラでコストボリュームを構築し CNN で密深度を回帰。

評価は DTU・ETH3D・Tanks and Temples（[[datasets/tanks-and-temples]]、未作成）などで、**Accuracy（予測→正解の距離）/ Completeness（正解→予測の距離）/ Overall（Chamfer 距離）** で測ることが多い。

## 学習ベース・カメラ不要化の流れ

近年は「カメラパラメータすら要らない」方向が台頭。

- **DUSt3R / MASt3R**（[[methods/dust3r]]、未作成）: カメラ既知を前提とせず、画像対から整列した**密な点マップ**を直接ニューラルネットで出す（MVS に似るがカメラ不要）。
- **[[methods/vggt]]（2025）**: 多視点・多タスクの feed-forward Transformer。**正解カメラ無し**で多視点深度・点マップを 1 発推定し、DTU/ETH3D で DUSt3R を大きく上回り、既知カメラ MVS にも匹敵。本概念ページの新しい代表手法。

## 関連ページ

- 上流: [[structure-from-motion]]（疎な姿勢・点群を供給）／その入口 [[image-matching]]
- 逐次版の文脈: [[simultaneous-localization-and-mapping]]（SLAM では密復元は MVS の領分として別扱いが多い）
- 代表手法: [[methods/vggt]]（feed-forward）・[[methods/colmap]]（古典 MVS）・[[methods/dust3r]]（未作成, カメラ不要）
- 関連データ: [[datasets/megadepth]]（COLMAP MVS の深度）・[[datasets/tanks-and-temples]]（未作成）
- 原典: [[sources/2025-vggt]]
- 全体像: [[overview]]
