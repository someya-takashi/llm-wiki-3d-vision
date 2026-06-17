---
type: method
aliases: [DPVO, Deep Patch Visual Odometry]
tags: [visual-odometry, slam, bundle-adjustment, patch-based, deep-learning, optical-flow]
concepts:
  - "[[visual-odometry]]"
  - "[[simultaneous-localization-and-mapping]]"
related:
  - "[[methods/droid-slam]]"
sources:
  - "[[sources/2022-dpvo]]"
year: 2022
updated: 2026-06-17
---

# DPVO（Deep Patch Visual Odometry）

**DPVO**（Teed, Lipson & Deng, Princeton, NeurIPS 2022）は、**疎なパッチ（patch, 小さな画像片）ベースの対応**と**微分可能バンドル調整**を交互に回す再帰ネットワークで単眼ビジュアルオドメトリ（[[visual-odometry]]）を解く深層手法。同じ研究室の前作 [[methods/droid-slam]] が依存した**密なオプティカルフロー**を捨て、疎パッチだけを追跡することで、**精度・メモリ（約 1/3）・速度（平均 3 倍, 60–120FPS）すべてで DROID-SLAM を上回った**。全背景・数式・全実験は要約 [[sources/2022-dpvo]] に、全文訳は [[translations/2022-dpvo]] にある。

## 位置づけ

[[visual-odometry]]（VO, 映像からカメラの自己運動を逐次推定）の代表的な深層手法であり、[[simultaneous-localization-and-mapping]]（SLAM）のフロントエンドにも使える（VO＝ループ閉じ込み無しの SLAM 部分問題）。「密フローは誤対応への冗長性のため重要」という通説に対し、**疎パッチ対応が効率だけでなく頑健性でも勝りうる**ことを示した点が貢献。DROID-SLAM・DPVO とも「運動更新（フロー） ⇄ 微分可能バンドル調整（[[bundle-adjustment]]）の反復」という骨格を共有し、源流は両者の前作 **RAFT**（[[optical-flow]] の相関＋反復 GRU）。

## 仕組み

- **パッチ表現**: 各パッチを $4\times p^2$ 同次配列 $[\mathbf{x};\mathbf{y};\mathbf{1};\mathbf{d}]$（画素座標＋逆深度、一定深度の正対平行平面）で表し、フレーム間で $\mathbf{P}'_{kj}\sim\mathbf{K}\mathbf{T}_j\mathbf{T}_i^{-1}\mathbf{K}^{-1}\mathbf{P}_k$ と再投影。**フレームあたり 64〜96 個をランダムにサンプリング**（丁寧な選択より良い、というアブレーション）。
- **patch graph（パッチグラフ）**: パッチとフレームを結ぶ動的な二部グラフ。各パッチを元フレームから距離 $r$ 以内のフレームに接続。

<figure>

![](../../raw/assets/2022-dpvo/x4.png)

<figcaption>図（[[sources/2022-dpvo]] 図4 より）: 更新演算子。Corr → 1D-Conv → Soft-Agg → Transition で辺の隠れ状態を更新し、Factor ヘッドが軌跡修正 Δ と信頼度 Σ を出力、BA 層が姿勢・パッチ深度を更新する。</figcaption>
</figure>

- **update operator（更新演算子）**: パッチグラフの各辺の隠れ状態を反復更新する再帰ネット。(1) 相関（RAFT 流の内積で再投影周辺 7×7 の視覚類似度、相関ボリュームは事前計算せずその都度）、(2) 1D 時間畳み込み（軌跡に沿う時間方向の伝播）、(3) SoftMax 集約（辺間の大域メッセージパッシング＝GNN 流。疎表現に固有）、(4) Transition ブロック、(5) Factor ヘッド（2D 軌跡修正 δ と信頼度 Σ を予測）。
- **微分可能 sparse BA**: δ, Σ で再投影のマハラノビス距離を最小化する目的を組み、**2 回の Gauss-Newton 反復**で姿勢とパッチ逆深度を更新（Schur 補元で効率化、勾配を逆伝播）。DROID-SLAM の BA 層と機能的に同一で、ダンピングを学習せず $10^{-4}$ 固定にした**疎版**を独自 CUDA で実装。
- **VO システム**: 8 フレーム初期化・等速運動モデルで新フレーム姿勢初期化・直近 10 キーフレームのみ姿勢最適化。**全フレームを一旦キーフレーム扱いし後で冗長フレームを除去**する単純なキーフレーミングが、運動量によらず**ほぼ一定のフレームレート**を生む（DROID-SLAM は高速運動時に 40→11FPS と減速）。
- **訓練**: 合成 [[datasets/tartanair]]（未作成）で end-to-end 教師あり（姿勢損失＋フロー損失）。RTX-3090 1 台・3.5 日。

## DROID-SLAM との対比

**表**: DPVO と DROID-SLAM（VO モード）の対比

| | [[methods/droid-slam]]（DROID-VO） | DPVO |
|---|---|---|
| 対応表現 | 密オプティカルフロー（全画素） | 疎パッチのフロー（64〜96 個） |
| 集約 | 畳み込み | パッチグラフ上の GNN メッセージパッシング |
| メモリ | 8.7GB | 4.9GB（Default）/ 2.5GB（Fast） |
| 速度 | 平均 40FPS・運動で変動（最悪 11FPS） | 60–120FPS・ほぼ一定 |
| BA 層 | Dense BA（微分可能） | Sparse BA（同設計の疎版） |

## 強みと弱み

**強み**: 全 VO ベンチ（TartanAir ECCV2020・EuRoC・TUM-RGBD・ICL-NUIM）で最低平均誤差。TartanAir テストで DROID-SLAM より 40%・DROID-VO より 64% 低誤差、EuRoC で DROID-VO より 43% 低誤差。メモリ 1/3・速度平均 3 倍でフレームレート安定。合成のみ訓練で実データに汎化。

**弱み**: **VO であって完全 SLAM でない**——ループ閉じ込み・大域 BA がなく長系列でドリフト蓄積（バックエンドは将来課題）。単眼ゆえ絶対スケール不定（ATE はスケール込み整列で評価）。訓練は合成 TartanAir 依存。全フレームをキーフレーム化する設計上、ほぼ静止場面では速度面で非効率。IMU 非対応の純視覚で、密 3D 形状は範囲外（[[multi-view-stereo]] の領分）。

## 関連ページ

- 中心概念: [[visual-odometry]]（属する上位概念）・[[simultaneous-localization-and-mapping]]
- 対照・前作: [[methods/droid-slam]]（密フロー版 SLAM/VO）
- 共通核: [[bundle-adjustment]]（微分可能 BA）／源流 [[optical-flow]]（RAFT）
- データ: [[datasets/tartanair]]（訓練, 未作成）・[[datasets/euroc]]（評価, 未作成）
- 原典: [[sources/2022-dpvo]] ・ [[translations/2022-dpvo]]
- 全体像: [[overview]]
