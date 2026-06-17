---
type: concept
aliases: [SLAM, Visual SLAM, Simultaneous Localization and Mapping]
tags: [slam, visual-slam, camera-pose, mapping, robotics, bundle-adjustment]
related:
  - "[[structure-from-motion]]"
  - "[[image-matching]]"
  - "[[pose-estimation]]"
  - "[[camera-calibration]]"
  - "[[visual-odometry]]"
methods:
  - "[[methods/droid-slam]]"
  - "[[methods/dpvo]]"
sources:
  - "[[sources/2021-droid-slam]]"
updated: 2026-06-03
---

# Simultaneous Localization and Mapping（SLAM）

**SLAM（Simultaneous Localization and Mapping, 自己位置推定と地図構築の同時実行）** は、動くカメラやロボットが、**(1) 周囲環境の地図を作りながら、(2) その地図の中で自分がどこにいるかを同時に推定する**問題。逐次・リアルタイムに解くことが多く、自律走行・ドローン・AR/VR・ロボット操作の基盤技術。センサが画像（単眼・ステレオ・RGB-D）の場合を**視覚 SLAM（visual SLAM）**と呼ぶ。「自己位置推定（localization）」とは要するにカメラ姿勢を毎フレーム求め続けること——つまり SLAM は [[pose-estimation]]（姿勢推定）を時系列で連続実行し、それに地図構築を結合したものと整理でき、各カメラの内部パラメータは事前の [[camera-calibration]] で与えるのが前提。

## SfM との関係

SLAM は **[[structure-from-motion]]（SfM）の特別な形**——「長期軌跡を正確に追跡する」ことに焦点を当てたもの（[[sources/2021-droid-slam]] 冒頭の定義）。両者ともカメラ姿勢と 3D 構造を対応点から推定するが、力点が違う。

| | [[structure-from-motion]] | SLAM |
|---|---|---|
| 入力 | 順不同の画像集合 | 時系列の映像ストリーム |
| 処理 | オフライン・一括 | 逐次・リアルタイム |
| 目的 | 高精度な疎再構成 | 自己位置追跡＋地図、低ドリフト |
| 典型例 | COLMAP（[[methods/colmap]]） | ORB-SLAM3, DSO, [[methods/droid-slam]] |

共通の数学的核は **[[bundle-adjustment]]（バンドル調整, 再投影誤差を最小化して全カメラ姿勢と 3D 点を一括最適化）**。

## 設計の 2 系統

- **間接法（indirect / feature-based）**: 画像から特徴点を検出・記述・マッチングし、**再投影誤差**を最適化する。[[image-matching]] の技術（front-end [[methods/superpoint]] / matcher [[methods/superglue]]）がここに対応。代表: ORB-SLAM 系。
- **直接法（direct）**: 特徴点を介さず、画素の明るさ（**測光誤差, photometric error**）を直接最適化する。線や強度変化など多くの情報を使えるが、最適化が難しく幾何歪み（ローリングシャッター等）に弱い。代表: LSD-SLAM, DSO。

関連語: **[[visual-odometry]]（VO, ビジュアルオドメトリ）** は SLAM のうち軌跡追跡だけに絞った部分問題（大域地図最適化やループ閉じ込みを含まない）で、SLAM の**フロントエンド**にあたる。**ループ閉じ込み（loop closure）** は、過去に通った場所へ戻ったことを検出して累積ドリフトを補正する仕組みで、VO にはこれがないためドリフトが蓄積する（VO に loop closure＋大域整合を足したものが SLAM）。

## 深層 SLAM と代表手法

長く古典手法（ORB-SLAM3, DSO）が**精度で支配**してきたが、特徴トラック喪失・最適化発散・ドリフト蓄積などで**壊滅的に失敗**する弱さがあった。深層学習でこれを補おうとする流れ（DeepV2D, BA-Net, DeepFactors）は頑健だが精度で古典に及ばなかった。

- **[[methods/droid-slam]]（2021）** が転換点。**微分可能な Dense Bundle Adjustment 層**を再帰更新に組み込み、古典の幾何最適化と深層学習を一体で学習。古典・学習双方を大差で上回り、単眼訓練のままステレオ/RGB-D に汎化。本概念ページの中心的な代表手法。
- **[[methods/dpvo]]（2022）** は同系統の VO 特化版。DROID-SLAM の**密フローを疎パッチ**に置き換え、微分可能 sparse BA で DROID-VO を精度・メモリ（約 1/3）・速度（平均 3 倍）で上回った（→ [[visual-odometry]]）。

近年は NeRF / 3D Gaussian Splatting と SLAM を統合し、追跡しながら写実的な地図を作る方向（neural/Gaussian SLAM）も活発。

## 評価

軌跡の正確さを **ATE（Absolute Trajectory Error, 絶対軌跡誤差[m]）** で測るのが標準。密な 3D 形状の質の評価は [[multi-view-stereo]] の領分とされ、SLAM の標準評価には含めないことが多い（SLAM はどの点を復元するか選べるため直接比較が難しい）。代表ベンチマーク: EuRoC（[[datasets/euroc]] 未作成, MAV 映像）、TUM-RGBD（屋内手持ち）、TartanAir（[[datasets/tartanair]] 未作成, 合成・難）、ETH3D-SLAM、[[datasets/scannet]]。

## 関連ページ

- 上位・関連概念: [[structure-from-motion]] ・ [[bundle-adjustment]]・[[image-matching]]（間接法の対応段）・[[multi-view-stereo]]（密化）・[[visual-odometry]]（フロントエンド＝ループ閉じ込み無し版）
- 代表手法: [[methods/droid-slam]]（深層 SLAM）・[[methods/dpvo]]（疎パッチ深層 VO）。間接法 SLAM の対応段に [[methods/superpoint]] / [[methods/superglue]]
- 原典: [[sources/2021-droid-slam]]
- 全体像: [[overview]]
