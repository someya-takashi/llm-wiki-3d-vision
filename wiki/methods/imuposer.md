---
type: method
aliases: [IMUPoser]
tags: [human-pose-estimation, inertial-sensing, imu, smpl, wearable, deep-learning]
concepts:
  - "[[human-pose-estimation]]"
related:
  - "[[visual-odometry]]"
sources:
  - "[[sources/2023-imuposer]]"
year: 2023
updated: 2026-06-17
---

# IMUPoser

**IMUPoser**（Mollyn ら, Carnegie Mellon University, CHI 2023）は、**スマホ・スマートウォッチ・イヤホンに既に入っている IMU（慣性計測ユニット）だけ**で、リアルタイムに全身姿勢（[[human-pose-estimation]]）を推定する深層手法。専用 mocap スーツを買わせず、**1〜3 個の疎で異種・低品質・位置が流動的な民生センサ**から、欠損をマスクして双方向 LSTM で SMPL 全身姿勢を出す。背景・全実験・限界は要約 [[sources/2023-imuposer]] に、全文訳は [[translations/2023-imuposer]] にある。

> 注: 本手法はカメラでなく**慣性センサ**ベースで、本 wiki が主に扱う画像/動画系とはセンシング様式が異なる隣接領域。出力の「pose」は**人体の関節配置**であり、カメラ姿勢の [[pose-estimation]] とは別概念。

## 位置づけ

[[human-pose-estimation]]（人体姿勢推定）の IMU 系代表手法。先行の疎 IMU 姿勢推定（SIP・DIP・TransPose・PIP）は **6〜17 個の専用 IMU を既知・固定位置に同質に**着ける前提だったのに対し、IMUPoser は**ユーザーが既に所有する民生デバイスのみ・1〜3 個・位置が流動的**という現実的だが過酷な条件に踏み込んだ初の研究。「持っているデバイスだけで全身の概形を追える」ことを示した。

## 仕組み

- **入力（IMU マスキング）**: 各 IMU の加速度（3）＋姿勢（3×3 回転行列）を大域座標系で。5 つのあり得る位置（左右手首・左右前ポケット・頭頂）×6 = **サイズ 60 の固定長ベクトル**。**欠けたデバイスは 0 マスク**。root 相対の正規化はしない（位置が流動的なため）。
- **ネットワーク**: 線形層 → 512 次元埋め込み → **2 層双方向 LSTM（hidden 512）** → 線形層で **144 個の SMPL 姿勢パラメータ**（24 関節 ×6D 回転表現）。trans former より LSTM の方が滑らかで良好。10.7M パラメータ。出力は SMPL（[[methods/smpl]]、未作成）の身体メッシュ 6890 頂点。
- **後処理（IK 精緻化）**: LSTM 出力が IMU の絶対姿勢を尊重しきれないため、計測関節について**逆運動学（inverse kinematics）**で肘・肩・頭・腰の骨姿勢を MSE 最適化（各フレーム 10 反復）。

<figure>

![](../../raw/assets/2023-imuposer/SystemArchitecture.png)

<figcaption>図（[[sources/2023-imuposer]] 図4 より）: 参照写真 → アクティブデバイス追跡 → IMU マスキング層（存在=加速度/姿勢、不在=0）→ 双方向 LSTM → SMPL 姿勢 θ。</figcaption>
</figure>

- **訓練データの合成**: mocap アーカイブ **AMASS**（[[datasets/amass]]、未作成, 約 63 時間）の SMPL メッシュ頂点に**仮想 IMU を取り付け**、隣接フレームから合成加速度・姿勢を生成（TransPose/DIP の手順）。24 のデバイス位置組み合わせぶん作りマスク統合 → 1.348 億インスタンス。
- **校正**: 民生機は共通の大域座標系を持たないため、起動時に **T ポーズ**（全関節回転が単位の既知テンプレート）でデバイス↔骨のオフセットを校正。
- **アクティブデバイス追跡**: どのデバイスが身体のどこにあるかを別ソフトで推定（画面 ON＋動き=手持ち、近接センサ=ポケット、UWB 距離で左右）。イヤホン/ウォッチ 100%、スマホ 90.8%。

## 強みと弱み

**強み**: 専用機材ゼロ・1 台からでも自然で滑らかな全身姿勢。デバイスが増えるほど精度向上（MPJVE 1台16.27→2台13.9→3台11.1cm）。6-IMU の DIP より MPJVE 3.2cm 悪いだけで Jitter（滑らかさ）は同等。リアルタイム（推論 26.8ms、25FPS 上限）。脚は連動するため片脚 IMU でも両脚をよく当てる。

**弱み**: ローファイ近似——計測点と無相関に動く手足は**平均姿勢に回帰**。**大域並進（global root translation）を出さない**（TransPose/PIP と違う。将来はスマホの [[visual-odometry]] 等で補完を展望）。Apple 同質エコシステム依存。アクティブデバイス追跡は PoC でヒューリスティック頼み。合成 AMASS 訓練＋起動時 T ポーズ校正が必要。VR アバター等の高忠実用途には不向き。

## DIP-IMU での比較（要点）

**表**: DIP-IMU データセットでの主要比較（詳細は [[sources/2023-imuposer]]）

| システム | IMU 数 | MPJVE (cm) | Jitter |
|---|---|---|---|
| DIP (online) | 6 | 8.9 | 30.13 |
| TransPose | 6 | 7.1 | 1.4 |
| PIP | 6 | 5.9 | 0.24 |
| **IMUPoser** | **1–3** | **12.1** | **1.9** |

## 関連ページ

- 中心概念: [[human-pose-estimation]]（属する上位概念）
- 別概念（混同注意）: [[pose-estimation]]（カメラ/物体の 6-DOF 姿勢）
- 接点: [[visual-odometry]]（大域並進の補完先）
- 基盤・データ（未作成）: [[methods/smpl]]・[[datasets/amass]]・[[datasets/dip-imu]]
- 原典: [[sources/2023-imuposer]] ・ [[translations/2023-imuposer]]
- 全体像: [[overview]]
