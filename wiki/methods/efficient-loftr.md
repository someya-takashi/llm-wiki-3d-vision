---
type: method
aliases: [Efficient LoFTR]
tags: [image-matching, detector-free, semi-dense, transformer, efficiency, aggregated-attention]
concepts:
  - "[[image-matching]]"
related:
  - "[[methods/loftr]]"
  - "[[methods/lightglue]]"
sources:
  - "[[sources/2024-efficient-loftr]]"
year: 2024
updated: 2026-06-03
---

# Efficient LoFTR

**Efficient LoFTR**（Wang ら, 浙江大学＝LoFTR と同じ研究室, CVPR 2024）は、検出器フリーの準密マッチャー **[[methods/loftr]] を作り直して約 2.5 倍高速化しつつ精度も上げた**後継。**準密なのに疎マッチャー [[methods/lightglue]] を速度で上回る**ほど速く、検出器フリーの低テクスチャ耐性を保ったまま大規模・低遅延用途に届くようにした。[[image-matching]] の検出器フリー系の効率面の到達点。詳細な背景・全実験・限界は要約 [[sources/2024-efficient-loftr]] に、全文訳（appendix 含む）は [[translations/2024-efficient-loftr]] にある。

## 位置づけ

[[image-matching]] の検出器フリー（準密）系譜で、[[methods/loftr]] の直接の後継。LoFTR→Efficient LoFTR の高速化は、疎側の [[methods/superglue]]→[[methods/lightglue]] に対応する。

| 役割 | 疎（detector-based） | 検出器フリー（semi-dense） |
|---|---|---|
| 初代 matcher | [[methods/superglue]] (2020) | [[methods/loftr]] (2021) |
| 高速版 | [[methods/lightglue]] (2023) | **Efficient LoFTR (2024)** |

LoFTR と同じ粗から細へのパイプラインを踏襲しつつ、各段を効率化した。

## 仕組み（LoFTR から変えた点）

| | [[methods/loftr]] | Efficient LoFTR |
|---|---|---|
| バックボーン | 重い多分枝 ResNet | **RepVGG**（推論時に単一分枝へ無損失変換） |
| 粗特徴の注意 | 全トークンに**線形注意** | **集約注意**（Conv/Pool でトークン間引き→素朴注意＋RoPE） |
| 粗マッチ | dual-softmax | 訓練は dual-softmax、**推論は省略可**（効率最適化版） |
| 細密精緻化 | パッチ全体で期待値（位置分散あり） | **2 段階相関**（MNN→3×3 小窓の期待値） |
| 位置符号化 | 絶対 | **2D RoPE**（相対、変換に頑健） |

- **集約注意**: 「隣接クエリの注意は似ている／注意重みは少数キーに集中」を利用し、クエリ側を Conv、キー側を MaxPool で 4×4 集約→**素朴注意**（線形注意より高表現力）。トークンが 1/s² になり高速。
- **2 段階相関**: MNN マッチ（分散なし・画素精度）→ 小窓の相関＋期待値（サブピクセル）で、LoFTR の位置分散を解消。

学習は [[datasets/megadepth]] で、粗＋細1（対数尤度）＋細2（L2）。数式・全表・付録は [[sources/2024-efficient-loftr]] / [[translations/2024-efficient-loftr]] を参照。

## 強みと弱み

**強み**: LoFTR より約 2.5 倍速くより高精度／準密で SP+LightGlue を速度超え（精度は上）／低テクスチャ・大視点変化に強い検出器フリーの利点を維持／RoPE で回転・スケールに頑健／低解像度でも競争力。大規模 SfM・画像検索・視覚的位置推定に好適。

**弱み**: 密マッチャー（ROMA/DKM）には精度で及ばない（特に屋内 ScanNet）／強い反復構造の曖昧シーンで失敗（大域意味文脈不足）／準密で完全な密対応ではない／LightGlue 流の早期停止は未導入（入れれば更に高速化余地）／訓練は屋外 MegaDepth のみ。

## 関連ページ

- 上位概念: [[image-matching]]
- 直接の前身: [[methods/loftr]]
- 比較・対応する疎側の高速版: [[methods/lightglue]] ・ [[methods/superglue]] ・ [[methods/superpoint]]
- 下流: [[structure-from-motion]]
- 原典: [[sources/2024-efficient-loftr]] ・ [[translations/2024-efficient-loftr]]
- 評価・学習データ: [[datasets/megadepth]] ・ [[datasets/scannet]] ・ [[datasets/hpatches]]
