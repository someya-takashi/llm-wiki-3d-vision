---
type: concept
aliases: [Optical Flow, オプティカルフロー]
tags: [optical-flow, motion, video, correspondence, dense-matching]
related:
  - "[[image-matching]]"
  - "[[video-stabilization]]"
sources:
  - "[[sources/2020-learning-video-stabilization]]"
updated: 2026-06-03
---

# Optical Flow（オプティカルフロー）

**Optical flow（オプティカルフロー）** は、**連続する 2 枚のフレームの間で、各画素がどこへ動いたかを表す画素単位（dense）の 2D 運動ベクトル場**。「動画のどこがどう動いたか」を密に記述する基本表現で、動画認識・[[video-stabilization]]（動画安定化）・[[simultaneous-localization-and-mapping]]（SLAM）・3D 復元・行動認識など、**時間方向の情報を扱う 3D/ビデオビジョンの土台**になる。

## image matching との違い（疎 vs 密、対応 vs 運動）

[[image-matching]] が「2 画像間で**選んだ点**の対応を取る（疎・任意視点差）」のに対し、オプティカルフローは「**全画素**の動きを取る（密・隣接フレーム＝小さな運動が前提）」。両者は地続きで、密対応＝フローと見なせる場面も多い（[[methods/loftr]] のような密マッチャーはフロー推定と橋渡しされる）。一般にフローは「近接フレームの滑らかな運動」を、マッチングは「大きな視点・時間差の対応」を得意とする。

## 何が難しいか

「同じ 3D 点は時間が経っても見えが変わらない（明るさ恒常性）」という仮定に基づくが、現実には次で破れる。

- **遮蔽（occlusion）**: ある画素が次フレームで隠れる／現れると対応が存在しない。
- **低テクスチャ・一様色**: 手がかりがなく動きが定まらない（開口問題, aperture problem）。
- **大きな運動・モーションブラー**: 仮定が崩れ推定が不正確に。
- **移動物体**: カメラ運動と物体運動が混ざる。

これらは下流タスクでアーティファクトを生むため、[[sources/2020-learning-video-stabilization]] のように**信頼できない領域をマスクして補完する**などの対策が要る。

## 代表的な推定手法

- **古典法**: Horn-Schunck（大域平滑化）・Lucas-Kanade（局所窓）など、明るさ恒常性＋平滑性を最適化。
- **学習ベース CNN**: **FlowNet / FlowNet2**（2015–17, 初の本格的 CNN フロー。[[sources/2020-learning-video-stabilization]] が入力に使用）。
- **RAFT**（2020, Teed & Deng）: 全画素対の 4D 相関ボリューム＋反復 GRU 更新で精度・汎化を大きく改善。**[[methods/droid-slam]]** はこの RAFT の相関＋反復更新を土台に、更新対象をフロー→カメラ姿勢・深度へ拡張した（深層 SLAM への橋渡し）。

## 3D Vision での使われ方

- **[[video-stabilization]]**: フレーム運動の解析にフローを使い、打ち消すワープ場を学ぶ（[[sources/2020-learning-video-stabilization]]）。
- **[[simultaneous-localization-and-mapping]] / [[visual-odometry]] / 3D 復元**: [[methods/droid-slam]] はフローの相関・反復更新を SLAM の中核に据える（**密フロー**）。後継の [[methods/dpvo]] は同じ相関＋反復更新を**疎なパッチのフロー**に絞り、密フローより効率・頑健性で勝ることを示した。[[methods/vggt]] の点トラックも「順不同画像版のフロー/対応」と見なせる。
- **動画認識・点トラッキング**: 動きの手がかりとして、行動認識やトラッキング（CoTracker 等）で広く使われる。

## 関連ページ

- 近縁概念: [[image-matching]]（疎な対応）・[[video-stabilization]]（主要応用）
- 関連手法: [[methods/droid-slam]]（RAFT フロー由来・密フロー）・[[methods/dpvo]]（疎パッチフローの VO）・[[methods/loftr]]（密マッチング）・[[methods/vggt]]（点トラック）
- 原典: [[sources/2020-learning-video-stabilization]]
- 全体像: [[overview]]
