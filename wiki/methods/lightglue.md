---
type: method
aliases: [LightGlue]
tags: [image-matching, detector-based, deep-matcher, transformer, attention, adaptive-computation, efficiency]
concepts:
  - "[[image-matching]]"
related:
  - "[[methods/superglue]]"
  - "[[methods/superpoint]]"
  - "[[methods/aliked]]"
  - "[[methods/loftr]]"
  - "[[methods/efficient-loftr]]"
sources:
  - "[[sources/2023-lightglue]]"
year: 2023
updated: 2026-06-03
---

# LightGlue

**LightGlue**（Lindenberger・Sarlin・Pollefeys, ETH/Microsoft, ICCV 2023）は、[[methods/superglue]] の設計を全面的に見直して**より速く・正確で・学習しやすく**した深層マッチャー。問題の難しさに応じて推論コストを変える **適応計算（adaptive depth & width）** が最大の特徴で、SuperGlue の drop-in 置き換えとして使える。[[image-matching]] の検出器ベース系譜の現実的な到達点。詳細な背景・実験・限界は要約 [[sources/2023-lightglue]] に、全文訳（appendix 含む）は [[translations/2023-lightglue]] にある。

## 位置づけ

[[methods/superglue]] の事実上の後継（著者 Sarlin が共通）。検出器ベース系譜は次のように進んだ。

| 役割 | 手法 | 要点 |
|---|---|---|
| front-end（検出＋記述） | [[methods/superpoint]] (2018) | 自己教師ありで点と記述子 |
| middle-end matcher | [[methods/superglue]] (2020) | GNN＋attention＋Sinkhorn 最適輸送 |
| middle-end matcher（高速版） | **LightGlue (2023)** | SuperGlue を作り直し、適応計算で高速・易学習 |
| 検出器フリー（対比） | [[methods/loftr]] (2021) | 検出を廃した密マッチャー |

実務では「[[methods/superpoint]] ＋ LightGlue」が SuperPoint＋SuperGlue を置き換える定番になりつつある。

## SuperGlue から変えた点

| | [[methods/superglue]] | LightGlue |
|---|---|---|
| 位置符号化 | 絶対位置を最初に 1 回 | **相対（rotary）を各自己注意層で**注入 |
| 割当ヘッド | dustbin ＋ Sinkhorn（最適輸送、重い） | **similarity × matchability に分離**（軽い double-softmax） |
| 教師信号 | 最終層のみ | **各層で予測・教師づけ（deep supervision）** |
| 計算量 | 入力難易度に無関係・固定 | **適応的**（early-exit＋点枝刈り） |
| 学習 | 不安定・高コスト（7 日超） | 高速収束（2 GPU 日で SuperGlue 超え） |

## 仕組み

- **バックボーン**: $L=9$ 層、各層 = 自己注意（同一画像内）＋相互注意（画像間）。自己注意は相対位置を回転で注入、相互注意は**双方向（bidirectional）**で類似度を一度だけ計算（20% 高速化）。d=256・4 ヘッド。
- **対応予測ヘッド**: 点対の **類似度スコア S** と各点の **マッチ可能性 σ（相手を持つ確率）** を別々に出し、`Pᵢⱼ = σᵢᴬ σⱼᴮ · softmax列(S) · softmax行(S)` で部分割当に。相互最近傍＋学習インライア分類器の融合に相当し、Sinkhorn 不要。
- **適応的な深さ（early-exit）**: 各層末で信頼度 c を見て、割合 α=95% が確信的なら推論停止。簡単な対ほど早く止まる（易しい対は平均 4.7 層）。
- **適応的な幅（point pruning）**: 確信的にマッチ不可能な点（c 高・σ 低）を後続層から除外。O(N²) の注意で N を減らすので効く。

数式・全実験表・付録は [[sources/2023-lightglue]] / [[translations/2023-lightglue]] を参照。

## 強みと弱み

**強み**: SuperGlue 同等以上の精度を 2〜4 倍高速・低メモリで／学習が速く安定（数 GPU 日）／difficulty-adaptive で SLAM・大規模 [[structure-from-motion]] に好適／SuperPoint・SIFT・DISK いずれの front-end でも可／drop-in 置き換え。

**弱み**: 検出器ベースゆえ低テクスチャで点が出ないと弱い（[[methods/loftr]] 系の領分）／密対応は扱わない／最高精度では密マッチャーに僅差で及ぶことがある（MegaDepth-1800 で LoFTR が AUC@5° 約 +2%）／適応閾値はタスク依存のノブ／反復テクスチャ物体で誤マッチの失敗例。

## 関連ページ

- 上位概念: [[image-matching]]
- 直接の前身・比較: [[methods/superglue]]
- 標準 front-end: [[methods/superpoint]]
- 検出器フリーの対比: [[methods/loftr]]
- 原典: [[sources/2023-lightglue]] ・ [[translations/2023-lightglue]]
- 学習・評価データ: [[datasets/megadepth]] ・ [[datasets/hpatches]]
