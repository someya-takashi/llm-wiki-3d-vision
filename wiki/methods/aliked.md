---
type: method
aliases: [ALIKED, ALIKE]
tags: [image-matching, interest-point-detection, descriptor, front-end, deformable-convolution, efficiency, sparse]
concepts:
  - "[[image-matching]]"
related:
  - "[[methods/superpoint]]"
  - "[[methods/lightglue]]"
sources:
  - "[[sources/2023-aliked]]"
year: 2023
updated: 2026-06-03
---

# ALIKED

**ALIKED**（Zhao ら, Beihang University, IEEE TIM 2023）は、1 枚の画像から関心点と記述子を出す**学習ベースの front-end**（[[methods/superpoint]]・DISK・R2D2 と同類）。核心は **Sparse Deformable Descriptor Head（SDDH）**で、密な記述子マップを作らず**疎な関心点ごとに変形（deformable）記述子を組む**ことで、幾何変形に強い記述子を桁違いに軽く抽出する。[[image-matching]] の検出器ベース系譜の front-end 側の効率化を進めた手法。詳細な背景・実験・限界は要約 [[sources/2023-aliked]] に、全文訳は [[translations/2023-aliked]] にある。

## 位置づけ

[[image-matching]] の **front-end（検出＋記述）系譜**の一手法。同著者の前作 **ALIKE**（軽量・微分可能関心点検出 DKD）を土台に、変形記述子と効率化を加えたのが ALIKED。

| 段 | 手法 | 役割 |
|---|---|---|
| front-end | [[methods/superpoint]] / R2D2 / DISK / ALIKE / **ALIKED** | 画像→（関心点＋記述子） |
| matcher | [[methods/superglue]] / [[methods/lightglue]] | 抽出済み点を対応づけ |
| 検出器フリー（対比） | [[methods/loftr]] | 検出を廃した密マッチャー |

ALIKED は SuperPoint 等と差し替え可能な front-end で、後段に mNN（相互最近傍）でも [[methods/lightglue]] のような学習マッチャーでも繋げられる。

## 仕組み

- **特徴符号化＋集約**: 4 ブロックの CNN（後ろ 2 ブロックに DCN を入れ幾何不変性を付与、ReLU の代わりに SELU）で多スケール特徴を抽出し、上方サンプリングで集約。
- **関心点検出**: スコアマップヘッド（SMH）＋ **微分可能関心点検出（DKD）**（NMS→softargmax でサブピクセル化、ALIKE 由来）。
- **SDDH（本手法の心臓部）**: 各関心点の K×K パッチから **M 個の変形サンプル位置**を推定 → そこで支持特徴を双線形サンプリング → convM で 1 本の記述子に集約。DCN を「密マップ・固定格子」から「疎な点・任意 M 位置」へ作り変えたもの。M は任意正整数で性能/計算量を調整可能。**関心点のない場所への無駄畳み込みを消す**ことで、密な記述子マップ方式（DMH）より桁違いに軽い。
- **学習**: 再投影損失＋分散ピーク損失（ALIKE 由来）＋**疎な NRE 損失**（密な記述子マップを使えないため、疎な確率ベクトルの交差エントロピーに緩和。GPU メモリ大幅減）＋信頼性損失（R2D2 流、低テクスチャ抑制）。学習データは [[datasets/megadepth]]＋ホモグラフィデータ。

3 サイズ: T(16) 超軽量（0.192M params, 126 FPS）/ N(16) バランス / N(32) 高性能。数式・全実験表は [[sources/2023-aliked]] / [[translations/2023-aliked]] を参照。

## 強みと弱み

**強み**: 極めて軽量・高速（PPC で既存最良 ALIKE-N の約 6 倍）／変形記述子で幾何変化に強い／ホモグラフィ精度 MHA・視覚的位置推定で SOTA 級／[[datasets/hpatches]]・IMW・Aachen で好成績／SuperPoint と差し替え可能。

**弱み**: スケール＋視点の大差同時には弱い（SDDH の変形推定が 1 層）／疎 NRE は密 NRE にやや劣る（解像度で補償）／検出器ベースゆえ低テクスチャやテクスチャ偏在で破綻／32bit 記述子・格子サンプリングはモバイル非最適。著者は「学習マッチャー（[[methods/superglue]]/[[methods/lightglue]]）併用」で大変化への頑健性を補えると示唆。

## 関連ページ

- 上位概念: [[image-matching]]
- 同類の先行 front-end: [[methods/superpoint]]
- 後段の matcher: [[methods/lightglue]] ・ [[methods/superglue]]
- 検出器フリーの対比: [[methods/loftr]]
- 原典: [[sources/2023-aliked]] ・ [[translations/2023-aliked]]
- 学習・評価データ: [[datasets/megadepth]] ・ [[datasets/hpatches]]
