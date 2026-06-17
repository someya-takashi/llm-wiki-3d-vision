---
type: concept
aliases: [human pose estimation, 人体姿勢推定, 全身姿勢推定, body pose estimation, HPE]
tags: [human-pose-estimation, motion-capture, smpl, inertial-sensing, video, deep-learning]
related:
  - "[[pose-estimation]]"
  - "[[visual-odometry]]"
  - "[[optical-flow]]"
methods:
  - "[[methods/imuposer]]"
sources:
  - "[[sources/2023-imuposer]]"
updated: 2026-06-17
---

# Human Pose Estimation（人体姿勢推定）

**Human pose estimation（HPE, 人体姿勢推定）** は、**人体の関節（手足・胴・頭など）の配置＝身体の「ポーズ」を推定する**タスク。出力は 2D/3D の関節（キーポイント）座標や、関節の回転角の集合（運動学チェーン）、あるいは統計的身体モデル SMPL のパラメータ＋メッシュなど。フィットネス・リハビリ・ゲーム・AR/VR・行動認識・モーションキャプチャ（mocap）で使われる。

> **重要な区別（同名だが別概念）**: 本 wiki にはすでに [[pose-estimation]] という概念があるが、それは**カメラ（または剛体物体）の 6-DOF 姿勢＝外部パラメータ $R, t$**（世界に対してカメラがどこ・どの向きか）を指す。一方この **human pose estimation は「人体の関節配置」**を指し、対象も問題設定も異なる。英語の "pose" が両方を指すための混同に注意。両者は「回転表現」「運動学」「最適化」などの数学的道具を一部共有するが、別タスクである。

## 何を推定するか（出力の種類）

- **2D 人体姿勢**: 画像上の関節 2D 座標（例: OpenPose の 18〜25 キーポイント）。
- **3D 人体姿勢**: 関節の 3D 座標、または関節回転（運動学チェーン）。単眼からの 3D HPE（VNect 等）は奥行き不定性を学習で補う。
- **パラメトリック身体（SMPL 等）**: **SMPL（Skinned Multi-Person Linear model）** は体型＋姿勢から 6890 頂点の身体メッシュを生成する統計的人体モデル（[[methods/smpl]]、未作成）。多くの全身復元・IMU 姿勢推定が SMPL を共通の出力表現に使う（→ [[sources/2023-imuposer]]）。

関節は**運動学チェーン（kinematic chain）**で繋がり、根（骨盤）から末端（手足先・頭）へ回転を合成する。末端（エンドエフェクタ）ほど誤差が蓄積しやすい。関節回転と末端位置の相互変換が**順運動学（FK）/逆運動学（IK）**。

## どう推定するか（センシング様式で大別）

人体姿勢は「何で測るか」で系統が分かれる。本 wiki は画像・動画ベースが主軸だが、隣接して非ビジョン系もある。

- **RGB カメラ（画像・動画）**: コンピュータビジョンの中心的な HPE。単一/複数人の 2D 姿勢（OpenPose・PersonLab）、複数カメラや単眼からの 3D 姿勢（VNect）。動画では時間方向の手がかり（[[optical-flow]]）も使える。マーカー不要（markerless）。
- **深度カメラ**: Microsoft Kinect・Intel RealSense。中コストで VR/ゲーム向けの十分な精度。
- **光学式 mocap（マーカー）**: Vicon・OptiTrack。再帰反射マーカー＋高速赤外線カメラでミリ精度だが高価・固定設置。研究の**正解（ground truth）**生成に使う（[[sources/2023-imuposer]] も Vicon を正解に使用）。
- **慣性式（IMU）/ ウェアラブル**: 身体着用 IMU から姿勢を推定（カメラ不要・遮蔽や照明に強い・屋外可）。**[[methods/imuposer]]** はこの系統で、専用スーツ不要の民生デバイス（スマホ・ウォッチ・イヤホン）に踏み込んだ。
- **その他**: 電波（RF, 壁越し）、磁気、圧力、容量センシングなど。

## 代表手法

- **[[methods/imuposer]]（2023）**: スマホ・スマートウォッチ・イヤホンの**疎で異種な民生 IMU（1〜3 個）**から、欠損をマスクして双方向 LSTM で SMPL 全身姿勢を出すリアルタイム系。専用 6-IMU 系（DIP・TransPose・PIP）より精度は劣るが「持っているデバイスだけで概形を追える」点が新規（→ [[sources/2023-imuposer]]）。本概念ページの中心的な代表手法。
- 関連系譜（IMU）: SIP（最適化）→ DIP（深層, 6-IMU）→ TransPose / PIP（物理込み）。RGB 系（OpenPose・VNect）や深度系（Kinect）と合わせ、HPE はセンシング様式ごとに発展している。

## 評価指標

- **MPJPE**（Mean Per Joint Position Error, 関節位置の平均誤差[cm]）、**MPJVE**（メッシュ頂点の平均誤差[cm]）、**MPJRE**（関節回転の平均誤差[°]）、**Jitter**（運動の滑らかさ＝ジャーク）。いずれも根（骨盤）整列のうえで測ることが多い。

## カメラ系 3D Vision との接続

- **別概念の [[pose-estimation]] と対比**: カメラ/物体の外部パラメータ推定（PnP・SfM・SLAM）と人体姿勢推定は別問題。ただし回転表現（6D 連続表現・回転行列）や最適化（IK、[[bundle-adjustment]] 的な誤差最小化）の道具は共有する。
- **[[visual-odometry]] との補完**: IMU 系 HPE は身体の関節は出せても**世界中の絶対移動（global translation）**を出しにくい。論文はその補完先としてスマホの **visual odometry**（映像からの自己運動推定）を挙げる——非ビジョンとビジョンが繋がる接点。
- **mocap データ**: AMASS（[[datasets/amass]]、未作成）等の光学 mocap が、IMU 系の合成訓練データや RGB 系の正解の供給源になる。

## サブ概念・未作成（今後ページ化しうる）

[[methods/smpl]]（SMPL 身体モデル, 未作成）／[[datasets/amass]]（未作成）／[[datasets/dip-imu]]（未作成）／2D vs 3D HPE／単眼 3D HPE／IK・FK／6D 回転表現。言及が増えれば個別ページ化する。

## 関連ページ

- 別概念（混同注意）: [[pose-estimation]]（カメラ/物体の 6-DOF 外部パラメータ）
- 代表手法: [[methods/imuposer]]（IMU 全身姿勢推定）
- 接点: [[visual-odometry]]（絶対移動の補完）・[[optical-flow]]（動画の手がかり）
- 基盤・データ（未作成）: [[methods/smpl]]・[[datasets/amass]]・[[datasets/dip-imu]]
- 原典: [[sources/2023-imuposer]]
- 全体像: [[overview]]
