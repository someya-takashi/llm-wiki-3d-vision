---
type: method
aliases: [DROID-SLAM]
tags: [slam, visual-slam, bundle-adjustment, deep-learning, optical-flow, dense-ba]
concepts:
  - "[[simultaneous-localization-and-mapping]]"
related:
  - "[[structure-from-motion]]"
  - "[[methods/superglue]]"
  - "[[methods/dpvo]]"
sources:
  - "[[sources/2021-droid-slam]]"
year: 2021
updated: 2026-06-03
---

# DROID-SLAM

**DROID-SLAM**（Teed & Deng, Princeton, NeurIPS 2021）は、映像から**カメラ軌跡と密な 3D 地図を同時にリアルタイム推定する深層 SLAM システム**。核心は**微分可能な Dense Bundle Adjustment（DBA）層を組み込んだ再帰的反復更新**で、古典 SLAM の幾何最適化（[[bundle-adjustment]]）と深層学習を一体で学習する。深層 SLAM が初めて古典 SLAM の精度を明確に超えた転換点。詳細な背景・全実験・限界は要約 [[sources/2021-droid-slam]] に、全文訳（appendix 含む）は [[translations/2021-droid-slam]] にある。

## 位置づけ

[[simultaneous-localization-and-mapping]]（SLAM）の代表的な深層手法。論文は SLAM を「[[structure-from-motion]] の長期追跡特化版」と位置づける。従来の深層 SLAM（DeepV2D・BA-Net・DeepFactors）は「頑健だが古典 SLAM（ORB-SLAM3・DSO）に精度で及ばない」状態だったが、DROID-SLAM は**精度・頑健性・汎用性を同時に達成**した。著者の前作 **RAFT**（[[optical-flow]] の代表手法）の相関＋反復 GRU を土台に、更新対象をフロー→姿勢・深度へ拡張している。

## 仕組み

- **状態**: 各フレームのカメラ姿勢 G ∈ SE(3) と画素単位の逆深度 d。フレーム間の共可視性を**フレームグラフ**で表し、過去領域へ戻ると長距離辺で**ループ閉じ込み**。
- **更新演算子（ConvGRU）**: 現在の姿勢・深度が誘起する対応を RAFT 流の相関ボリュームで索引し、GRU が「修正フロー r」と「信頼度 w」を予測（姿勢・深度を直接出さない）。大域文脈で誤対応を棄却。
- **Dense Bundle Adjustment（DBA）層**: 修正対応に整合するよう、信頼度重みつき再投影誤差を最小化する Gauss-Newton 更新を解く。ヘッセ行列のブロック対角性を使い Schur 補元＋疎 Cholesky で効率化。**微分可能で学習中に逆伝播**＝学習可能なバンドル調整。**深度を画素ごと直接**最適化する（学習基底に頼る BA-Net 等と違い汎化が強い）。
- **2 スレッド SLAM**: フロントエンド（キーフレーム選択＋局所 BA・リアルタイム追跡）／バックエンド（全履歴の大域 BA＋ループ閉じ込み）。
- **マルチモダリティ**: 単眼で訓練したまま、RGB-D は深度項を足すだけ、ステレオはフレーム倍＋相対姿勢固定だけで**無改造拡張**。

学習は合成 [[datasets/tartanair]]（未作成）単眼ビデオのみ。数式・全表・付録は [[sources/2021-droid-slam]] / [[translations/2021-droid-slam]] を参照。

## 強みと弱み

**強み**: 古典・学習 SLAM を大差で上回り壊滅的失敗が激減／単眼訓練で RGB-D・ステレオに無改造汎化／合成のみ訓練で実データ（EuRoC・TUM-RGBD・ETH3D）に fine-tune なし汎化／ECCV2020 SLAM コンペ上位（COLMAP ベース）を 16 倍高速かつ高精度に上回る。

**弱み**: バックエンドが全フレーム特徴を保持しメモリ・計算が重い（長系列で 24GB GPU）／高速運動（TartanAir）ではリアルタイム不可／密 3D 形状の質は範囲外（[[multi-view-stereo]] の領分）／IMU 非対応の純視覚／訓練は合成（正解姿勢）依存。

この「密フローゆえの重さ・運動依存の減速」を、同じ Princeton VL が**疎パッチ表現**で解いたのが後継 [[methods/dpvo]]（2022, [[visual-odometry]]）で、DROID-VO（DROID-SLAM の VO モード）を精度・メモリ（約 1/3）・速度（平均 3 倍, ほぼ一定）で上回った。

## 関連ページ

- 中心概念: [[simultaneous-localization-and-mapping]] ・ [[visual-odometry]]
- 疎パッチ後継: [[methods/dpvo]]（密フローを疎パッチに置換し軽量・高速化）
- 上位・関連概念: [[structure-from-motion]] ・ [[bundle-adjustment]]
- ベースライン併用手法: [[methods/superglue]] ・ [[methods/superpoint]]（COLMAP [[methods/colmap]] と共に上位コンペ手法を構成）
- 原典: [[sources/2021-droid-slam]] ・ [[translations/2021-droid-slam]]
- データ: [[datasets/tartanair]]（訓練, 未作成）・[[datasets/euroc]]（評価, 未作成）・[[datasets/scannet]]
