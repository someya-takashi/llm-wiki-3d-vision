---
type: method
aliases: [SuperPoint, MagicPoint]
tags: [image-matching, interest-point-detection, descriptor, self-supervised, homographic-adaptation, fully-convolutional, front-end]
concepts:
  - "[[image-matching]]"
related:
  - "[[methods/superglue]]"
  - "[[methods/lightglue]]"
  - "[[methods/aliked]]"
  - "[[methods/loftr]]"
sources:
  - "[[sources/2018-superpoint]]"
year: 2018
updated: 2026-06-03
---

# SuperPoint

**SuperPoint**（DeTone ら, Magic Leap, CVPRW 2018）は、1 枚の画像から**関心点の検出**と**記述子**を 1 つの全畳み込み CNN で同時に出す、学習ベースの **front-end（特徴抽出器）**。[[image-matching]] の「検出 → 記述」段を深層学習化した定番で、**自己教師あり（Homographic Adaptation）**で学習するのが核心。詳細な背景・実験・限界は要約 [[sources/2018-superpoint]] に、全文訳（appendix 含む）は [[translations/2018-superpoint]] にある。

## 位置づけ

[[image-matching]] の検出器ベース系譜で、**SIFT/ORB（手作り）の置き換えとなる学習ベース検出器＋記述子**。後段のマッチングは本論文では最近傍＋RANSAC のままで、その**マッチング段を学習化したのが [[methods/superglue]]**（SuperPoint をそのまま front-end に使う）。さらに検出器自体を外したのが [[methods/loftr]]。3 手法の関係は次のとおり。

| 役割 | 手法 | 何を学習するか |
|---|---|---|
| front-end（検出＋記述） | **SuperPoint (2018)** | 関心点と記述子（自己教師） |
| middle-end（マッチング） | [[methods/superglue]] (2020) | 対応づけ＋棄却（GNN＋最適輸送） |
| middle-end（高速版） | [[methods/lightglue]] (2023) | SuperGlue を作り直し適応計算で高速化 |
| 検出器フリー matcher | [[methods/loftr]] (2021) | 検出を廃し画像対の準密対応 |

SuperPoint は SuperGlue・LightGlue の標準 front-end で、「SP+SuperGlue」「SP+LightGlue」として一体評価される定番の組み合わせ。後発の front-end には R2D2・DISK・[[methods/aliked]]（疎な変形記述子で軽量・幾何不変）などがあり、いずれも SuperPoint を差し替える候補。

## 仕組み

- **共有エンコーダ＋2 ヘッド**: VGG 風エンコーダで 1/8 解像度（8×8 画素＝1 セル）に縮約。**関心点ヘッド**は各セル 65 チャネル（64 画素位置＋1 dustbin「点なし」）を softmax→reshape して点ヒートマップに。**記述子ヘッド**は準密グリッドを双三次補間＋L2 正規化して D=256 の固定長記述子に。アップ畳み込みを避けて 70 FPS（480×640, Titan X）。
- **二段学習**:
  1. **MagicPoint**: コーナー位置が曖昧でない合成図形（Synthetic Shapes）で検出器のみ事前学習。ノイズに強いが実画像で見逃し多。
  2. **Homographic Adaptation**: 実画像を多数のランダムホモグラフィでワープ→検出→元座標へ戻して平均集約。多視点合意で再現性を底上げし、自己教師の疑似正解ラベルを生成（$N_h=100$ で +21%）。
  3. 疑似正解＋合成ホモグラフィの正解対応で、検出損失（交差エントロピー）＋記述子損失（ヒンジ）を同時最適化。

詳細な数式・実験表・付録は [[sources/2018-superpoint]] / [[translations/2018-superpoint]] を参照。

## 強みと弱み

**強み**: 検出＋記述を 1 パス・実時間で／自己教師で人手ラベル不要／学習記述子が手作り（SIFT/ORB）を上回る／[[methods/superglue]] の理想的な front-end。「再現性だけ高い ORB はマッチングで負ける」という、検出器評価の重要な教訓も提示。

**弱み**: 出力は疎な点＋準密記述子で密対応は扱わない／自己教師の幾何前提がホモグラフィ（平面/遠景/純回転）に依存／学習で避けた極端な面内回転に弱い／検出器ベースゆえ低テクスチャで点が出ない（[[methods/loftr]] が突いた限界）。

## 関連ページ

- 上位概念: [[image-matching]]
- これを使う matcher: [[methods/superglue]]
- 検出器フリーの後継: [[methods/loftr]]
- 原典: [[sources/2018-superpoint]] ・ [[translations/2018-superpoint]]
- 評価データ: [[datasets/hpatches]]
