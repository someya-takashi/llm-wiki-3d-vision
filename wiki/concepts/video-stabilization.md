---
type: concept
aliases: [Video Stabilization, 動画安定化]
tags: [video-stabilization, video, warp-field, optical-flow, motion]
related:
  - "[[optical-flow]]"
  - "[[structure-from-motion]]"
sources:
  - "[[sources/2020-learning-video-stabilization]]"
updated: 2026-06-03
---

# Video Stabilization（動画安定化）

**Video stabilization（動画安定化）** は、**手ぶれなどの不要なカメラ運動を取り除き、滑らかで見やすい動画に作り直すタスク**。アマチュア撮影からプロ用途まで需要が広く、本 wiki の「video（動画）」軸の代表的な問題。基本は **①フレームの運動を理解 → ②その運動を打ち消すようフレームをワープ（変形）** の 2 段で行う。

## 設計の系統

### 1. 物理／幾何ベース（最適化）

特徴点を追跡（[[image-matching]] の技術）してカメラ経路を推定し、それを平滑化してから各フレームをワープする。運動モデルの柔軟さで差が出る。

- **2D 変換**: フル画面ホモグラフィ（Grundmann の L1 最適経路 等）やグリッドワープ（Liu ら）。単純で速いが、視差（parallax）やローリングシャッターのような複雑効果に弱く、せん断・局所歪みが出やすい。
- **3D ベース**: 特徴点の 3D 位置とカメラ軌跡を [[structure-from-motion]] 的に復元して平滑化（Liu ら）。表現力は高いが、モーションブラー・遮蔽下では特徴追跡・3D 復元が破綻しやすい。
- **オプティカルフローベース**: [[optical-flow]] で画素レベルの運動を解析し、画素単位のワープ場で柔軟に補償（SteadyFlow, Yu & Ramamoorthi）。複雑効果に強いが、**動画ごとに最適化を回す必要があり遅い**。

### 2. 深層学習ベース

- **カラー画像 end-to-end**: DeepStab 等でカラーフレームから直接ワープを学ぶ（Wang ら, Xu ら）。だが空間変換の問題をカラー画像から解くのは難しく、学習データも少なく汎化に苦しんだ。
- **オプティカルフロー入力（[[sources/2020-learning-video-stabilization]], 2020）**: タスクを「[[optical-flow]] 計算 → その運動場を平滑化するネット」に分割。事前学習で**どんな動画にも汎化**でき、最適化ベースより約 3 倍速く、画質・安定性も上回る。本概念ページの中心的な代表手法。オプティカルフローの弱点（移動物体・遮蔽・低テクスチャ）を**マスク＋PCA Flow 補完**で頑健化し、**周波数領域損失**で滑らかなワープ場を学ぶのが要点。

## 評価のしかた

正解の「理想的に安定した動画」は一意でないため、出力の性質で測る。代表指標（Liu ら[10] / NUS データセット）:

- **stability（安定性）**: どれだけ揺れが消えたか。
- **cropping（切り抜き率）**: ワープ・切り抜きでフレームをどれだけ保てたか（大きいほど良い）。
- **distortion（歪み）**: 物体の元の形をどれだけ保てたか（異方性スケーリングの少なさ）。

ベンチマークは NUS・DeepStab（動画安定化専用、いずれも本文言及）など。

## 関連ページ

- 入力モダリティ: [[optical-flow]]（フレーム運動の解析）
- 従来手法が使う技術: [[image-matching]]（特徴追跡）・[[structure-from-motion]]（3D 経路復元）
- 原典・代表手法: [[sources/2020-learning-video-stabilization]]
- 全体像: [[overview]]
