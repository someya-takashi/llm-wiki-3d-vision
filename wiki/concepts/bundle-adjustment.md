---
type: concept
aliases: [BA, Bundle Adjustment, バンドル調整, Dense Bundle Adjustment, DBA]
tags: [bundle-adjustment, structure-from-motion, slam, reprojection-error, nonlinear-optimization, multi-view-geometry]
related:
  - "[[structure-from-motion]]"
  - "[[simultaneous-localization-and-mapping]]"
  - "[[multi-view-stereo]]"
  - "[[image-matching]]"
  - "[[camera-calibration]]"
methods:
  - "[[methods/droid-slam]]"
  - "[[methods/dpvo]]"
sources:
  - "[[sources/2023-understanding-sfm]]"
  - "[[sources/2021-droid-slam]]"
  - "[[sources/2025-vggt]]"
updated: 2026-06-04
---

# Bundle Adjustment（BA, バンドル調整）

**Bundle Adjustment（BA, バンドル調整）**は、複数視点から復元したシーンについて、**全カメラの姿勢（位置・向き）と全 3D 点の座標を「再投影誤差（reprojection error）」の総和が最小になるように一括で精緻化する非線形最小二乗最適化**である。「bundle（束）」は、各 3D 点から各カメラの光学中心へ伸びる**光線の束**を指し、その束がぴたりと辻褄が合うようカメラと点を同時に調整する——という名前の由来になっている。

[[structure-from-motion]]（SfM, 複数視点画像からカメラ姿勢と疎な 3D 構造を同時推定する手法）と [[simultaneous-localization-and-mapping]]（SLAM, 逐次・リアルタイムに地図構築と自己位置推定を行う手法）の**両方に共通する数学的な核**であり、3D Vision の幾何パイプラインで「最後に全体を磨く」役割をほぼ必ず担う。

## 何を最小化するのか — 再投影誤差

BA を理解する鍵は**再投影誤差**にある。これは「推定した 3D 点を、推定したカメラ姿勢で各画像へ**投影し直した（re-project）**位置」と、「その画像で実際に観測された特徴点の位置」とのズレ（画素単位の距離）のことである。

- 3D 点 $X_j$、カメラ $i$ の姿勢・内部パラメータをまとめた射影関数 $\pi_i$、画像 $i$ 上の観測点 $x_{ij}$ とすると、最小化する目的関数は

$$ \min_{\{\text{カメラ}_i\},\,\{X_j\}} \sum_{i,j} \rho\!\left( \big\| \pi_i(X_j) - x_{ij} \big\|^2 \right) $$

- $\rho(\cdot)$ は**ロバスト損失（robust loss, 外れ値の影響を抑える関数。例: Huber）**で、誤マッチ（outlier）が解を引きずらないようにする。
- 直感的には、「**すべてのカメラと 3D 点を少しずつ動かして、見え方の食い違い（再投影のズレ）を全画像で同時に最小にする**」処理である。

入力となる「どの画像のどの点が同じ 3D 点か」という対応は、[[image-matching]]（画像間の対応点付け）が供給する。つまり BA は、image matching → 三角測量（triangulation, 複数視線の交点として 3D 点を求める）でできた**粗い初期復元を、幾何的に最も整合する解へ収束させる仕上げ段**にあたる。

## どう解くのか — 疎性を突いた非線形最適化

目的関数はカメラ姿勢と 3D 点について**非線形**なので、**Gauss-Newton 法**や **Levenberg-Marquardt 法（LM, Gauss-Newton と最急降下を内挿する定番ソルバ）**で反復的に解く。素朴には未知数が「カメラ数 × 6 自由度 ＋ 点数 × 3」と巨大になり、正規方程式の係数行列（ヘッセ行列 Hessian の近似）も巨大になる。

ここで効くのが**疎性（sparsity）**である。各 3D 点はそれを観測したカメラとしか関係しないため、ヘッセ行列は**ブロック対角＋疎**な構造を持つ。これを利用して **Schur 補元（Schur complement）**で点変数を消去し、カメラ変数だけの小さな問題に縮約してから疎 Cholesky 分解で解く——という定石で、大規模問題でも現実的な時間に収まる。古典実装（後述 COLMAP の Ceres Solver、g2o 等）はこの疎構造の活用が肝になっている。

> 用語補足: **local BA / global BA** = SLAM では計算量の都合で、直近のキーフレーム群だけを最適化する **local BA**（リアルタイム追跡用）と、ループ閉じ込み時などに全体を最適化する **global BA** を使い分ける。

## 既存 wiki との接続

- **[[structure-from-motion]] の最終段**: SfM 標準パイプライン「特徴抽出 → 特徴マッチング → 3D 復元（エピポーラ幾何・基礎行列・三角測量）→ **バンドル調整** → メッシュ化」の 4 段目。事実上の標準実装 COLMAP（[[methods/colmap]]、未作成）もコアに BA を持ち、[[datasets/megadepth]] の正解姿勢・深度はこの COLMAP-SfM ＝ BA を回して生成されている。
- **[[simultaneous-localization-and-mapping]] の共通核**: 間接法 SLAM（ORB-SLAM3 等）は特徴点の再投影誤差を、直接法（DSO 等）は測光誤差を最適化するが、いずれも「姿勢と構造を一括最適化する」骨格は BA である。
- **[[methods/droid-slam]]（2021）が BA を微分可能にした転換点**: 古典 BA は「頑健だが手続き的（学習しない）」だった。DROID-SLAM は**微分可能な Dense Bundle Adjustment（DBA）層**を再帰的更新に組み込み、各点の深度 1 変数だけを持たせてヘッセ行列のブロック対角性を保ちつつ、Gauss-Newton 更新を**ニューラルネットの一部として誤差逆伝播できる形**にした。これにより古典の幾何最適化と深層学習を一体で学習でき、深層 SLAM の精度・頑健性を一段引き上げた。続く [[methods/dpvo]]（2022, [[visual-odometry]]）は、この微分可能 BA 層を**疎パッチ版**にし（密フローを捨て少数パッチの再投影誤差だけを Gauss-Newton で解く）、同じ精度を 1/3 のメモリ・平均 3 倍速で達成した——「微分可能 BA を回す骨格は保ちつつ、何を観測量にするかを密→疎へ替える」流れ。
- **[[camera-calibration]] と同根の最適化**: カメラ校正もまた、校正ターゲット上の既知 3D 点の投影について**再投影誤差の二乗和を最小化**して内部パラメータと各画像の姿勢を求める。BA は対象が「シーン全体の姿勢・3D 点群」に広がった大規模版、校正は「数枚の平面ターゲット」に限った小規模版、と整理でき、両者の最適化原理は共通である。
- **BA を「回避する」近年の流れ**: 反復最適化はコストが高く局所解にも弱い。[[methods/vggt]]（2025）に代表される **feed-forward 3D 復元**は、カメラ・深度・点マップを**学習済み Transformer の 1 回の順伝播で直接出力**し、原理的に BA を不要にする方向を示した（必要なら後処理として BA を併用）。とはいえ高精度が要る場面では依然 BA が最後の砦であり、「学習で初期値を出し、BA で締める」ハイブリッドが現実解になりつつある。

## なぜ重要か

BA は 1950 年代の写真測量（photogrammetry）に起源を持ちながら、SfM・SLAM・[[multi-view-stereo]] のすべてが依存する**幾何復元の精度を最終的に決める処理**であり続けている。「対応点から姿勢と構造を粗く解き、最後に再投影誤差最小化で全体を磨く」という設計思想は、古典手法から深層 SLAM（DBA 層）まで一貫しており、3D Vision の幾何系を貫く背骨と言える。深層学習による feed-forward 化が進む現在でも、BA を理解することは「何が学習で置き換わり、何が残るのか」を見極める基準になる。

## 用語と略称

- **BA** = Bundle Adjustment（バンドル調整, 全カメラ姿勢と全 3D 点を再投影誤差最小化で一括精緻化する非線形最適化）
- **reprojection error（再投影誤差）** = 推定 3D 点を画像へ投影し直した位置と、実際の観測点とのズレ
- **DBA** = Dense Bundle Adjustment（密・微分可能版の BA。[[methods/droid-slam]] が導入）
- **LM** = Levenberg-Marquardt（Gauss-Newton と最急降下を内挿する反復ソルバ）
- **Schur complement（シューア補元）** = 疎なヘッセ行列から点変数を消去し問題を縮約する手法
- **local / global BA** = 直近フレームのみ / 全体を最適化する 2 つの運用

## 関連ページ

- 出力先・上位パイプライン: [[structure-from-motion]] ・ [[simultaneous-localization-and-mapping]] ・ [[multi-view-stereo]]
- 入力（対応点）を作る段: [[image-matching]]
- BA を微分可能化した手法: [[methods/droid-slam]]
- BA を回避する feed-forward の流れ: [[methods/vggt]]
- 古典標準実装（未作成）: [[methods/colmap]]
