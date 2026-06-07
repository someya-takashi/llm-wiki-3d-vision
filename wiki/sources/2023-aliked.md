---
type: source
source_path: raw/articles/ALIKED_ A Lighter Keypoint and Descriptor Extraction Network via Deformable Transformation.md
source_kind: paper
title: "ALIKED: A Lighter Keypoint and Descriptor Extraction Network via Deformable Transformation"
authors: [Xiaoming Zhao, Xingming Wu, Weihai Chen, Peter C. Y. Chen, Qingsong Xu, Zhengguo Li]
year: 2023
venue: IEEE Transactions on Instrumentation and Measurement (TIM) 2023
ingested: 2026-06-03
tags: [image-matching, interest-point-detection, descriptor, front-end, deformable-convolution, efficiency, sparse]
translation: "[[translations/2023-aliked]]"
---

# ALIKED: 変形変換によるより軽量な関心点・記述子抽出ネットワーク

> 原典: [[translations/2023-aliked]] ・ `raw/articles/ALIKED_ A Lighter Keypoint and Descriptor Extraction Network via Deformable Transformation.md`（arXiv:2304.03608）
> 著者・年・会議: Xiaoming Zhao ら（Beihang University ほか）・2023・IEEE Transactions on Instrumentation and Measurement (TIM)
> コード: github.com/Shiaoming/ALIKED（公式）

## 一言まとめ

1 枚の画像から関心点（keypoint）と記述子（descriptor）を出す**学習ベースの front-end**（[[methods/superpoint]]・DISK 等と同類）の改良版。核心は **Sparse Deformable Descriptor Head（SDDH）**：密な記述子マップを作らず、**検出した疎な関心点それぞれについて「変形（deformable）したサンプル位置」を学習し、そこから記述子を組む**。これにより、幾何変形に強い記述子を**桁違いに軽い計算**で抽出でき、画像マッチング・3 次元復元・視覚的位置推定で軽量ながら SOTA 級になる。

## 背景と問題意識

[[image-matching]] の検出器ベース系譜では、[[methods/superpoint]] が「検出＋記述を 1 つの CNN で」やる流儀（map-based）を定着させた。その後 R2D2・DISK・ALIKE・ASLFeat など多くの学習 front-end が出たが、いずれも共通の構図を持つ。

- **スコアマップヘッド（SMH）** で各画素の「関心点らしさ」を出し、極大点を関心点にする。
- **記述子マップヘッド（DMH）** で画像全体の**密な記述子マップ**を作り、関心点位置でサンプリングする。

ここに 2 つの課題がある。

1. **幾何不変性の不足**: 普通の畳み込みは固定格子なので、視点・回転・スケールが変わると記述子がブレる。SIFT 流の「スケール・向き推定」はアフィン変換しか吸収できない。任意の幾何変形を吸収するには **変形畳み込み（DCN, Deformable Convolution Network）**——各画素にオフセットを学習させる畳み込み——が有効だが、密なマップに DCN をかけると重い。
2. **密な記述子マップが無駄**: 実際に欲しいのは関心点（通常 1〜2 千点）の記述子だけなのに、画像全画素ぶんの記述子を計算している。DMH のほとんどの畳み込みは「関心点のない場所」への無駄打ち。

> 用語補足: **front-end** = 画像から特徴（点＋記述子）を取り出す段。後段の matcher（[[methods/superglue]] / [[methods/lightglue]]）や SfM に渡す。**deformable convolution（変形畳み込み）** = サンプル位置を固定格子からずらすオフセットを学習し、任意形状の受容野を持てる畳み込み。**geometric invariance（幾何不変性）** = 視点・回転・スケールが変わっても同じ記述子が出る性質。

## 提案手法 / 主張

ベースは同著者の前作 **ALIKE**（軽量・微分可能関心点検出）。ALIKED はそこに変形記述子と効率化を足したもの。

<figure>

![](../../raw/assets/2023-aliked/x1.png)

<figcaption>図1（再掲）: ALIKED の全体構成。① 特徴符号化（4 ブロック、後ろ 2 ブロックに DCN）→ ② 多スケール特徴を上方サンプリングで集約 → ③ スコアマップヘッド SMH ＋ 微分可能関心点検出 DKD で関心点を出し、SDDH で各関心点の記述子を抽出。</figcaption>
</figure>

### SDDH（Sparse Deformable Descriptor Head）— 本論文の心臓部

「密な記述子マップを作る DMH」を捨て、**関心点ごとにピンポイントで変形記述子を組む**。

<figure>

![](../../raw/assets/2023-aliked/x2.png)

<figcaption>図2（再掲）: SDDH。関心点 p の周りの K×K 特徴パッチから、conv が M 個の「変形サンプル位置」を推定 → その位置で特徴マップから支持特徴（supporting features）を双線形サンプリング → convM（M 個の柔軟な位置に対する重みづけ和）で 1 本の記述子 d に集約。</figcaption>
</figure>

- DCN との違い: DCN は密マップ全体に・固定 K×K 格子で適用するが、SDDH は**疎な関心点だけ**に・**任意個 M の自由な位置**で適用する。M は正整数なら何でもよく、性能と計算量を柔軟に調整できる。
- 効率（表III）: 例として K=5・5000 点で、密な DMH の畳み込みが 130.86 GFLOPs・50.79 ms に対し、SDDH 全段でも合計約 5 GFLOPs 弱・約 7.6 ms。**「関心点のない場所への無駄打ち」を消す**のが効く。

### 疎な NRE 損失（dense → sparse の緩和）

記述子の学習には **NRE（Neural Reprojection Error）損失**——「正解で対応するはずの点同士は記述子が一致、非対応は不一致」を交差エントロピーで効かせる——がよく使われるが、これは**密な記述子マップ前提**だった。SDDH は密マップを作らないので使えない。そこで著者は、密な確率マップの代わりに**疎な確率ベクトル**（ある点 A の記述子と画像 B の全関心点記述子の類似度を softmax）を作り、その上で交差エントロピーを取る形に**緩和**した。これで疎記述子でも NRE が使え、しかも**GPU メモリが大幅に減る**（密 11.1GB → 疎 3.2GB、表VIII）。全体損失は 再投影損失＋分散ピーク損失（点の鋭さ、ALIKE 由来）＋疎 NRE＋信頼性損失（R2D2 流、低テクスチャを抑制）の重みづけ和。

研究上の意義: ALIKED は [[image-matching]] の **front-end を「軽さ × 幾何不変性」の両立**で前進させた。「密マップは要らない、疎な点だけ変形記述子を組めばよい」という発想は、資源制約のある SLAM・モバイル視覚計測に直結する。[[methods/superglue]]/[[methods/lightglue]] のような matcher の前段として差し替えて使える。

## 実験結果と知見

front-end 同士の比較（mNN マッチャー＝相互最近傍で素朴にマッチ）。比較対象は D2-Net・LF-Net・[[methods/superpoint]]・R2D2・ASLFeat・DISK・ALIKE。3 サイズ（T(16) 超軽量 / N(16) バランス / N(32) 高性能）を学習（[[datasets/megadepth]]＋ホモグラフィデータ）。

- **超軽量・高速**: ALIKED-T(16) はわずか **0.192M params・1.37 GFLOPs・125.87 FPS**。GFLOPs は全比較手法中で最小。
- **ホモグラフィ画像マッチング（[[datasets/hpatches]]）**: 最重要指標 MHA@3（ホモグラフィ精度）で ALIKED-T(16) が **78.70%** と最高（DISK は MMA 最高だが MHA は劣る）。「マッチ数の多さより、推定変換の正しさ」で勝つ。
- **ステレオ姿勢推定・3D 復元（IMW ベンチ）**: ステレオで ALIKED-N(16) が DISK を Rep/mAA で上回る。多視点復元は DISK がマッチ数で勝るが、**PPC（コストあたり性能＝mAA/GFLOPs）は ALIKED-T(16) が既存最良 ALIKE-N の約 6 倍**。
- **FM-Bench（TUM/KITTI/T&T/CPC）**: 総合で ALIKED-N(32) が最良、ALIKED-N(16) は TUM・T&T で最高 Recall。
- **視覚的再位置推定（Aachen Day-Night）**: ALIKED-N(32) が最良。ALIKED-T(16) は記述子わずか 64 次元でも他手法を上回る。
- **変形不変性（図6,7）**: 回転拡張版 ALIKED-N(16,rot) が回転に最強。SDDH のサンプル位置が、対応点で同じ局所構造に注目し、回転・スケールに追従するのを可視化（図7）。
- **アブレーション**: 平均プーリング+SELU → 後ろ 2 ブロックに DCN（2xDCN, わずか +0.1 GFLOPs で大きく改善）→ 深いスコアヘッド SH3 → SDDH（K=3, M=16）と、段階的に効く。M を 16 超に増やしても伸びは限界的。

## 限界・批判的視点

- **スケール＋視点の大差に弱い**: 両方同時に大きく変わると失敗しやすい（図8）。SDDH の変形位置推定が 1 層だけで、変形のモデル化能力に限界。著者は「mNN でなく学習マッチャー（[[methods/superglue]]/[[methods/lightglue]]）を併用すれば緩和」と示唆。
- **疎 NRE は密 NRE にやや劣る**: メモリと引き換えに精度を少し犠牲（解像度を 480→800 に上げて補償）。
- **検出器ベースの根本限界**: 低テクスチャでは点が出ない／テクスチャ偏在シーン（TUM の一部）では点が片寄って幾何制約を張れず基本行列推定に失敗。
- **モバイル非最適**: 格子サンプリングと 32bit 浮動小数記述子はモバイル向きでない（著者の今後の課題）。
- **mNN 前提の評価**: 学習マッチャーとの組み合わせは評価範囲外（純 front-end 性能に限定）。
- 厳密には IEEE TIM（計測系ジャーナル）の論文で、視覚計測（visual measurement）応用を強く意識。

## 用語と略称

- **front-end** = 画像→（関心点＋記述子）の抽出段。matcher・SfM の前段
- **SDDH** = Sparse Deformable Descriptor Head（疎な変形記述子ヘッド、本論文の中核）
- **DCN** = Deformable Convolution Network（オフセットを学習する変形畳み込み）
- **DMH / SMH** = Descriptor Map Head / Score Map Head（密記述子マップ／スコアマップを出すヘッド）
- **DKD** = Differentiable Keypoint Detection（微分可能関心点検出、ALIKE 由来）
- **NRE** = Neural Reprojection Error（再投影確率とマッチ確率を一致させる損失）
- **MMA / MHA / MS / Rep** = 平均マッチング精度 / 平均ホモグラフィ精度 / マッチングスコア / 再現性
- **mAA** = mean Average Accuracy（姿勢誤差閾値での平均精度）、**PPC** = Performance Per Cost（mAA/GFLOPs）
- **mNN** = 相互最近傍マッチャー、**GFLOPs / FPS** = 演算量 / フレームレート
- **DISK / R2D2 / ASLFeat / D2-Net / LF-Net / ALIKE** = 比較対象の学習 front-end（本文言及）
- **SfM** = Structure-from-Motion（→ [[structure-from-motion]]）、**SLAM** = 自己位置推定と地図構築の同時実行

## 関連ページ

- 上位概念: [[image-matching]]
- 手法ページ: [[methods/aliked]]（本手法の詳細）・[[methods/superpoint]]（同類の先行 front-end）
- 後段で組み合わせる matcher: [[methods/superglue]] ・ [[methods/lightglue]]
- データセット: [[datasets/hpatches]]（評価）・[[datasets/megadepth]]（学習）・[[datasets/kitti]]（未作成, FM-Bench）・[[datasets/tanks-and-temples]]（未作成, FM-Bench）
- 関連概念: [[structure-from-motion]]（未作成、下流タスク）
- 全体像: [[overview]]
