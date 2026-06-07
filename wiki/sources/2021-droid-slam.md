---
type: source
source_path: raw/articles/DROID-SLAM_ Deep Visual SLAM for Monocular, Stereo, and RGB-D Cameras.md
source_kind: paper
title: "DROID-SLAM: Deep Visual SLAM for Monocular, Stereo, and RGB-D Cameras"
authors: [Zachary Teed, Jia Deng]
year: 2021
venue: NeurIPS 2021
ingested: 2026-06-03
tags: [slam, visual-slam, bundle-adjustment, deep-learning, optical-flow, camera-pose, depth]
translation: "[[translations/2021-droid-slam]]"
---

# DROID-SLAM: 単眼・ステレオ・RGB-D カメラのための深層視覚 SLAM

> 原典: [[translations/2021-droid-slam]] ・ `raw/articles/DROID-SLAM_ Deep Visual SLAM for Monocular, Stereo, and RGB-D Cameras.md`（arXiv:2108.10869）
> 著者・年・会議: Zachary Teed, Jia Deng（Princeton University）・2021・NeurIPS 2021
> コード: github.com/princeton-vl/DROID-SLAM

## 一言まとめ

カメラ映像から**カメラの軌跡（姿勢）と環境の密な 3D 地図を同時にリアルタイム推定する**深層 SLAM システム。核心は、**微分可能な Dense Bundle Adjustment（DBA）層を組み込んだ再帰的な反復更新**——光学フロー手法 RAFT の発想を「フロー更新」から「カメラ姿勢＋画素単位深度の更新」へ拡張し、古典 SLAM の幾何最適化と深層学習を一体で学習する。古典・学習ベースの既存 SLAM を**大差で上回りつつ壊滅的失敗が激減**し、単眼で訓練したまま無改造でステレオ/RGB-D も扱える。深層 SLAM が初めて古典 SLAM の精度を明確に超えた転換点。

## 背景と問題意識

**SLAM（[[simultaneous-localization-and-mapping]], 自己位置推定と地図構築の同時実行）**は、動くカメラ/ロボットが「自分がどこにいるか」と「周囲はどんな形か」を**逐次・リアルタイム**に解く問題。論文冒頭の通り **SLAM は [[structure-from-motion]]（SfM）の特別な形**——長期軌跡の正確な追跡に焦点を当てたもの。自律走行や AR の基盤技術。

古典 SLAM（ORB-SLAM3、DSO 等）は**バンドル調整（[[bundle-adjustment]], 全カメラ姿勢と 3D 点を再投影誤差最小化で一括最適化）**で高精度を達成してきたが、特徴トラック喪失・最適化の発散・ドリフト蓄積などで**壊滅的に失敗する**ことがあり、実用に必要な頑健性を欠いた。一方、深層学習で SLAM をエンドツーエンド化する試み（DeepV2D、BA-Net、DeepFactors 等）は、頑健だが**精度が古典手法に遠く及ばない**、または数フレーム規模の小問題に留まりループ閉じ込みや大域 BA を欠いた。

> 用語補足: **direct vs indirect SLAM** = 直接法は画素の明るさ（測光誤差）を直接最適化、間接法は特徴点を検出・マッチして再投影誤差を最適化。**visual odometry（VO）** = 軌跡追跡に絞った SLAM の部分問題（地図最適化・ループ閉じ込みを含まない）。**逆深度（inverse depth）** = 深度の逆数。遠近で数値が安定し最適化しやすい。**ゲージ自由度（gauge freedom）** = 単眼では全体のスケール・原点・向きが決まらない不定性。

## 提案手法 / 主張

入力画像群について、各フレームの **カメラ姿勢 G ∈ SE(3)** と **画素単位の逆深度 d** を状態変数として保持し、反復更新で真の復元へ収束させる。フレーム間の共可視性は**フレームグラフ**（辺＝視野が重なるフレーム対）で表し、過去に見た領域へ戻ると長距離辺を張って**ループ閉じ込み**する。

### 更新演算子 ＋ DBA 層（中核）

<figure>

![](../../raw/assets/2021-droid-slam/x2.png)

<figcaption>図2（再掲）: 更新演算子。各辺で、現在の姿勢・深度から対応場を作り相関ボリュームを索引 → ConvGRU が「修正フロー r」と「信頼度 w」を予測 → DBA 層が r を姿勢 G と深度 d の更新へ写す。これをフレームグラフ全体で反復。</figcaption>
</figure>

- **RAFT 由来の相関**: 各画像を CNN で 1/8 解像度の特徴に。フレーム対の全画素対のドット積で 4D 相関ボリュームを作り、ピラミッド化してルックアップ。
- **ConvGRU 更新演算子**: 現在の姿勢・深度が誘起する対応 p_ij を相関で索引し、GRU が**直接 姿勢/深度を出すのではなく「修正フロー r_ij」と「信頼度 w_ij」を予測**。大域文脈（隠れ状態の空間平均）も入れ、移動物体などの誤対応を棄却。
- **Dense Bundle Adjustment（DBA）層**: 修正された対応 p*=p+r に整合するよう、**信頼度で重みづけした再投影誤差**を最小化する Gauss-Newton 更新を解く。各項が深度 1 変数のみを含むのでヘッセ行列がブロック対角になり、**Schur 補元＋疎 Cholesky** で効率的に解く。**この層は微分可能で学習中に逆伝播される**——ここが「学習可能なバンドル調整」の肝。
- **画素単位深度を直接最適化**: BA-Net/DeepFactors が「学習した深度基底の係数」を最適化するのに対し、DROID-SLAM は**深度を画素ごと直接**最適化。基底が訓練データに縛られないので**新データへの汎化が強い**。

### SLAM システム化（2 スレッド非同期）

- **フロントエンド**: 入力ストリームからキーフレーム選択＋局所 BA（リアルタイム追跡）。
- **バックエンド**: 全キーフレーム履歴で大域 BA＋ループ閉じ込み。
- **ステレオ/RGB-D**: RGB-D は「センサ深度との距離を罰する項」を目的に足すだけ、ステレオは左右フレームを倍にして相対姿勢を固定するだけ——**無改造で拡張**。

学習は合成 **TartanAir** 単眼ビデオのみ（4×RTX-3090 で 1 週間）。教師信号は姿勢損失＋フロー損失。**DBA で訓練しないと不安定で失敗しやすい**（Appendix B のアブレーションが実証）。

研究上の意義: 古典幾何（バンドル調整）を**微分可能層として深層ネットに埋め込む**ことで、「頑健だが不正確」だった深層 SLAM の常識を覆し、**精度・頑健性・汎用性を同時達成**。[[structure-from-motion]] の逐次・リアルタイム版である SLAM の決定的なマイルストーンで、本 wiki の [[image-matching]] 系（[[methods/superglue]] 等）が担ってきた「対応推定」を、SLAM 文脈で end-to-end の幾何最適化に統合した例。

## 実験結果と知見

評価は主に **ATE（Absolute Trajectory Error, 絶対軌跡誤差[m]）**。4 データセット×3 モダリティで横断検証。

- **TartanAir（単眼）**: 平均 ATE 0.24 で、TartanVO（1.92）の 8 倍、DeepV2D（5.03）の 20 倍低い。壊滅的失敗ゼロ。
- **TartanAir テスト（ECCV2020 SLAM コンペ）**: COLMAP ベースの上位手法（SuperGlue+SuperPoint+COLMAP 等）を**単眼 62%・ステレオ 60% 低誤差**で上回り、しかも **16 倍高速**（上位手法はリアルタイムの 40 倍遅い）。
- **EuRoC（単眼）**: 平均 ATE **2.2cm**。失敗ゼロ手法中で誤差 82% 減、ORB-SLAM3 成功系列比で 43% 減。深層手法（DeepFactors/DeepV2D/TartanVO）は汎化が悪く EuRoC で苦戦するが本手法は安定。ステレオ（Appendix A 表5）でも ORB-SLAM3 比 71% 減。
- **TUM-RGBD（単眼・難物）**: ローリングシャッター・モーションブラー・激しい回転で古典 SLAM が頻繁に失敗する中、**9 系列全追跡**し DeepFactors 比 83%・DeepV2D 比 90% 低 ATE。
- **ETH3D-SLAM（RGB-D）**: TartanAir 訓練のまま**ファインチューニングなしで train/test 両分割 1 位**、32 中 30 を追跡（次善 19/32）。
- **速度・メモリ**: 2×3090 でリアルタイム（EuRoC 20fps、TUM 30fps）。バックエンドは全画像の特徴マップを持つためメモリ集約（最大 5000 フレームで 24GB GPU 必要）——著者が挙げる最大の制限。
- **アブレーション（Appendix B）**: DBA を訓練に使うこと・GRU の大域文脈・キーフレーム数（5 が良バランス）・ステレオ/大域最適化がいずれも効く。

## 限界・批判的視点

- **メモリ・計算が重い**: バックエンドが全フレームの特徴を保持。長い系列（〜5000 フレーム）に 24GB GPU が要り、リアルタイム性も解像度/フレーム間引きに依存。著者自身が最大の制限と明記。
- **TartanAir（高速運動）ではリアルタイム不可**（8fps）。
- **密 3D 復元は評価対象外**: 軌跡（ATE）で評価し、密形状の質は [[multi-view-stereo]] の領分として範囲外。
- **慣性（IMU）非対応**: ORB-SLAM3 のような visual-inertial SLAM ではなく純視覚。
- **教師信号に正解姿勢が必要**（合成 TartanAir で訓練）。実世界 fine-tune なしで汎化する点は強みだが、訓練は合成依存。
- 後続研究はこの重さ・効率を課題に改良（例: より効率的な表現、3DGS/NeRF と SLAM の統合）。

## 用語と略称

- **SLAM** = Simultaneous Localization and Mapping（自己位置推定と地図構築の同時実行）→ [[simultaneous-localization-and-mapping]]
- **SfM** = Structure-from-Motion（SLAM はその逐次・追跡特化版）→ [[structure-from-motion]]
- **BA / DBA** = Bundle Adjustment / Dense Bundle Adjustment（再投影誤差最小化の一括最適化／その密・微分可能版）→ [[bundle-adjustment]]
- **VO** = Visual Odometry（軌跡追跡に絞った SLAM 部分問題）
- **ATE** = Absolute Trajectory Error（絶対軌跡誤差、評価指標[m]）
- **RAFT** = 著者らの光学フロー手法（DROID の土台、相関ピラミッド＋反復 GRU）
- **GRU / ConvGRU** = Gated Recurrent Unit（再帰ユニット）／その畳み込み版
- **SE(3)** = 3 次元剛体運動（回転＋並進）の群。カメラ姿勢を表す
- **inverse depth（逆深度）** = 深度の逆数。最適化が安定
- **gauge freedom（ゲージ自由度）** = 単眼で決まらないスケール・原点・向きの不定性
- **direct / indirect** = SLAM の 2 系統（測光誤差 / 特徴点＋再投影誤差）

## 関連ページ

- 中心概念: [[simultaneous-localization-and-mapping]]（本論文を土台に作成）・[[structure-from-motion]]（SLAM の上位）
- 関連概念: [[bundle-adjustment]]・[[image-matching]]（古典間接法の対応段）・[[multi-view-stereo]]（密化、本論文の範囲外）
- ベースラインで併用される手法: [[methods/superglue]] ・ [[methods/superpoint]]（+ COLMAP [[methods/colmap]] が上位コンペ手法の土台）
- データセット: [[datasets/scannet]]（汎化テスト）・[[datasets/tartanair]]（訓練, 未作成）・[[datasets/euroc]]（評価, 未作成）
- 手法ページ: [[methods/droid-slam]]
- 全体像: [[overview]]
