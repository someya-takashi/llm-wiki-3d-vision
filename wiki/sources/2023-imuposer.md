---
type: source
source_path: raw/articles/IMUPoser_ Full-Body Pose Estimation using IMUs in Phones, Watches, and Earbuds.md
source_kind: article
title: "IMUPoser: Full-Body Pose Estimation using IMUs in Phones, Watches, and Earbuds"
authors: [Vimal Mollyn, Riku Arakawa, Mayank Goel, Chris Harrison, Karan Ahuja]
year: 2023
venue: CHI 2023 (arXiv:2304.12518)
ingested: 2026-06-17
tags: [human-pose-estimation, inertial-sensing, imu, smpl, motion-capture, wearable]
translation: "[[translations/2023-imuposer]]"
---

# IMUPoser: スマホ・ウォッチ・イヤホンの IMU を使った全身姿勢推定

> 原典: [[translations/2023-imuposer]] ・ `raw/articles/IMUPoser_ Full-Body Pose Estimation using IMUs in Phones, Watches, and Earbuds.md`（ar5iv: arXiv:2304.12518）
> 著者・年・会議: Vimal Mollyn・Riku Arakawa・Mayank Goel・Chris Harrison・Karan Ahuja（Carnegie Mellon University）・CHI 2023。コード: https://github.com/FIGLAB/IMUPoser

> **位置づけの注記**: 本論文は**カメラではなく IMU（慣性センサ）**から人体の全身姿勢を推定する研究で、本 wiki が主に扱う「2D 画像・動画からの 3D 復元」とはセンシング様式が異なる。ただし扱うタスクは [[human-pose-estimation]]（人体姿勢推定）で、RGB ベースの 2D/3D 人体姿勢推定（OpenPose・VNect 等）や SMPL ボディモデル・モーションキャプチャと地続きであり、隣接領域として取り込む。なお本論文の「pose」は**人体の関節配置**であり、本 wiki の [[pose-estimation]]（カメラ/物体の 6-DOF 外部パラメータ）とは**別概念**である点に注意。

## 一言まとめ

**スマホ・スマートウォッチ・イヤホンに既に入っている IMU だけ**で、リアルタイムに全身姿勢（[[human-pose-estimation]]）を推定する研究。専用スーツ不要で、**1〜3 個の疎で異種・低品質な民生センサ**から、欠損をマスクして双方向 LSTM で SMPL 姿勢を出す。精度は専用 6-IMU 系に劣る（MPJVE 12.1cm）が、「自然で滑らかな姿勢の概形」を 1 台からでも得られることを示した。

## 背景と問題意識

全身モーションキャプチャ（mocap）は映画・VR で使われるが、消費者は専用スーツやセンサ設置を望まない。一方、多くの人が**スマホ・スマートウォッチ・イヤホン**を常時携帯しており、これらには **IMU（inertial measurement unit, 慣性計測ユニット＝加速度計＋ジャイロ。加速度と角速度/姿勢を測る）** が入っている。先行の疎 IMU 姿勢推定（SIP・DIP・TransPose・PIP）は **6〜17 個の専用 IMU（XSens 等、約 4000 ドル）**を**既知・固定位置に同質**に着ける前提だった。IMUPoser はこれを崩す——

- **センサが疎（1〜3 個）かつ位置が流動的**: 電話を左ポケット→右手に持ち替える、イヤホンを着け外す等で、計測点の数と場所が刻々変わる。モデルは**任意の部分集合を受け取り、減っても穏やかに劣化**せねばならない。
- **民生 IMU はノイズが多く異種**: 機種ごとにノイズ・フレームレートが違い、共通の大域座標系も与えられない。

数百の自由度を持つ人体を高々 3 点から推定するので、出力は本質的に「ローファイ（low-fi）な近似」。だが健康・ウェルネス（カロリー推定、リハ進捗、運動フォーム/回数）には十分価値がある、という立て付け。

<figure>

![](../../raw/assets/2023-imuposer/hero_wide.png)

<figcaption>図1（[[translations/2023-imuposer]] 図2 再掲）: 持っているデバイスが何であれ全身姿勢を推定。3 デバイス（ウォッチ+電話+イヤホン）→2→1 とセンサが減るほど推定の根拠が薄れる。緑=ウォッチ(L/H)、青=電話(R/P)、黄=イヤホン。</figcaption>
</figure>

## 提案手法

### モデル: IMU マスキング → 双方向 LSTM → SMPL

- **入力**: 各 IMU の**加速度（3）＋姿勢（3×3 回転行列）**を大域座標系で。5 つのあり得る位置（左右手首・左右前ポケット・頭頂）×6 = **サイズ 60 の固定長ベクトル**。**欠けたデバイスは 0 マスク**（root 相対正規化はしない＝位置が流動的なため）。
- **ネット**: 線形層で 512 次元埋め込み → **2 層双方向 LSTM（hidden 512）** → 線形層で **144 個の SMPL 姿勢パラメータ**（24 関節 ×6D 回転表現）を出力。trans former は試したが LSTM の方が滑らかで良かった。10.7M パラメータ。
- **SMPL**: 統計的人体モデル（[[methods/smpl]]、未作成）。姿勢パラメータから 6890 頂点の身体メッシュを生成。訓練では順運動学で関節位置も計算して MSE 監督。

<figure>

![](../../raw/assets/2023-imuposer/SystemArchitecture.png)

<figcaption>図2（[[translations/2023-imuposer]] 図4 再掲）: リアルタイム構成。参照写真 → アクティブデバイス追跡 → IMU マスキング層（存在=加速度/姿勢ベクトル、不在=0）→ 双方向 LSTM → SMPL 姿勢 θ。</figcaption>
</figure>

### 合成データで訓練

実 IMU は集めにくいので、mocap アーカイブ **AMASS**（[[datasets/amass]]、未作成。24 の mocap データを SMPL 形式に統合した約 63 時間）に**仮想 IMU を SMPL メッシュ頂点に取り付け**、隣接フレームから合成加速度・姿勢を計算（TransPose/DIP の手順）。**24 のデバイス位置組み合わせ**ぶん作り、欠損をマスクして統合 → **1.348 億インスタンス**。高周波ノイズは足さず 5 フレーム（200ms）平均で平滑化。

### 評価用の新データセットと校正

民生デバイス相当の正解を得るため **IMUPoser Dataset**（10 人、iPhone×2・Watch×2・AirPods、Vicon 光学 mocap で正解、SMPL を Mosh++ でフィット）を新規収集。民生機は共通の大域座標系を持たないため、**起動時に T ポーズ（T-pose, 全関節回転が単位＝既知のテンプレート姿勢）**でデバイス↔骨のオフセットを校正する。

### 後処理: 逆運動学（IK）精緻化

LSTM 出力は IMU の絶対姿勢を必ずしも尊重しないので、計測関節について **IK（inverse kinematics, 逆運動学＝末端位置/姿勢から関節角を逆算）** で肘・肩・頭・腰の骨姿勢を MSE 最適化（各フレーム 10 反復、リアルタイム維持）。

## 実験結果と知見

人体姿勢の標準指標 **MPJVE（Mean Per Joint Vertex Error, メッシュ頂点の平均誤差[cm]）** を主指標に（他に MPJRE 角度誤差、MPJPE 関節位置誤差、Jitter 滑らかさ）。

- **デバイス数の効き**: 平均 MPJVE は **1 台 16.27cm → 2 台 13.9cm → 3 台 11.1cm**。多いほど良いが 1 台でも概形は出る。
- **身体領域**: 計測点のある手足ほど低誤差（右手に IMU で右腕 14.65cm vs 左腕 21.6cm）。**脚は連動する**ため片脚 IMU でも両脚をよく当てる（両脚 IMU の上乗せは僅か）。エンドエフェクタ（手足先・頭）は運動学チェーン末端で誤差が蓄積し大きい。
- **先行比較（DIP-IMU）**: IMUPoser は 1–3 IMU で MPJVE 12.1cm。6-IMU の DIP（8.9cm）・TransPose（7.1cm）・PIP（5.9cm）に精度では劣るが、**DIP より 3.2cm 悪いだけ**で、Jitter（滑らかさ 1.9）は同等。「貧弱なセンシングでも自然で滑らか」を達成。
- **アクティブデバイス追跡**: どのデバイスが身体のどこにあるかを別ソフトで推定（画面 ON＋動き=手持ち、近接センサ=ポケット、UWB 距離で左右推定）。イヤホン・ウォッチは 100%、スマホは 5 状態で 90.8%。
- **リアルタイム**: iPhone→MacBook で平均推論 26.8ms、最遅 IMU（AirPods 25FPS）で上限。

## 限界・批判的視点

- **ローファイ近似**: 計測点と無相関に動く手足は**平均姿勢に回帰**（情報がないので当然）。VR アバター等の高忠実用途には不向き。
- **大域並進を出さない**: TransPose/PIP と違い**ルートの移動（global root translation）を予測しない**。将来はスマホの**ビジュアルオドメトリ**（[[visual-odometry]]）等のマルチモーダルで補える、と展望（数少ないカメラ系との接点）。
- **同質エコシステム依存**: Apple 機前提でデバイス間 API・座標系整合に依存。業界標準が要る。
- **アクティブデバイス追跡が PoC**: ヒューリスティック頼みで実運用には精緻化が必要。
- **合成訓練＋校正必須**: AMASS 合成 IMU 依存、起動時 T ポーズ校正が要る。

## 既存 wiki との接続

本論文は wiki に **[[human-pose-estimation]]（人体姿勢推定）概念**を持ち込む原典。これは関節配置（SMPL 姿勢）を推定する問題で、カメラ/物体の外部パラメータを求める [[pose-estimation]]（本 wiki の既存概念）とは**同名だが別物**——両者の混同を避けるための代表例にもなる。センシングはカメラでなく IMU だが、(1) 出力の SMPL・mocap・人体姿勢は RGB ベースの人体姿勢推定と共通、(2) 大域並進の補完先として**スマホの [[visual-odometry]]** を挙げる、(3) 「順運動学/逆運動学（IK）」「回転の 6D 連続表現」は本 wiki の [[pose-estimation]] の回転表現議論や [[bundle-adjustment]] 的最適化と地続き、という形で接続する。

## 用語と略称

- **IMU** = Inertial Measurement Unit（慣性計測ユニット, 加速度計＋ジャイロ。加速度・角速度/姿勢を測る）。
- **SMPL** = Skinned Multi-Person Linear model（統計的人体メッシュモデル。姿勢＋体型から 6890 頂点の身体を生成）。→ [[methods/smpl]]（未作成）。
- **AMASS** = Archive of Motion capture As Surface Shapes（24 の mocap を SMPL 形式に統合した大規模アーカイブ）。→ [[datasets/amass]]（未作成）。
- **DIP-IMU**: Deep Inertial Poser の IMU mocap データセット（XSens 6-IMU）。→ [[datasets/dip-imu]]（未作成）。
- **MPJVE / MPJPE / MPJRE**: メッシュ頂点 / 関節位置 / 関節回転の平均誤差（cm, cm, °）。
- **Jitter**: 予測運動のジャーク（躍度）。小さいほど滑らか。
- **FK / IK**: 順運動学（関節角→末端位置）/ 逆運動学（末端→関節角）。
- **6-DOF**: 並進 3＋回転 3 の 6 自由度。
- **T-pose**: 全関節回転が単位の既知テンプレート姿勢。デバイス↔骨の校正に使う。
- **UWB** = Ultra-Wideband（超広帯域無線。デバイス間距離測定でアクティブデバイス追跡に利用）。

## 関連ページ

- 中心概念: [[human-pose-estimation]]（本論文が確立する人体姿勢推定概念）
- 手法ページ: [[methods/imuposer]]
- 別概念（混同注意）: [[pose-estimation]]（カメラ/物体の 6-DOF 外部パラメータ。人体姿勢とは別）
- カメラ系との接点: [[visual-odometry]]（大域並進の補完先として論文が言及）
- 基盤・データ（未作成）: [[methods/smpl]]・[[datasets/amass]]・[[datasets/dip-imu]]
- 全文訳: [[translations/2023-imuposer]]
- 全体像: [[overview]]
