---
type: source
source_path: raw/papers/SuperGlue- Learning Feature Matching with Graph Neural Networks.pdf
source_kind: paper
title: "SuperGlue: Learning Feature Matching with Graph Neural Networks"
authors: [Paul-Edouard Sarlin, Daniel DeTone, Tomasz Malisiewicz, Andrew Rabinovich]
year: 2020
venue: CVPR 2020
ingested: 2026-06-03
tags: [image-matching, detector-based, graph-neural-network, attention, optimal-transport, sinkhorn, pose-estimation]
translation: "[[translations/2020-superglue]]"
---

# SuperGlue: グラフニューラルネットワークによる特徴マッチングの学習

> 原典: [[translations/2020-superglue]] ・ `raw/papers/SuperGlue- Learning Feature Matching with Graph Neural Networks.pdf`（arXiv:1911.11763）
> 著者・年・会議: Paul-Edouard Sarlin（ETH Zurich）, Daniel DeTone, Tomasz Malisiewicz, Andrew Rabinovich（Magic Leap）・2020・CVPR 2020
> コード: github.com/magicleap/SuperGluePretrainedNetwork

## 一言まとめ

すでに検出済みの 2 枚の画像のキーポイント集合を入力として受け取り、**「どの点とどの点が対応するか」と「どの点はそもそも対応相手がいないか（遮蔽・検出失敗）」を 1 つのネットワークで同時に学習・予測する**マッチャー。グラフニューラルネットワーク＋注意（attention）で文脈を読み、最後に最適輸送（optimal transport）として割当を解く。検出器（front-end）と SfM/SLAM（back-end）の間に挟む**学習可能な「middle-end」**という位置づけを打ち出し、屋内外の姿勢推定で当時の最先端を更新した。

## 背景と問題意識

[[image-matching]]（画像マッチング）の古典パイプラインは「検出 → 記述 → マッチング → 誤対応除去 → 幾何推定」の 5 段から成り、マッチング以降は **比率テスト（ratio test）・相互チェック・RANSAC** といった**手作りのヒューリスティクス**で処理されてきた。これらは経験則の寄せ集めで、脆く、画像対が持つ構造（1 点は相手画像で高々 1 対応しか持てない／一部の点は対応を持たない）を活かしきれない。

近年の学習ベース手法も、(a) より良い検出器・記述子を学ぶ（SuperPoint 等）か、(b) NN マッチ済みの対応をインライア/アウトライアに**分類**する（PointCN, OANet 等）に留まり、**マッチング過程そのもの**は固定の最近傍探索のままだった。分類系は割当の構造を無視し、視覚情報を捨ててしまう。

SuperGlue の問い直しは「**マッチングという過程自体をデータから学習する**」こと。3 次元世界の規則性（シーンはほぼ滑らか・静的なら全対応は単一のエピポーラ変換に従う・一部の姿勢は起こりやすい）を、画像対のエンドツーエンド学習で**事前知識（prior）**として獲得させる。

> 用語補足: **prior（事前知識）** = データを見る前にモデルが持つ「世界はこうなりやすい」という仮定。SuperGlue はこれを手で書く代わりに学習する。**front-end / back-end / middle-end** = SLAM の慣用で、front-end は画像から特徴を取る部分、back-end はバンドル調整・姿勢推定で地図を最適化する部分。SuperGlue はちょうどその中間（middle-end）に座るマッチャー。

## 提案手法 / 主張

SuperGlue は 2 つの大きなブロックから成る（原典 Figure 3 のアーキ図。本ページは画像なしで言葉で説明する）。

### ① 注意グラフニューラルネットワーク（Attentional GNN）

- **キーポイントエンコーダ**: 各点の視覚記述子 d と、位置 p（x, y と検出信頼度 c）を MLP で埋めたものを足し、1 本のベクトルにする。「見え方」と「どこにあるか」を一体で扱えるようにする位置エンコーダ。
- **多重グラフ（multiplex graph）＋メッセージパッシング**: 両画像の全キーポイントを 1 つの完全グラフのノードとし、2 種類の辺を張る。**自己辺（self, 同一画像内）**と**相互辺（cross, 画像間）**。層ごとに辺種を交互（奇数層=self、偶数層=cross）に切り替え、L=9 層で情報を伝播。
- **注意集約（self / cross attention）**: クエリ Q がキー K との類似度（Softmax）に応じてバリュー V を重みづけ平均する、Transformer 由来の注意。**自己注意**で同一画像内の文脈（顕著さ・自己相似・隣接）を、**相互注意**で相手画像の候補マッチを読む。「人間が 2 枚の画像を行ったり来たりして真のマッチを際立たせる」過程の模倣。出力は各点のマッチング記述子 f。

### ② 最適マッチング層（Optimal Matching Layer）

- **スコア行列**: マッチング記述子の内積でスコア行列 S（M×N）を作る。
- **dustbin（ごみ箱）**: 「対応相手がいない点」を明示的に受け止めるため、行と列を 1 本ずつ足して S を拡張する。遮蔽（occlusion）や検出失敗を**棄却**として優雅に扱える。
- **Sinkhorn アルゴリズム**: 拡張スコア行列に対し、行・列の正規化を T=100 回反復して**部分割当（partial assignment）**を得る。これはエントロピー正則化した**最適輸送**の解であり、二部マッチングのハンガリアン法の**微分可能版**。最後に dustbin を落として最終割当 P を取り出す。

学習は割当の**負の対数尤度（NLL）**を最小化。正解対応は姿勢＋深度（屋内）またはホモグラフィ（合成）から再投影で作り、対応を持たない点も明示的にラベルづけ。GNN もマッチング層も微分可能なので、記述子まで逆伝播でき、**精度（precision）と再現率（recall）を同時に最適化**する。

研究上の意義: SuperGlue は「**マッチングは学習可能な最適化問題である**」という枠組みを確立し、[[image-matching]] に **GNN ＋ attention ＋ 最適輸送**を持ち込んだ転換点。後続の [[methods/loftr]]（自己/相互注意の発想を継承しつつ、検出器そのものを外した検出器フリー手法）へ直接つながる。

## 実験結果と知見

SuperPoint（または SIFT）を front-end に用い、各種ベースライン（NN＋相互チェック/比率テスト/GMS、学習系の PointCN・OANet・NG-RANSAC）と比較。

- **ホモグラフィ推定（Oxford-Paris 由来の合成）**: AUC で SuperGlue 53.67(RANSAC)/65.85(DLT)、精度 90.7・再現率 98.3。対応が高品質なため、頑健化機構の無い最小二乗解 DLT が RANSAC を上回るほど。
- **屋内姿勢推定（[[datasets/scannet]]）**: SuperPoint+SuperGlue が AUC@5° 16.16・@20° 51.84 で、NN+OANet（11.76 / 43.85）等を大きく超える。比率テストの最大 10 倍の正しいマッチを生成（全候補に作用するため）。この **230M 学習対・1500 テスト対の広ベースライン設定**は後に LoFTR も踏襲する標準になった。
- **屋外姿勢推定（PhotoTourism/YFCC100M、学習は [[datasets/megadepth]]）**: SuperPoint+SuperGlue が AUC@10° 50.32、マッチ精度 **84.9%**。「局所特徴を糊づけ（glue）する」という名の由来。
- **視覚的位置推定（Aachen Day-Night）**: 少ないキーポイント数で当時 SOTA 級。
- **アブレーション**: 最適マッチング層だけでも NN を改善するが、利得の大半は GNN が説明。**相互注意・位置エンコーディングは強い性能に不可欠**、層を深くするほど精度向上。SuperPoint まで一緒に学習すると AUC@20° が 51.84→53.38 とさらに改善（エンドツーエンド適性）。
- **速度**: D=256、L=9 層（各 4 頭）、T=100。12M params、GTX 1080 で 69 ms（15 FPS）。

## 限界・批判的視点

- **検出器依存（detector-based）**: SuperGlue は「検出済みの点」を前提にするため、検出器が低テクスチャ・反復パターンで**再現性のある点を出せない**と、いくら賢くマッチしても対応は取れない。この弱点こそ後続の [[methods/loftr]] が「検出器を外す（detector-free）」ことで突いた点（[[sources/2021-loftr]] の図1 参照）。
- **疎マッチのみ**: 出力は検出されたキーポイント集合上の疎な割当で、密/準密な対応は扱えない。
- **計算量**: 全点間の自己/相互注意は点数に対して二次的（O(N²)）。グラフマッチングの厳密解（NP 困難）よりは桁違いに速いが、キーポイントが非常に多い（>数千）と重い。論文もグラフマッチング系を「>500 点で桁違いに遅い」として比較から除外している。
- **正解の姿勢・深度依存**: 教師信号に正解姿勢＋深度（[[datasets/scannet]] / [[datasets/megadepth]] が提供）かホモグラフィを要する。
- **front-end との結合**: SuperPoint と特に相性が良いと述べる一方、最良性能は両者の協調に依存する面がある。

## 用語と略称

- **GNN** = Graph Neural Network（グラフニューラルネットワーク。自己注意はその一種＝メッセージパッシングと見なせる）
- **MLP** = Multilayer Perceptron（多層パーセプトロン）
- **OT** = Optimal Transport（最適輸送。割当を「質量の最小コスト輸送」として解く枠組み）
- **Sinkhorn アルゴリズム** = 行・列正規化の反復で最適輸送を近似的に解く、微分可能な手続き
- **dustbin** = 対応を持たない点を吸収するための拡張行/列（ごみ箱）
- **NN** = Nearest Neighbor（最近傍。古典的なマッチング手段）
- **DLT** = Direct Linear Transform（直接線形変換。最小二乗のホモグラフィ解）
- **MS** = Matching Score、**P / R** = Precision / Recall、**AUC** = Area Under the Curve（誤差閾値までの累積曲線下面積）
- **SfM** = Structure-from-Motion（→ [[structure-from-motion]]）、**SLAM** = Simultaneous Localization and Mapping
- **front-end / middle-end / back-end** = 特徴抽出 / マッチング / 地図最適化 の各段

## 関連ページ

- 上位概念: [[image-matching]]
- 手法ページ: [[methods/superglue]]（本手法の詳細）・[[methods/loftr]]（自己/相互注意を継承した検出器フリー後継）
- 標準 front-end: [[methods/superpoint]]（未作成）
- データセット: [[datasets/scannet]]（屋内・評価）・[[datasets/megadepth]]（屋外・学習）
- 関連概念: [[structure-from-motion]]（未作成、下流タスク）
- 全体像: [[overview]]
