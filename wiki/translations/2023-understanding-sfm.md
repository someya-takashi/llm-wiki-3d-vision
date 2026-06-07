---
type: translation
source_path: raw/articles/Understanding Structure From Motion Algorithms.md
source_page: "[[sources/2023-understanding-sfm]]"
original_language: en
translated_to: ja
translated_at: 2026-06-03
---

# Structure From Motion アルゴリズムを理解する

> 原題: Understanding Structure From Motion Algorithms
> 著者: Teresa Lobo（Sngular）
> 出典: Medium（2023-12-18）・https://medium.com/@loboateresa/understanding-structure-from-motion-algorithms-fc034875fd0c

## 2D 画像から 3D シーンの幾何を得る

Structure from Motion（SfM）は、2 次元画像の系列から環境の 3 次元構造を復元しようとする、コンピュータビジョン内の魅力的な分野である。この技術は、ロボティクス・拡張現実・考古学・都市計画といった多様な分野で応用を見出してきた。SfM の中心には、一連の画像から空間情報を抽出することを可能にする、洗練されたアルゴリズム群がある。

以前の記事から推測されたかもしれないが、我々 Sngular は 3 次元コンピュータビジョンについて相応の経験を持つ。今回は Structure from Motion アルゴリズムの世界に分け入る。

<figure>

![](../../raw/assets/2023-understanding-sfm/fig1.gif)

<figcaption>図1: SfM の結果。赤い点はカメラ位置を示す。</figcaption>
</figure>

## Structure From Motion の原理

2D 画像から 3D シーンの幾何を得ることは難しい課題である。なぜなら、画像形成の過程（3D 世界 → 撮影された 2D 画像）は一般に可逆でなく、復元問題を解くには追加の情報が必要だからである。

一つの一般的な手法は、複数の視点で対応する画像点を用いることである。2 つ以上の視点でのその像が与えられれば、3D 点は *三角測量（triangulation）* によって復元できる。==重要な前提条件は、カメラ較正と位置の決定であり、これは射影行列（projection matrix）で表現されうる。==

Structure-from-motion アルゴリズムは、各視点での対応点のみを用いて、射影行列と 3D 点を同時に計算することを可能にする。より形式的には、m 枚の画像中の n 個の射影された点 uij（i ∈ {1... m}, j ∈ {1... n}）が与えられたとき、目標は射影行列 P1... Pm と整合的な 3D 構造 X1... Xn の両方を見つけることである。これを念頭に、3D シーンを復元する過程に含まれる典型的なステップは次のとおりである:

1. 特徴抽出（Feature extraction）。
2. 特徴マッチング（Feature matching）。
3. 3D 復元（3D reconstruction）。
4. バンドル調整（Bundle adjustment）。
5. 点群からのメッシュ化とテクスチャリング（Meshing and texturing、任意）。

## 特徴抽出と特徴マッチング

異なる視点の画像で各画素の対応を自動的に見つけるのは非常に難しい。これは、組合せ的な複雑さのため、ある画像のすべての画素を次の画像のすべての画素と比較することが通常は不可能だからである。いずれにせよ、すべての点（または画素）がマッチングに等しく適しているわけではない。したがって、代わりに局所スケールの画像特徴が用いられる。ここで特徴抽出とマッチングが助けに来る。

我々は、同じシーンの異なる視点を持つビデオ系列または画像の集合を与えられる。まず、各画像でいくつかのキーポイント（最低 8 個）を検出する必要がある。これらはコーナーや SIFT 点でありうる。この段階は特徴抽出（feature extraction）と呼ばれる。次に、各キーポイントを各視点でのその等価物にマッチングする必要がある。これは特徴マッチング（feature matching）と呼ばれ、テンプレートマッチングやオプティカルフローなどを用いて実行できる。

<figure>

![](../../raw/assets/2023-understanding-sfm/fig2.png)

<figcaption>図2: 異なる視点の 2 枚の画像で行われた特徴抽出。</figcaption>
</figure>

<figure>

![](../../raw/assets/2023-understanding-sfm/fig3.png)

<figcaption>図3: 異なる視点の 2 枚の画像間の特徴マッチング。</figcaption>
</figure>

## 3D 復元

2 つの視点で対応する点を特定したら、それらのエピポーラ幾何（epipolar geometry）を計算できる。この関係は基礎行列（fundamental matrix）によって代数的に表現され、これは異なる視点の 2 枚の画像で対応する点の集合を関係づけるために用いられる。より具体的には、それは分解されて、両立する射影行列の対を復元できる。だがまず第一に、エピポーラ幾何とは何か?

多視点幾何ではしばしば、複数のカメラ・3D 点・各カメラの画像平面でのその点の射影の間に、興味深い関係がある。カメラ・3D 点・対応する観測を関係づける幾何は、ステレオ対のエピポーラ幾何と呼ばれる。この幾何的関係を図 4 に示す。

<figure>

![](../../raw/assets/2023-understanding-sfm/fig4.png)

<figcaption>図4: エピポーラ幾何の一般的な設定 — 著者による。</figcaption>
</figure>

基礎行列に戻る。それは数学的に分解されて、両立する射影行列の対を復元できる。各射影行列は各カメラの較正と位置を記述する。

射影行列が与えられれば、3D 点は 2 つ以上の視点での測定された画像位置から計算できる。これが三角測量である。理想的には、3D 点は逆投影された光線の交点に位置すべきである。しかし、測定ノイズのため、逆投影された光線は一般に交わらない。したがって、3D 点は適切な誤差指標を最小化するように選ばれなければならない。

次に、任意の視点数に対する構造と運動の問題の鍵となる最終段階に注意を向ける。すなわちバンドル調整（bundle adjustment）であり、これは適切なコスト関数を最小化することで最尤推定を達成するために、構造と運動のパラメータを反復的に精緻化するのに用いられる。

## バンドル調整

すべてのカメラ位置と 3D 点を計算したら、それらを、先の復元で初期化して、再投影誤差（reprojection error）を最小化することで一緒に精緻化する必要がある。

画像特徴 uij から、Structure from Motion は射影行列 Pi と 3D 点 Xj の初期推定を与える。通常、適切なコスト関数を最小化するために、反復的な非線形最適化を用いてこの推定を精緻化する必要がある。これがバンドル調整と呼ばれる。バンドル調整は、計算された 3D 点の射影とその多視点の元画像点の、重みづけされた再投影誤差の二乗和に関連するコスト関数を最小化することで機能する。

最後に、バンドル調整は、再構成されたすべての点の再投影誤差の集合の中で外れ値（outlier）として各点の再投影誤差を検出することにより、整合しない 3D 点を除去するために用いられる。

## SfM のための公開リポジトリとさらなる読み物

自分の多視点画像を試したい場合、役立つかもしれない 2 つの公開リポジトリを挙げる:

- Open SfM（github.com/mapillary/OpenSfM）
- Colmap（github.com/colmap/colmap）

初心者として Open SfM を動かすのはあまり簡単ではないかもしれないが、試してみることを勧める。私は Sngular のオフィスの有名なオレンジ色のソファの 3D 復元で、非常に良い結果を得た:

<figure>

![](../../raw/assets/2023-understanding-sfm/fig5.png)

<figcaption>図5: Sngular の有名なオレンジ色のソファの 3D 復元。</figcaption>
</figure>

SfM の数学的記述をさらに深く知りたい場合、いくつかの読み物も残しておく:

- https://mi.eng.cam.ac.uk/~cipolla/publications/contributionToEditedBook/2008-SFM-chapters.pdf
- https://cmsc426.github.io/sfm/

## 結論

Structure from Motion（SfM）は、コンピュータビジョン内の魅惑的な領域として立ち、2 次元画像と複雑な 3 次元世界の間の橋渡しをする。

Structure from Motion（SfM）の未来は、深層ニューラルネットワークの統合を通じて変革的な進歩を遂げる態勢にある。Gaussian splatting 技術や、Oxford 大学と Meta AI による最近の論文（arxiv 2312.04563）のような近年の発展は、SfM 方法論におけるパラダイムシフトを示している。深層学習と SfM の結婚は、ニューラルネットワークが画像データ内の複雑な関係を扱うのに長けていることが証明されるにつれ、より頑健で正確な復元への希望を抱かせ、それが我々をどこへ連れて行くのか見るのが待ちきれない。
