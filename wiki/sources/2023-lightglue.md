---
type: source
source_path: raw/articles/LightGlue_ Local Feature Matching at Light Speed.md
source_kind: paper
title: "LightGlue: Local Feature Matching at Light Speed"
authors: [Philipp Lindenberger, Paul-Edouard Sarlin, Marc Pollefeys]
year: 2023
venue: ICCV 2023
ingested: 2026-06-03
tags: [image-matching, detector-based, deep-matcher, transformer, attention, adaptive-computation, efficiency]
translation: "[[translations/2023-lightglue]]"
---

# LightGlue: 光速の局所特徴マッチング

> 原典: [[translations/2023-lightglue]] ・ `raw/articles/LightGlue_ Local Feature Matching at Light Speed.md`（arXiv:2306.13643）
> 著者・年・会議: Philipp Lindenberger, Paul-Edouard Sarlin, Marc Pollefeys（ETH Zurich / Microsoft MR & AI Lab）・2023・ICCV 2023
> コード: github.com/cvg/LightGlue

## 一言まとめ

[[methods/superglue]] の設計を一つひとつ見直し、**より速く・より正確で・はるかに学習しやすくした**深層マッチャー。最大の特徴は **問題の難しさに応じて計算量を動的に変える（adaptive）** こと――マッチしやすい画像対は早い層で推論を打ち切り、明らかにマッチしない点は早期に枝刈りする。SuperGlue の **drop-in 置き換え**として使え、SuperGlue 著者（Sarlin）自身による事実上の後継。

## 背景と問題意識

[[methods/superglue]]（2020）は「2 枚の画像を同時に見て、対応づけと棄却を Transformer で同時学習する」という深層マッチャーのパラダイムを確立し、[[image-matching]] の検出器ベース系譜を一変させた。だが 3 つの実務的な弱点を残した。

1. **遅い・重い**: 全点間の注意が点数 N に対し O(N²)。追跡（低遅延）や大規模 3D 復元（大量処理）には重い。
2. **学習が難しい**: 初期 Transformer 由来で学習が不安定・高コスト。多くの研究者には再現困難で、後続研究（SGMNet, ClusterGNN 等）は本家 SuperGlue の精度に届かなかった。
3. **計算が問題の難易度に無頓着**: 簡単な対も難しい対も同じ計算量を使う。

一方この間に、Transformer 自体は言語・視覚で大きく進歩した（相対位置符号化、early-exit による適応計算、効率的 attention など）。LightGlue は**これらの新しい知見を 2D 特徴マッチングに移植**し、SuperGlue を作り直す。

> 用語補足: **deep matcher（深層マッチャー）** = 検出済みの局所特徴対を入力に、対応づけと外れ値棄却を学習する深層ネット（[[methods/superglue]] が嚆矢）。**adaptive computation（適応計算）** = 入力の難易度に応じて使う層数・計算量を変える仕組み。**covisible（共可視）** = 2 枚の画像の両方に写っている領域。

## 提案手法 / 主張

入力は SuperGlue と同じく「検出済みの点（位置 p ＋記述子 d）」の 2 集合（front-end は [[methods/superpoint]]・SIFT・DISK のいずれでも可）。$L=9$ 層のスタックで、各層が **自己注意＋相互注意** で各点の状態を更新する。

<figure>

![](../../raw/assets/2023-lightglue/x4.png)

<figcaption>図3（再掲）: LightGlue の構成。各層 = self attention（同一画像内）＋ cross attention（画像間）で記述子に文脈を足し、信頼度分類器 c が「もう停止してよいか（exit?）」を判断。停止しないなら確信的にマッチ不可能な点を枝刈り（Pruning）。確信状態に達したら、類似度（similarity）×マッチ可能性（matchability）で割当（assignment）を出す。</figcaption>
</figure>

SuperGlue から変えた要点（要約ページなので俯瞰、詳細は手法ページ [[methods/lightglue]]）。

- **相対位置符号化（rotary encoding）**: SuperGlue は絶対位置を最初に 1 回だけ足し、層を経るうちに位置情報を忘れがちだった。LightGlue は **各自己注意で相対位置を回転として注入**。画像間でも比較可能で、深い層の精度が上がる。「同じ正対平面上の点はカメラ並進で同じだけ動く＝相対位置が不変」という射影幾何の性質に合う。
- **予測ヘッドの刷新（Sinkhorn 廃止）**: SuperGlue は dustbin ＋ Sinkhorn（最適輸送の反復、計算・メモリ高価）で割当を解いた。LightGlue は **類似度（similarity, 点対スコア）と マッチ可能性（matchability, 各点が相手を持つ確率 σ）を分離**し、`P = σᵢ σⱼ × softmax(行) × softmax(列)` で割当を作る。「相互最近傍探索 ＋ 学習インライア分類器の優雅な融合」で、Sinkhorn よりはるかに軽い。
- **深い教師信号（deep supervision）＋ 適応的な深さ（adaptive depth）**: 軽いヘッドのおかげで**各層で割当を予測・教師づけ**できる。各層末で信頼度 c を見て、十分な割合の点が確信的なら **early-exit（早期停止）**。簡単な対ほど早く止まる。
- **適応的な幅（adaptive width）= 点の枝刈り**: 停止しない場合も、「確信的にマッチ不可能」な点を後続層の入力から外す。注意が O(N²) なので、N を減らすと大きく効く。

<figure>

![](../../raw/assets/2023-lightglue/x5.png)

<figcaption>図4（再掲）: 点の枝刈り。文脈を集約するうちに、共可視でない領域の点（赤）が早期にマッチ不可能と分かり除外される。非再現的な点も後の層で順次除外され、探索空間（青）が縮んで良いマッチを高速に見つける。</figcaption>
</figure>

研究上の意義: LightGlue は「深層マッチャーは重く学習困難」という SuperGlue 以来の通念を覆し、**精度・速度・学習しやすさを同時に改善**した。とりわけ **入力の難易度に推論コストを合わせる**設計は、SLAM・大規模 SfM（[[structure-from-motion]]）のような遅延・スループット制約の強い実応用に直結する。[[image-matching]] の検出器ベース系譜の現実的な到達点で、SuperPoint+LightGlue は SuperPoint+SuperGlue を置き換える定番になりつつある。

## 実験結果と知見

front-end は主に [[methods/superpoint]]（SIFT・DISK も）。比較は SuperGlue・SGMNet（疎）、LoFTR・MatchFormer・ASpanFormer（[[methods/loftr]] 系の密マッチャー）。

- **ホモグラフィ推定（[[datasets/hpatches]]）**: 疎マッチャー中で最高精度（P 88.9）。DLT（軽い最小二乗解）でも高精度で、粗い 5px 閾値では疎なのに LoFTR を上回る。
- **相対姿勢推定（[[datasets/megadepth]]-1500）**: SuperPoint+LightGlue が SuperGlue 同等以上の AUC を **30% 速く**（44 ms 対 70 ms）。LO-RANSAC を丁寧に調整すると、5〜11 倍遅い一部の密マッチャー（LoFTR/MatchFormer）をも上回る。適応版は **SuperGlue の 2 倍超速い**（31 ms）。DISK+LightGlue は DISK 単体を大きく改善。
- **屋外視覚的位置推定（Aachen Day-Night）**: SuperGlue と同等精度で **2.5 倍速い**（optimized で 4 倍、最大 4096 点をリアルタイム）。
- **アブレーション（表4）**: SuperGlue 比で +4% recall・+12% precision、かつ高速収束。matchability を外すと外れ値を弾けず精度激減／相対位置・各層への位置注入が効く／双方向相互注意は精度同等で 20% 高速／deep supervision で 5 層だけでも >90% recall。
- **適応性（表5）**: 易しい対は平均 4.7 層で停止（1.86 倍速）、難しい対は層を使うが重なりが小さい分だけ幅枝刈りが効く。全体で実行時間 −33%。
- **学習コスト（図5）**: 合成ホモグラフィ事前学習で 500 万対・2 GPU 日で SuperGlue 超え。SuperGlue は同等精度に 7 日超。
- **付録（appendix 込みで翻訳）**: IMC 2020/2021/2023 の SfM ベンチで SuperGlue を上回り 2.5 倍速（Appendix A）。SuperGlue の学習と重ならない MegaDepth-1800 split でも優位を確認（Appendix B）。early-exit は層を削るより信頼度 α を下げる方が時間-精度トレードオフで有利、本番は α=95%（Appendix C, 表11）。実装は L=9・d=256・4 ヘッド、FlashAttention・混合精度・勾配チェックポイント使用。

## 限界・批判的視点

- **検出器ベースの根本限界は継承**: 疎な検出点が前提なので、[[methods/superpoint]] 等が低テクスチャで点を出せなければマッチできない。密対応は扱わない（そこは [[methods/loftr]] 系の領分）。
- **密マッチャーに僅差で及ばない領域も**: MegaDepth-1800 では LoFTR が AUC@5° で約 2% なお上（LO-RANSAC）。最高精度を要する場面では密マッチャーが優位なことがある。
- **適応の閾値はタスク依存**: early-exit/枝刈りの閾値（α, β, λ）はトレードオフの調整ノブで、攻めると精度が落ちる。
- **失敗例**: 強いテクスチャの反復物体（ゴミ箱など）を幾何構造より優先してマッチしてしまう（Appendix B 図10）。
- **評価の公平性に注意**: RANSAC/MAGSAC の閾値を手法ごとに調整して報告（固定閾値の旧来比較とは前提が違う）。著者はこれを「マッチ自体を測るため」と説明。
- **2 視点前提**: 多視点を直接は解かない（下流の SfM/SLAM が担う）。

## 用語と略称

- **deep matcher** = 検出済み特徴対をマッチングする深層ネット（[[methods/superglue]] 系）
- **adaptive depth / width** = 層数（深さ）と残す点数（幅）を入力難易度で動的に変える機構
- **early-exit（早期停止）** = 確信できた時点で残り層をスキップ
- **matchability（マッチ可能性 σ）** = 各点が相手画像に対応を持つ確率。occlusion 点は σ→0
- **rotary / relative positional encoding** = 相対位置を回転で注入する符号化（RoPE 由来）
- **Sinkhorn / optimal transport** = SuperGlue の割当ソルバ。LightGlue は不使用（軽い double-softmax＋matchability に置換）
- **bidirectional attention** = 相互注意の類似度を一度だけ計算して 2 方向に再利用
- **DISK / SGMNet / ClusterGNN / ASpanFormer / MatchFormer** = 比較対象の特徴/マッチャー（本文言及のみ）
- **AUC / P / R** = 累積誤差曲線下面積 / 精度 / 再現率、**SfM** = Structure-from-Motion（→ [[structure-from-motion]]）

## 関連ページ

- 上位概念: [[image-matching]]
- 手法ページ: [[methods/lightglue]]（本手法の詳細）・[[methods/superglue]]（直接の前身・主要比較）・[[methods/superpoint]]（標準 front-end）・[[methods/loftr]]（密マッチャー比較対象）
- データセット: [[datasets/hpatches]] ・ [[datasets/megadepth]]
- 関連概念: [[structure-from-motion]]（未作成、主要な下流応用）
- 全体像: [[overview]]
