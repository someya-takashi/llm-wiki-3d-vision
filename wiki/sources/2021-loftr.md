---
type: source
source_path: raw/articles/LoFTR_ Detector-Free Local Feature Matching with Transformers.md
source_kind: paper
title: "LoFTR: Detector-Free Local Feature Matching with Transformers"
authors: [Jiaming Sun, Zehong Shen, Yuang Wang, Hujun Bao, Xiaowei Zhou]
year: 2021
venue: CVPR 2021
ingested: 2026-06-03
tags: [image-matching, detector-free, transformer, attention, visual-localization, pose-estimation]
translation: "[[translations/2021-loftr]]"
---

# LoFTR: Transformer を用いた検出器フリーな局所特徴マッチング

> 原典: [[translations/2021-loftr]] ・ `raw/articles/LoFTR_ Detector-Free Local Feature Matching with Transformers.md`（arXiv:2104.00680）
> 著者・年・会議: Jiaming Sun ら（浙江大学 / SenseTime Research）・2021・CVPR 2021
> プロジェクトページ: https://zju3dv.github.io/loftr/

## 一言まとめ

2 枚の画像の対応点を求める **局所特徴マッチング（local feature matching）** を、従来の「検出 → 記述 → マッチング」の 3 段構成から脱却し、**特徴点を検出せず（detector-free）に画像全体の密な対応を Transformer で一気に求める** 手法。Transformer の大域的な受容野により、特徴点検出器が苦手とする「のっぺりした壁」「反復する床模様」のような低テクスチャ領域でも対応を取れるのが核心で、屋内・屋外の姿勢推定と視覚的位置推定で当時の最先端を大きく更新した。

## 背景と問題意識

**局所特徴マッチング**は、SfM（[[structure-from-motion]]）・SLAM・視覚的位置推定など、画像から 3 次元を復元する多くのタスクの土台になる前処理である（→ 上位概念は [[image-matching]]）。

古典的なパイプラインは 3 段階を踏む。

1. **検出（detection）**: 各画像からコーナーなど目立つ点を「関心点（interest point）」として選ぶ。
2. **記述（description）**: 各関心点の周囲を表すベクトル（記述子 = descriptor）を作る。
3. **マッチング（matching）**: 2 画像の関心点集合の間で、記述子が近いもの同士を最近傍探索などで対応づける。

SIFT・ORB といった手作り特徴、SuperPoint のような学習ベース検出器、そして検出済みの点同士をグラフニューラルネットワークで賢く対応づける **SuperGlue（[[methods/superglue]]）** が、この系譜の代表である。

この設計の弱点は **段階 1 にある**。検出器が「両方の画像で同じ点を再び見つけられる（repeatable, 再現性がある）」関心点を十分に出せないと、後段の記述・マッチングがどれだけ優秀でも対応は取れない。低テクスチャ・反復パターン・大きな視点変化・照明変化・モーションブラーで検出器は破綻しやすく、特に屋内では視野の大半がのっぺりした壁や繰り返し模様で占められる。

先行する検出器フリー手法（NCNet 系）は、検出を飛ばして画素単位の密な対応を CNN で学ぶことでこの問題に挑んだが、CNN の受容野が局所に限られるため「見た目が似た領域」を区別しきれなかった。著者らの着眼は、**人間はのっぺりした領域でも「辺からの相対位置」のような大域的文脈で対応を取る → 特徴抽出に大きな受容野が要る**という点にある。

## 提案手法 / 主張

LoFTR（**Lo**cal **F**eature **TR**ansformer）は 4 つの部品から成る粗から細へ（coarse-to-fine）のパイプラインである。

<figure>

![](../../raw/assets/2021-loftr/x2.png)

<figcaption>図2（再掲）: LoFTR の全体構成。① 局所特徴 CNN（FPN 付き）が粗レベル（1/8 解像度）と細レベル（1/2 解像度）の特徴マップを抽出 → ② 粗特徴を位置符号化とともに LoFTR モジュール（自己注意・相互注意を Nc 回交互に適用）で変換 → ③ 微分可能マッチング層で信頼度行列を作り、相互最近傍＋閾値で粗マッチを選択 → ④ 各粗マッチを細レベルの局所窓内で相関ベースに精緻化し、サブピクセルの最終マッチを得る。</figcaption>
</figure>

要点を初学者向けに補足する。

- **検出器フリー（detector-free）**: 特徴点を選ばず、CNN が出す密な特徴マップの全格子を対応候補にする。これにより、検出器が点を置けない低テクスチャ領域でも対応候補が存在する。
- **自己注意（self attention）と相互注意（cross attention）**: Transformer の注意機構（attention, クエリ Q がキー K との類似度に応じてバリュー V から情報を集める仕組み。GNN の「メッセージパッシング」に相当）を使う。自己注意は同じ画像内、相互注意は 2 画像間で特徴を混ぜ合わせ、**両方の画像に条件づけられた**＝マッチングしやすい特徴へ変換する。これを交互に繰り返すことで、各位置の特徴が大域文脈と相手画像の情報を取り込む。
- **大域的受容野（global receptive field）**: 畳み込みは離れた 2 点を結ぶのに多層を積む必要があるが、注意は 1 層で画像全体を見渡せる（図 4）。これが低テクスチャ領域を「位置で」区別する鍵になる。
- **位置符号化（positional encoding）**: 各位置に正弦波の固有 ID を一度だけ加える。これで「白い壁のどこか」が位置ごとに区別可能な特徴になる。
- **線形 Transformer（linear transformer）**: 素朴な注意は系列長 N に対し O(N²) で重い。指数カーネルを `φ(·)=elu(·)+1` の積で近似し、行列積の順序を入れ替えて **O(N)** に落とす（図 3c）。密マッチングを現実的な計算量に収める工夫。
- **粗から細へ（coarse-to-fine）**: まず 1/8 解像度で粗いマッチを確立（信頼度行列に相互最近傍＋閾値 θc）、選んだマッチだけを細レベルの小窓で相関計算し、期待値を取ってサブピクセル精度に精緻化する。
- **微分可能マッチング層**: 最適輸送（optimal transport, OT。割当問題として解く）か、スコア行列の両軸に softmax をかける **デュアルソフトマックス（dual-softmax）** のいずれか。教師信号はカメラ姿勢と深度から作った正解対応に対する負の対数尤度（粗）＋ 不確実性で重みづけした L2（細）。

研究上の意義: LoFTR は、長年支配的だった「まず特徴点を検出する」という前提を外し、**画像マッチングを Transformer による密な対応推定問題として定式化し直した**。これは [[image-matching]] に注意機構を本格導入した転換点で、後の検出器フリー／準密マッチング（semi-dense matching）研究の起点になった。

## 実験結果と知見

- **ホモグラフィ推定（HPatches）**: コーナー誤差 AUC@3px で LoFTR-DS が 65.9 と、SuperPoint+SuperGlue（53.9）や検出器フリーの DRC-Net（50.6）を大きく上回る。厳しい閾値ほど差が開く。
- **屋内相対姿勢推定（ScanNet）**: 姿勢誤差 AUC@5° で LoFTR-DS 22.06 に対し SP+SuperGlue 16.16。検出器フリーの DRC-Net（7.69）を圧倒。テクスチャの乏しい屋内で効果が顕著。
- **屋外相対姿勢推定（MegaDepth）**: AUC@10° で LoFTR-DS 69.19 に対し SuperGlue 61.16、DRC-Net 42.96。DRC-Net 比 +61%、SuperGlue 比 +13%（AUC@10°）。
- **視覚的位置推定（VisLoc: Aachen Day-Night v1.1 / InLoc）**: 公開手法中で上位。特にテクスチャの乏しい屋内 InLoc で全公開手法を上回り、夜間の Aachen でも SuperGlue と同等。
- **アブレーション**: LoFTR モジュールを同パラメータの畳み込みに置き換えると AUC が大きく低下（注意機構が本質）。層数を倍（Nc=8, Nf=2）にしても改善はほぼ頭打ち。DETR 風に各層で位置符号化すると悪化（一度だけ加えるのが良い）。
- **速度**: 640×480 の画像対で dual-softmax 版が RTX 2080Ti 上 116 ms、OT 版 130 ms。屋内モデルは ScanNet、屋外モデルは MegaDepth で学習。

## 限界・批判的視点

- **「準密（semi-dense）」であって完全密ではない**: 粗レベルが 1/8 解像度の格子に縛られ、そこで相互最近傍を取るため、出力は格子に量子化された準密マッチ。後続研究（例: 後年の密マッチング系）はこの粗格子のボトルネックを問題視している。
- **計算・メモリ**: 線形注意で O(N) に落としてもなお、高解像度画像では密な注意のコストが大きい。リアルタイム/エッジ用途には依然重い。
- **学習の正解依存**: 教師信号にカメラ姿勢と深度（[[datasets/scannet]] / [[datasets/megadepth]] が提供）を要する。正解深度・姿勢が無いドメインへの一般化や自己教師化は本論文の範囲外。
- **評価指標の非対称性**: 検出器フリー手法には matching score / recall のような確立した指標が無く、検出器ベース手法と直接比較しづらいと著者自身が断っている。
- **失敗ケース**: 季節変化のような激しい見え方の変化は将来課題として明示されている。

## 用語と略称

- **SfM** = Structure-from-Motion（複数視点の画像からカメラ姿勢と疎な 3D 構造を同時推定）→ [[structure-from-motion]]
- **SLAM** = Simultaneous Localization and Mapping（自己位置推定と地図構築を同時に行う）
- **MVS** = Multi-View Stereo（既知姿勢から密な 3D 形状を復元）
- **CNN** = Convolutional Neural Network（畳み込みニューラルネットワーク）
- **FPN** = Feature Pyramid Network（多解像度特徴を出すバックボーン構造）
- **GNN** = Graph Neural Network（グラフニューラルネットワーク。Transformer はその一般化形と見なせる）
- **OT** = Optimal Transport（最適輸送。マッチングを割当問題として解く層）
- **MNN** = Mutual Nearest Neighbor（相互最近傍。互いに最近傍であるペアのみ残す基準）
- **6-DoF** = 6 Degrees of Freedom（並進 3 + 回転 3 の 6 自由度姿勢）
- **AUC** = Area Under the Curve（誤差閾値までの累積曲線下面積。大きいほど良い）
- **DS / OT 接尾辞** = dual-softmax / optimal transport の各マッチング層を用いた版

## 関連ページ

- 上位概念: [[image-matching]]
- 関連概念: [[structure-from-motion]]
- 手法ページ: [[methods/loftr]]（本手法の詳細）・[[methods/superglue]]（着想元、検出器ベースの比較対象）
- データセット: [[datasets/scannet]]（屋内）・[[datasets/megadepth]]（屋外）
- 全体像: [[overview]]
