---
type: concept
aliases: [VO, Visual Odometry, ビジュアルオドメトリ, 視覚オドメトリ]
tags: [visual-odometry, slam, camera-pose, ego-motion, robotics, bundle-adjustment]
related:
  - "[[simultaneous-localization-and-mapping]]"
  - "[[bundle-adjustment]]"
  - "[[pose-estimation]]"
  - "[[optical-flow]]"
  - "[[structure-from-motion]]"
methods:
  - "[[methods/dpvo]]"
  - "[[methods/droid-slam]]"
sources:
  - "[[sources/2022-dpvo]]"
updated: 2026-06-17
---

# Visual Odometry（VO, ビジュアルオドメトリ）

**Visual Odometry（VO, ビジュアルオドメトリ）** は、**映像（カメラ）からカメラ自身の運動＝自己運動（ego-motion, 位置・姿勢の変化）を逐次的に推定する**タスク。車輪の回転数から移動量を測る古典的な「オドメトリ」を、画像で行う版にあたる。出力は各フレームでのカメラの 6 自由度（6-DOF, 並進 3＋回転 3）姿勢で、ロボット・ドローン・AR/VR・自動運転の自己位置追跡の基盤になる。入力が単眼動画のみの場合を**単眼 VO**、ステレオ・IMU を併用する場合をステレオ VO・**VIO（Visual-Inertial Odometry, 視覚慣性オドメトリ）**と呼ぶ。

## SLAM との関係（VO はフロントエンド、SLAM は大域整合まで）

VO と [[simultaneous-localization-and-mapping]]（SLAM）は紛らわしいが、役割で区別できる（[[sources/2022-dpvo]] の整理）。

- **VO**: フレームを逐次追跡し、直近の局所的なウィンドウで姿勢・構造を最適化する。**ループ閉じ込み（loop closure, 既訪領域を再認識して累積誤差を補正する仕組み）を持たない**ため、長距離では**ドリフト（drift, 誤差の蓄積）**が避けられない。
- **SLAM**: VO に加えて、大域地図の保持・ループ閉じ込み・再位置推定（relocalization）・大域バンドル調整を行い、ドリフトを補正して一貫した地図を保つ。

論文の言葉では「**VO はループ閉じ込みを無効にした SLAM の部分問題**」であり、逆に「**SLAM は VO フロントエンドを含む**」。つまり VO は SLAM の心臓部（逐次追跡）で、SLAM はそこに大域整合の仕組みを足したもの。[[structure-from-motion]]（SfM）とも地続きで、SLAM/VO は「SfM の長期・逐次追跡特化版」と整理される（[[methods/droid-slam]] の定義）。

## どう解くか — 古典から深層へ

VO は「視覚計測を最もよく説明するシーンの 3D モデルを解く最適化問題」として定式化されることが多い。現代の定式化は、ガウスノイズ下の**ファクターグラフ（factor graph）上の MAP（最大事後確率）推定**＝非線形最小二乗問題で、これは [[bundle-adjustment]]（再投影誤差最小化）に帰着する（Ceres・g2o・GTSAM 等のソルバ）。

設計は大きく 2 系統（[[simultaneous-localization-and-mapping]] と共通）。

- **間接法（indirect / feature-based）**: キーポイントを検出・マッチングし、**再投影誤差**を最小化（ORB-SLAM 系）。→ [[image-matching]]。
- **直接法（direct）**: 画素強度を直接合わせる**測光誤差**を最適化（DSO・SVO・LSD-SLAM）。
- その中間に、DSO のような**パッチベース**（小さな画像片の再投影で目的関数を作る）がある。

**深層 VO** はこれらに学習を持ち込む。TartanVO・DROID-VO を経て、現在は「**運動更新 ⇄ 微分可能バンドル調整の反復**」を end-to-end 学習する設計が主流。

## 代表手法

- **[[methods/droid-slam]]（2021）の VO モード（DROID-VO）**: フレーム間の**密なオプティカルフロー**（[[optical-flow]]）を予測し、微分可能 Dense BA で姿勢・深度を最適化。高精度だが密フローは重い（メモリ・速度）。
- **[[methods/dpvo]]（2022）**: 密フローを捨て**疎なパッチ**の対応だけを追跡する再帰ネット＋微分可能 sparse BA。DROID-VO を精度・メモリ（約 1/3）・速度（平均 3 倍）で上回り、「密フロー必須」の通説を覆した。本概念ページの中心的な代表手法（→ [[sources/2022-dpvo]]）。

両者とも、源流は相関＋反復更新の **RAFT**（[[optical-flow]] の代表手法、同じ Teed & Deng）。

## 評価

軌跡の正確さを **ATE（Absolute Trajectory Error, 絶対軌跡誤差[m]）** で測るのが標準（相似変換で整列してスケール・SE(3) のゲージ自由度を吸収）。単眼 VO は絶対スケールが不定なため、スケール込みの整列が要る。代表ベンチマーク: TartanAir（[[datasets/tartanair]] 未作成, 合成）、EuRoC（[[datasets/euroc]] 未作成, MAV）、TUM-RGBD、ICL-NUIM。

## サブ概念（今後ページ化しうる）

VIO（視覚慣性）／直接法 vs 間接法／ドリフトとループ閉じ込み／factor graph 最適化／ATE 評価。言及が増えれば個別ページ化する。

## 関連ページ

- 上位・隣接: [[simultaneous-localization-and-mapping]]（VO＋大域整合）・[[structure-from-motion]]（順不同・オフライン版）
- 共通核: [[bundle-adjustment]]（再投影誤差最小化）
- 入力・土台: [[optical-flow]]（運動の手がかり）・[[image-matching]]（間接法の対応）・[[pose-estimation]]（姿勢推定）
- 代表手法: [[methods/dpvo]]（疎パッチ深層 VO）・[[methods/droid-slam]]（密フロー深層 SLAM/VO）
- 原典: [[sources/2022-dpvo]]
- 全体像: [[overview]]
