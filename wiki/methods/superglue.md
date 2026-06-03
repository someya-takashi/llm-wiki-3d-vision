---
type: method
aliases: [SuperGlue]
tags: [image-matching, detector-based, graph-neural-network, attention, optimal-transport, sinkhorn, middle-end]
concepts:
  - "[[image-matching]]"
related:
  - "[[methods/lightglue]]"
  - "[[methods/loftr]]"
  - "[[methods/superpoint]]"
sources:
  - "[[sources/2020-superglue]]"
year: 2020
updated: 2026-06-03
---

# SuperGlue

**SuperGlue**（Sarlin ら, CVPR 2020）は、2 枚の画像の**検出済みキーポイント集合**を入力に、対応の発見と非対応点の棄却を同時に学習する**検出器ベース（detector-based）**の特徴マッチャー。検出器（front-end）と SfM/SLAM（back-end）の間に挟む**学習可能な middle-end** という位置づけを打ち出した、[[image-matching]] の代表手法。詳細な背景・実験・限界は要約ページ [[sources/2020-superglue]] に、全文訳は [[translations/2020-superglue]] にある。本ページは仕組みと位置づけを俯瞰する。

## 位置づけ

[[image-matching]] の **検出器ベース系譜**（SIFT/ORB → 学習検出器 SuperPoint → 賢いマッチング）の到達点。それまで最近傍探索＋手作りヒューリスティクス（比率テスト・相互チェック・RANSAC）に委ねられていた「マッチング過程そのもの」を、初めて**エンドツーエンドの学習可能な最適化**に置き換えた。標準の front-end は [[methods/superpoint]]（疎で再現性のある点を出す）。

直接の後継 [[methods/lightglue]]（2023, 著者 Sarlin 共通）は、本手法の設計を作り直し、**相対位置符号化・Sinkhorn 廃止（similarity × matchability に分離）・各層 early-exit による適応計算**で 2〜4 倍高速・学習容易にした drop-in 置き換え。一方 [[methods/loftr]] は、SuperGlue の **自己注意・相互注意でメッセージパッシングする発想を継承しつつ、検出器そのものを外した（detector-free）**。違いは下表のとおり。

| | SuperGlue (2020) | [[methods/loftr]] (2021) |
|---|---|---|
| 入力 | 検出済みキーポイント（疎） | 画像そのもの（CNN 密特徴） |
| 検出器 | 必要（detector-based） | 不要（detector-free） |
| 出力 | 疎な割当 | 準密（semi-dense）マッチ |
| 低テクスチャ耐性 | 検出器が点を出せず弱い | 大域受容野で強い |
| 共通点 | self / cross attention でメッセージパッシング | 同左（LoFTR が継承） |

## 仕組み（2 部品）

1. **注意グラフニューラルネットワーク（Attentional GNN）**: 各点を「記述子 d ＋ 位置 p を MLP 埋め込み」で初期化（キーポイントエンコーダ）。両画像の全点を 1 つの多重グラフ（multiplex graph）に置き、**自己辺（同一画像内）と相互辺（画像間）**を交互に通す L=9 層のメッセージパッシングで、各点に文脈と相手画像の情報を取り込んだマッチング記述子 f を作る。集約は self / cross attention（Q・K の類似度で V を重みづけ）。
2. **最適マッチング層（Optimal Matching Layer）**: f の内積でスコア行列を作り、**dustbin**（対応を持たない点を吸収する拡張行/列）を足し、**Sinkhorn アルゴリズム**（行・列正規化を T=100 反復）で**最適輸送＝部分割当**を解く。Sinkhorn は二部マッチングのハンガリアン法の微分可能版。

学習は割当の**負の対数尤度**で、正解対応は姿勢＋深度（屋内 [[datasets/scannet]]）やホモグラフィから生成。GNN もマッチング層も微分可能なため、精度と再現率を同時に最適化できる。D=256、12M params、GTX 1080 で 69 ms（15 FPS）。

## 強みと弱み

**強み**: マッチング過程を学習し、全候補に作用して比率テストの最大 10 倍の正しいマッチを生成／dustbin で遮蔽・検出失敗を優雅に棄却／SIFT・SuperPoint どちらでも改善／屋内外の姿勢推定・視覚的位置推定で当時 SOTA（[[sources/2020-superglue]] 参照）。

**弱み**: **検出器依存**ゆえ低テクスチャ・反復パターンで点が出ないと破綻（[[methods/loftr]] が突いた弱点）／疎マッチのみで密対応は扱えない／全点間注意は O(N²) で多点では重い／学習が不安定・高コスト／教師信号に正解姿勢・深度が必要。後者 2 つ（重さ・学習難）は後継 [[methods/lightglue]] が適応計算と軽量ヘッドで解消した。

## 関連ページ

- 上位概念: [[image-matching]]
- 直接の後継（高速版）: [[methods/lightglue]]
- 検出器フリーの対比: [[methods/loftr]]
- 標準 front-end: [[methods/superpoint]]
- 原典: [[sources/2020-superglue]] ・ [[translations/2020-superglue]]
- 学習・評価データ: [[datasets/scannet]] ・ [[datasets/megadepth]]
