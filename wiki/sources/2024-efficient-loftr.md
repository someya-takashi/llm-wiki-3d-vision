---
type: source
source_path: raw/articles/Efficient LoFTR_ Semi-Dense Local Feature Matching with Sparse-Like Speed.md
source_kind: paper
title: "Efficient LoFTR: Semi-Dense Local Feature Matching with Sparse-Like Speed"
authors: [Yifan Wang, Xingyi He, Sida Peng, Dongli Tan, Xiaowei Zhou]
year: 2024
venue: CVPR 2024
ingested: 2026-06-03
tags: [image-matching, detector-free, semi-dense, transformer, efficiency, aggregated-attention]
translation: "[[translations/2024-efficient-loftr]]"
---

# Efficient LoFTR: 疎なマッチングに匹敵する速度での準密な局所特徴マッチング

> 原典: [[translations/2024-efficient-loftr]] ・ `raw/articles/Efficient LoFTR_ Semi-Dense Local Feature Matching with Sparse-Like Speed.md`（arXiv:2403.04765）
> 著者・年・会議: Yifan Wang, Xingyi He, Sida Peng, Dongli Tan, Xiaowei Zhou（浙江大学＝LoFTR と同じ研究室）・2024・CVPR 2024
> プロジェクトページ: https://zju3dv.github.io/efficientloftr/

## 一言まとめ

検出器フリーの準密マッチャー **[[methods/loftr]] を作り直し、約 2.5 倍高速かつより高精度**にした後継。核心は (1) 特徴マップ全体への注意は冗長という観察に基づく**集約注意（aggregated attention）**でトークンを間引き、(2) LoFTR の精緻化にあった**位置分散**を **2 段階相関**で潰す。結果、**準密なのに疎マッチャー SuperPoint+LightGlue を速度で上回る**ほど速く、画像検索や 3D 復元のような大規模・低遅延用途を開く。

## 背景と問題意識

[[image-matching]] の検出器フリー系の転換点だった [[methods/loftr]] は、低テクスチャ・大視点変化に強い反面、**粗い特徴マップ全体に Transformer をかけるためトークン数が膨大で遅い**。後続研究（QuadTree/MatchFormer/AspanFormer/TopicFM）は主に**精度**改善で、**効率**に正面から取り組んだものは稀だった（QuadTree の階層注意はむしろ遅延を増やすことも）。

一方、疎マッチャー側は **[[methods/lightglue]]** が「難易度に応じた適応計算」で SuperGlue を高速化していた。だが疎マッチャーは [[methods/superpoint]] 等の検出器に依存し、低テクスチャで点が出ない弱点が残る。

本論文（LoFTR と同じ浙江大学の研究室）の問い: **検出器フリーの強み（低テクスチャ耐性）を保ったまま、LoFTR を疎マッチャー並みに速くできないか?**

> 用語補足: **semi-dense（準密）** = 検出済みの疎な点でも全画素の密でもなく、粗格子上の準密なマッチ（LoFTR 系）。**aggregated attention（集約注意）** = 注意の前に近傍トークンを畳み込み/プーリングで間引き、少数の「顕著な（salient）」トークンにだけ素朴な注意をかける効率化。**位置分散（spatial/location variance）** = 相関パッチ全体で期待値を取ると無関係領域の重みがマッチ位置をずらす誤差。**再パラメータ化（reparameterization, RepVGG）** = 訓練は多分枝、推論は単一分枝に無損失変換して速くする手法。

## 提案手法 / 主張

LoFTR と同じ**粗から細へ（coarse-to-fine）**の 4 段パイプライン（原典 図2）だが、各段を効率化。

<figure>

![](../../raw/assets/2024-efficient-loftr/x10.png)

<figcaption>図2（再掲）: ① 軽量バックボーン（RepVGG）で粗（1/8）・細（1/4,1/2）特徴を抽出 → ② 集約注意で粗特徴を自己/相互注意 N=4 回変換 → ③ 相関＋デュアルソフトマックス＋相互最近傍（MNN）で粗マッチ → ④ 粗特徴を細特徴に融合し、各粗マッチ周りで 2 段階精緻化してサブピクセルマッチ。</figcaption>
</figure>

### ① 軽量バックボーン（RepVGG 再パラメータ化）
LoFTR の重い多分枝 ResNet を、訓練は多分枝・**推論は単一分枝に無損失変換**する RepVGG に置換。性能を保ちつつ高速化。

### ② 集約注意（本論文の中核 1）
LoFTR は全トークンに**線形注意**（O(N) だが表現力が落ちる）をかけていた。Efficient LoFTR は 2 つの観察を使う——隣接クエリの注意領域は似ている／各クエリの注意重みは少数のキーに集中。そこで:

<figure>

![](../../raw/assets/2024-efficient-loftr/x11.png)

<figcaption>図3（再掲）: 左=LoFTR（全トークンに線形注意）。右=提案。クエリ側 fᵢ を深さ方向 Conv、キー側 fⱼ を MaxPool で s×s（=4×4）に集約して顕著トークンにし、そこに**素朴な（vanilla）注意＋RoPE 相対位置符号化**をかけ、アップサンプルして元特徴に融合。トークンが s² 分の 1 になり、素朴注意でも高速かつ高表現力。</figcaption>
</figure>

- クエリ側は **Conv で集約**（プーリングだと顕著トークンが隣接に支配されテクスチャ無し領域が弱くなる、付録 A）、キー側は **MaxPool で顕著トークン選択**。
- 縮小トークンに**素朴な注意**（線形注意より表現力高）＋**RoPE**（[[methods/lightglue]] 由来の相対位置符号化、回転・並進・スケールに頑健）。自己注意のみ RoPE、相互注意ではスキップ。

### ③ 効率的推論（デュアルソフトマックス省略）
粗マッチングの**デュアルソフトマックスは訓練には重要だが推論では省ける**。スコア行列を直接 MNN に使うと高解像度で大幅高速化（＝**効率最適化モデル**）。

### ④ 2 段階相関精緻化（本論文の中核 2）
LoFTR はパッチ全体で期待値を取り**位置分散**で精度を損なっていた。Efficient LoFTR は **(1) 細パッチで MNN マッチして画素レベルに（分散なし）→ (2) その周りの 3×3 小窓で相関＋期待値してサブピクセルに**。MNN（分散ゼロだが画素精度止まり）と期待値（サブピクセルだが分散あり）の良いとこ取り。

学習は粗（対数尤度）＋細1（対数尤度）＋細2（L2）の重みづけ和。[[datasets/megadepth]] で訓練（8×V100、約15時間）。

研究上の意義: 検出器フリーマッチングを**初めて疎マッチャー並みの速度**に到達させた。「[[methods/loftr]] は遅い」という常識を覆し、[[structure-from-motion]] や画像検索のような大規模パイプラインに検出器フリーの頑健性を持ち込めるようにした。LoFTR→Efficient LoFTR は、SuperGlue→LightGlue（疎側の高速化）に対応する**検出器フリー側の高速化**にあたる。

## 実験結果と知見

[[datasets/megadepth]] 訓練の単一モデルで全タスク評価（汎化）。比較は疎（SP+NN/SG/LG）・準密（LoFTR/QuadTree/MatchFormer/TopicFM/AspanFormer）・密（DKM/ROMA）。

- **相対姿勢推定（表1）**: MegaDepth で AUC@5° **56.4** と最良準密 AspanFormer（55.3）を上回り、ScanNet では同等でかつ約 2 倍速。効率最適化版は **SP+LightGlue を速度で上回りつつ精度は明確に上**（ScanNet AUC@5° 17.4 対 LG 14.8）。640×480 のマッチング時間は **40.1/34.4ms**（LoFTR 66.2ms）。密の ROMA（62.6）には精度で及ばないが**約 7.5 倍速い**。
- **ホモグラフィ推定（[[datasets/hpatches]], 表2）**: 上位1000マッチ制限でも AUC@3px 66.5 と LoFTR（65.9）超え、疎手法を大きく上回る。
- **視覚的位置推定（InLoc 表3 / Aachen v1.1 表4）**: 効率重視ながら精度重視手法に匹敵。実行時間は他手法より高速（付録 表14: Aachen 40.6/25.5ms, InLoc 82.0/46.3ms）。
- **アブレーション（表5,10）**: 集約注意を LoFTR の Transformer に戻すと**遅く・精度も低下**（素朴注意＞線形注意を実証）／2 段階精緻化が無視できる遅延で精度向上／第2段なしは AUC@5° が落ちる／RepVGG→ResNet は遅くなる。集約後に線形注意を足すと精度低下（表9）。
- **付録の知見**: 2D RoPE > 正弦波（表6）／集約範囲 s=4 が最良の速度精度バランス（表7）／低解像度 640²でも競争力（表8）／LightGlue 流の調整 RANSAC・LO-RANSAC でも LightGlue を一貫して上回る（表11）。時間内訳は粗マッチングのデュアルsoftmax省略が効く（表12）。

## 限界・批判的視点

- **強い反復構造で失敗**: 別シーンの同じ椅子のような曖昧な対で誤マッチ。局所特徴偏重で**大域的意味文脈が不足**（著者は高次文脈の追加を今後の課題に）。
- **密マッチャーには精度で及ばない**: ROMA/DKM の方が AUC は高い（特に ScanNet）。ただし ROMA は DINOv2 の屋内訓練データの恩恵もありうる。速度は本手法が圧倒（7.5倍）。
- **検出器フリーの一般的限界は継承**: 準密で、完全な密対応ではない。
- **早期停止は未導入**: LightGlue の適応計算（early-exit）は直交し未採用——入れればさらに速くできる余地。
- **訓練は屋外 MegaDepth のみ**: 屋内 ScanNet では密手法に差をつけられる。
- 厳密には LoFTR の改良で、新パラダイムではない（が実用インパクトは大きい）。

## 用語と略称

- **semi-dense（準密）matching** = 粗格子上の準密なマッチ（LoFTR 系）→ [[image-matching]]
- **detector-free（検出器フリー）** = キーポイント検出を介さず画像から直接マッチ
- **aggregated attention（集約注意）** = Conv/Pool でトークンを間引いてから素朴注意（本論文の中核）
- **two-stage correlation（2 段階相関）** = MNN（分散なし）→ 局所期待値（サブピクセル）の精緻化
- **dual-softmax（デュアルソフトマックス）** = スコア行列の両軸 softmax。訓練に重要、推論で省略可
- **RepVGG / reparameterization** = 訓練多分枝・推論単一分枝の無損失変換バックボーン
- **RoPE** = Rotary Position Encoding（相対位置符号化、[[methods/lightglue]] 由来）
- **MNN** = Mutual Nearest Neighbor（相互最近傍）
- **AUC** = 姿勢/再投影誤差の累積曲線下面積、**6-DoF** = 6 自由度姿勢
- **MD/SN** = MegaDepth / ScanNet、**LG/SG/SP** = LightGlue / SuperGlue / SuperPoint

## 関連ページ

- 上位概念: [[image-matching]]
- 直接の前身: [[methods/loftr]]（本手法はその高速・高精度版）
- 比較対象: [[methods/lightglue]]（疎側の高速 matcher、これを速度で上回る）・[[methods/superglue]] / [[methods/superpoint]]（疎ベースライン）
- 下流応用: [[structure-from-motion]]（大規模 SfM・画像検索）・visual localization
- データセット: [[datasets/megadepth]]（訓練/評価）・[[datasets/scannet]]（評価）・[[datasets/hpatches]]（ホモグラフィ）
- 手法ページ: [[methods/efficient-loftr]]
- 全体像: [[overview]]
