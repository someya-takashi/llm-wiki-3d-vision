---
type: overview
updated: 2026-06-17
---

# Overview — 3D Vision 全体の総括

このページは 3D Vision（2D 画像・動画から 3 次元の幾何・運動・意味を復元／理解する一連のコンピュータビジョン分野）の俯瞰図。原典を取り込む（ingest）たびに、分野の潮流やパラダイムシフトを反映して随時更新する。

## このリポジトリが扱う範囲

- **Camera calibration（カメラ校正）/ pose estimation（姿勢推定）** — 幾何パイプラインの最上流。レンズの内部パラメータ・歪みを推定し（→ [[camera-calibration]]）、カメラ/物体の姿勢（位置・向き）を求める（→ [[pose-estimation]]）。SfM・MVS・SLAM が暗黙に置く「カメラ既知」という前提を作る。
- **Image matching（画像間対応付け）** — 複数画像間で同じ 3D 点に対応する画素を見つける（→ [[image-matching]]）。SfM・SLAM・retrieval の土台。
- **Structure-from-Motion（SfM）/ SLAM / VO** — 複数視点の画像群からカメラ姿勢と 3D 構造を推定する（→ [[structure-from-motion]]）。逐次・リアルタイム版が [[simultaneous-localization-and-mapping]]（SLAM）で、そのうち軌跡追跡だけに絞った（ループ閉じ込み無しの）フロントエンドが [[visual-odometry]]（VO）。
- **Multi-View Stereo（MVS）/ 3D reconstruction** — 既知のカメラ姿勢から密な 3D 形状（点群・メッシュ）を復元する（→ [[multi-view-stereo]]）。
- **Novel View Synthesis（NVS, 新規視点合成）** — NeRF・3D Gaussian Splatting 等の放射輝度場（radiance field）表現で未観測視点の画像を生成する。
- **3D object detection（3 次元物体検出）** — LiDAR・画像から 3D バウンディングボックスを推定する。自動運転で中心的。
- **Video（動画）** — 時系列の動画から動き・行動・3D 構造を理解する。中核表現が [[optical-flow]]（フレーム間の画素単位の動き）、応用に [[video-stabilization]]（手ぶれ除去）など。
- **Human pose estimation（人体姿勢推定）** — 人体の関節配置を推定する（→ [[human-pose-estimation]]）。RGB/深度カメラ系が本流だが、慣性センサ（IMU）系も隣接（[[methods/imuposer]]）。カメラ/物体の [[pose-estimation]] とは同名別概念。
- **ロボティクス応用** — 上記を統合した知覚・地図構築・操作（manipulation）への展開。

## 主要な系譜（取り込みに応じて加筆）

### Camera calibration / pose estimation（カメラ校正・姿勢推定）

幾何パイプラインの**前提づくり**。SfM・MVS・SLAM は「カメラの内部パラメータが既知で歪み補正済み」を暗黙に仮定するが、それを満たす作業が [[camera-calibration]] である。校正は形状既知の校正ターゲット（チェスボード → ArUco マーカー → 両者を融合した **ChArUco ボード**）を多角度から撮り、**再投影誤差の最小二乗最小化**で内部パラメータと歪みを推定する——この最適化は [[bundle-adjustment]] と同根（規模が違うだけ）。校正済みカメラのもとで、既知 3D-2D 対応（fiducial marker, PnP）から姿勢を直接解くのが [[pose-estimation]] で、得られる回転 rvec・並進 tvec は SfM/SLAM が画像対応から推定するカメラ姿勢と同種の量。実装の入口は [[sources/2023-charuco-boards-opencv]]（OpenCV ChArUco）。

### Image matching（画像マッチング）

3D Vision パイプラインの最初の一歩。2 画像間の対応点を求め、その質が後段（姿勢推定・SfM・位置推定）すべてを左右する（→ [[image-matching]]）。設計は 2 系譜に分かれる。

- **検出器ベース（detector-based）**: 「検出 → 記述 → マッチング」。**front-end（検出＋記述）**は SIFT/ORB（手作り）→ **[[methods/superpoint]]（2018）**（自己教師あり）→ R2D2・DISK・ALIKE・**[[methods/aliked]]（2023）**（疎な変形記述子で軽量・幾何不変）と多様化。**matcher（マッチング）**は **[[methods/superglue]]（2020）**（GNN＋自己/相互注意＋最適輸送の「learnable middle-end」）→ **[[methods/lightglue]]（2023）**（適応計算で 2〜4 倍高速・学習容易）。実務では「front-end ＋ matcher」を組み合わせる（SuperPoint+SuperGlue/LightGlue が定番）。弱点は、低テクスチャ・反復パターンで再現性のある特徴点を出せないこと。
- **検出器フリー（detector-free）**: 検出を捨て密な対応を直接出す。NCNet 系（4D コストボリューム＋近傍合意）→ **[[methods/loftr]]（2021）** が、SuperGlue の自己/相互注意を継承しつつ**検出器を外し**、Transformer の大域受容野で大域的合意を取って低テクスチャ耐性を大きく改善（検出器フリー研究の転換点）→ **[[methods/efficient-loftr]]（2024）** が集約注意と 2 段階相関で約 2.5 倍高速化し、準密なのに疎の LightGlue を速度で上回る。LoFTR→Efficient LoFTR は疎側の SuperGlue→LightGlue に対応する高速化。

評価は屋内 [[datasets/scannet]]・屋外 [[datasets/megadepth]] での姿勢推定 AUC などで行う。

### Structure-from-Motion（SfM）

[[image-matching]] の**出口**。複数視点の対応点から、各画像のカメラ姿勢（射影行列）と疎な 3D 点群を**同時に**推定する（→ [[structure-from-motion]]）。標準パイプラインは「特徴抽出 → 特徴マッチング → 3D 復元（エピポーラ幾何・基礎行列・三角測量）→ バンドル調整 → メッシュ化」。上の front-end（[[methods/superpoint]] / [[methods/aliked]]）と matcher（[[methods/superglue]] / [[methods/lightglue]] / [[methods/loftr]]）はすべてこの SfM に信頼できる対応点を供給するために存在する。事実上の標準実装は COLMAP（[[methods/colmap]]、未作成）で、[[datasets/megadepth]] の正解姿勢・深度もこれで生成。下流では [[multi-view-stereo]] が密化し、NeRF / 3D Gaussian Splatting の初期姿勢にもなる。

### SLAM / VO（Simultaneous Localization and Mapping / Visual Odometry）

SfM の**逐次・リアルタイム版**。動くカメラ/ロボットが地図構築と自己位置推定を同時に行う（→ [[simultaneous-localization-and-mapping]]）。そのうち軌跡追跡だけに絞った（ループ閉じ込み・大域整合を持たない）フロントエンドが [[visual-odometry]]（VO）。共通核は [[bundle-adjustment]]。長く古典手法（ORB-SLAM3, DSO）が精度で支配したが壊滅的失敗が課題だった。**[[methods/droid-slam]]（2021）** が微分可能な Dense Bundle Adjustment 層で古典の幾何最適化と深層学習を統合し、精度・頑健性・汎用性を同時達成して転換点になった。間接法 SLAM の対応段には [[image-matching]] の技術（[[methods/superpoint]] / [[methods/superglue]]）が使われる。続く **[[methods/dpvo]]（2022, VO）** は、DROID-SLAM の**密フローを疎パッチ**に置き換え、微分可能 sparse BA を保ったまま DROID-VO を精度・メモリ（約 1/3）・速度（平均 3 倍, ほぼ一定の 60–120FPS）で上回り、「密フロー必須」の通説を覆した。「微分可能 BA の骨格は保ちつつ観測量を密→疎へ」という効率化を象徴する。

### Multi-View Stereo と feed-forward 3D 復元

[[multi-view-stereo]]（MVS）は SfM が出した既知カメラの下で**密な深度・点群**を復元する段（COLMAP・MVSNet 系）。近年は古典幾何の反復最適化を捨てる流れが加速し、DUSt3R（[[methods/dust3r]]、未作成）が 2 枚直接復元を開き、**[[methods/vggt]]（2025）** が多視点・多タスクの **feed-forward Transformer** でカメラ・深度・点マップ・トラックを 1 発推定、SfM/MVS/[[image-matching]] を 1 つの基盤モデルに統合して COLMAP・DUSt3R・VGGSfM を上回った。3D Vision の**基盤モデル化**を象徴する。

### Video（動画）— optical flow と video stabilization

時間方向を扱う系。中核表現は **[[optical-flow]]**（連続フレーム間の画素単位の動きベクトル場）。古典法（Horn-Schunck/Lucas-Kanade）→ FlowNet2 → **RAFT（2020）** と進み、RAFT の相関＋反復更新は [[methods/droid-slam]] の SLAM 中核にも転用された。応用の **[[video-stabilization]]**（手ぶれ除去）では、[[sources/2020-learning-video-stabilization]] がカラー画像 end-to-end ではなく「optical flow → ワープ場を学習」に分割し、移動物体・遮蔽をマスク＋PCA Flow で頑健化して最適化ベース手法を約 3 倍速で上回った。幾何系（SfM/SLAM）と動画系は optical flow を共通の橋として繋がる。

## 関連ページ

- カタログは [[index]] を参照。
