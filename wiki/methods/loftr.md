---
type: method
aliases: [LoFTR, Local Feature TRansformer]
tags: [image-matching, detector-free, transformer, attention, coarse-to-fine, semi-dense]
concepts:
  - "[[image-matching]]"
related:
  - "[[methods/superglue]]"
  - "[[methods/efficient-loftr]]"
sources:
  - "[[sources/2021-loftr]]"
year: 2021
updated: 2026-06-03
---

# LoFTR（Local Feature TRansformer）

**LoFTR**（Local Feature TRansformer, 局所特徴 Transformer）は、2 枚の画像間の対応点を求める **局所特徴マッチング（[[image-matching]]）** の代表的な **検出器フリー（detector-free）** 手法。特徴点を一切検出せず、Transformer の自己注意・相互注意で画像全体の密な対応を粗から細へ（coarse-to-fine）求める。CVPR 2021。詳細な背景・実験・限界は要約ページ [[sources/2021-loftr]] に、全文訳は [[translations/2021-loftr]] にある。本ページは手法そのものの仕組みを俯瞰する。

## 位置づけ

[[image-matching]] の系譜は大きく次のように整理できる。

- **検出器ベース（detector-based）**: SIFT・ORB（手作り）、SuperPoint（学習ベース検出器）、検出済みの点をグラフ注意で対応づける [[methods/superglue]]。
- **検出器フリー（detector-free）**: 検出段階を捨て、画素単位の密な対応を直接出す。NCNet 系（4D コストボリューム＋近傍合意）、そして **LoFTR**。

LoFTR は [[methods/superglue]] の「自己注意・相互注意でメッセージパッシングする」発想を受け継ぎつつ、**検出器を外す**ことで、検出器が再現性のある点を置けない低テクスチャ・反復パターン領域の弱点を解消した。NCNet 系が局所的な近傍合意（neighborhood consensus）に留まったのに対し、LoFTR は Transformer の大域的受容野で**大域的合意（global consensus）**を狙う点が新しい。

## 仕組み（4 部品）

1. **局所特徴 CNN**: FPN（Feature Pyramid Network）付き ResNet-18 改で、粗レベル（1/8 解像度）と細レベル（1/2 解像度）の特徴マップを抽出。ダウンサンプリングで後段 Transformer の入力長を抑える。
2. **LoFTR モジュール**: 粗特徴を 1 次元化し位置符号化を一度だけ加え、**自己注意（同一画像内）と相互注意（2 画像間）を Nc=4 回交互**に通す。各位置の特徴が大域文脈と相手画像の情報を取り込み、「マッチしやすい」位置依存・文脈依存表現になる。注意は **線形 Transformer**（`φ(·)=elu(·)+1` で O(N²)→O(N)）で軽量化。
3. **微分可能マッチング層**: 変換特徴のスコア行列から、**最適輸送（OT）**または**デュアルソフトマックス（dual-softmax）**で信頼度行列を作り、閾値 θc=0.2 と相互最近傍（MNN）で粗マッチを選ぶ。
4. **粗から細へのモジュール**: 各粗マッチを細レベルの w×w（w=5）局所窓に展開し、中心ベクトルと窓内の相関からヒートマップを作り、期待値でサブピクセル位置を得る。

学習は粗レベル（信頼度行列への負の対数尤度）＋細レベル（不確実性で重みづけした L2）の和。正解対応はカメラ姿勢と深度から再投影で生成する（[[datasets/scannet]] 屋内・[[datasets/megadepth]] 屋外）。

<figure>

![](../../raw/assets/2021-loftr/x4.png)

<figcaption>図4（再掲）: 受容野の比較。(a) 畳み込みは離れた L–R を結ぶのに多層を積む必要があるが、(b) Transformer の注意は 1 層で画像全体を結べる。(c) 変換後の特徴を PCA で RGB 可視化すると、白い壁でも位置ごとに滑らかに色が変わり、位置依存表現が学習されていることが分かる。</figcaption>
</figure>

## 強みと弱み

**強み**: 低テクスチャ・反復パターン・大視点変化に強い／検出器の再現性問題を回避／屋内外の姿勢推定・視覚的位置推定で当時 SOTA（[[sources/2021-loftr]] 参照）。

**弱み**: 出力は 1/8 格子に縛られた**準密（semi-dense）**マッチ／高解像度では依然計算重め／学習に正解姿勢・深度が必要。これらは後続の密マッチング・効率化研究が取り組む課題。とりわけ**計算の重さ**は、同じ研究室の後継 [[methods/efficient-loftr]]（2024）が集約注意と 2 段階相関で約 2.5 倍高速化し、準密なのに疎の [[methods/lightglue]] を速度で上回ることで解消した。

## 関連ページ

- 上位概念: [[image-matching]]
- 比較・着想元: [[methods/superglue]]
- 高速・高精度な後継: [[methods/efficient-loftr]]
- 原典: [[sources/2021-loftr]] ・ [[translations/2021-loftr]]
- 学習・評価データ: [[datasets/scannet]] ・ [[datasets/megadepth]]
