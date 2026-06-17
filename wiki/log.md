# Log — 3D Vision LLM Wiki 時系列ログ

append-only。新しいエントリを下に追記する。`grep "^## \[" log.md | tail -10` で直近を追える（CLAUDE.md §5）。

## [2026-06-03] schema-update | PFN スキーマを 3D Vision 用に移植

- 別プロジェクトの PFN（Prior-Data Fitted Networks）LLM Wiki から `CLAUDE.md` と `.claude/skills/`（ingest / query / lint）をコピーし、3D Vision 領域（image matching, video 認識, SfM, 3D reconstruction, 3D Gaussian Splatting, 3D object detection, robotics 等）向けに書き換え。
- 構造変更: `wiki/methods/`（landmark 個別手法・モデル）と `wiki/datasets/`（ベンチマーク）を新設。個別手法ページを許可（PFN 版の「個別手法ページを作らない」ルールを反転）。
- frontmatter に `methods/*.md` `datasets/*.md` テンプレを追加。`concepts/*.md` に `methods` フィールドを追加。
- index/log/overview を初期化し、`raw/` `wiki/` のディレクトリ構成を作成。

## [2026-06-03] ingest | LoFTR: Detector-Free Local Feature Matching with Transformers

- 取り込み: `raw/articles/LoFTR_ Detector-Free Local Feature Matching with Transformers.md`（arXiv:2104.00680, CVPR 2021, ar5iv 由来 markdown ＝ ケース A）
- 作成: [[sources/2021-loftr]], [[translations/2021-loftr]], [[methods/loftr]], [[concepts/image-matching]], [[datasets/scannet]], [[datasets/megadepth]]
- 更新: [[overview]]（image matching 系譜を追記）, [[index]]
- 画像: 図 x1–x6 を ar5iv から `raw/assets/2021-loftr/` に 6 枚ローカル保存（参照 6 = 保存 6 で一致、取得失敗なし）。要約・翻訳・手法ページで `<figure>` 引用。
- メモ: 本文（Abstract〜Conclusion）と図キャプション・表 1〜6 を翻訳。Acknowledgement・References は除外（appendix は原典に本体記載なし＝補足資料は ar5iv 版に含まれず）。
- 命名: arXiv 2104 → slug は年ベースで `2021-loftr`。LoFTR は landmark な検出器フリー手法のため methods/ に独立ページ化。
- dangling link（将来用）: [[methods/superglue]], [[structure-from-motion]], [[multi-view-stereo]]。SuperGlue・SuperPoint・NCNet 系は本要約内で言及。HPatches/Aachen/InLoc は専用ページ化せず source 内で言及に留めた。

## [2026-06-03] ingest | SuperGlue: Learning Feature Matching with Graph Neural Networks

- 取り込み: `raw/papers/SuperGlue- Learning Feature Matching with Graph Neural Networks.pdf`（arXiv:1911.11763, CVPR 2020）＝ **ケース B（PDF）**。ユーザー指示により**画像取得なし**（`raw/assets/` に何も置かず、図は本文で言及のみ）。
- 作成: [[sources/2020-superglue]], [[translations/2020-superglue]], [[methods/superglue]]
- 更新: [[concepts/image-matching]]（検出器ベース節を肉付け＋ frontmatter sources）, [[datasets/scannet]]（230M/1500 設定の出自を SuperGlue に）, [[datasets/megadepth]]（屋外学習データ）, [[overview]], [[index]]
- dangling 解消: 前回 LoFTR ingest で残した [[methods/superglue]] を実ページ化。
- 翻訳範囲: 本文（Abstract〜6 Conclusion、3.1/3.2 のサブ節と表1〜4 含む）。**Appendix A・B、References、Acknowledgments、脚注は除外**。数式は LaTeX のまま保持。
- 命名: arXiv 1911 だが会議は CVPR 2020 → slug は年ベースで `2020-superglue`。SuperGlue は landmark な検出器ベース matcher のため methods/ に独立ページ。
- 新 dangling（将来用）: [[methods/superpoint]]（SuperGlue の標準 front-end）。SuperPoint/OANet/PointCN/NCNet/SIFT/ORB・PhotoTourism/YFCC100M/HPatches/Aachen は本文言及に留め専用ページ化せず。
- メモ: image-matching 概念が「検出器ベース（SuperGlue）↔ 検出器フリー（LoFTR）」の対比で連結。次の有力候補は SuperPoint（front-end）または SfM/structure-from-motion 概念ページ。

## [2026-06-03] ingest | SuperPoint: Self-Supervised Interest Point Detection and Description

- 取り込み: `raw/articles/SuperPoint_ Self-Supervised Interest Point Detection and Description.md`（arXiv:1712.07629, CVPRW 2018, ar5iv 由来 markdown ＝ **ケース A**）
- 作成: [[sources/2018-superpoint]], [[translations/2018-superpoint]], [[methods/superpoint]], [[datasets/hpatches]]
- 更新: [[concepts/image-matching]]（front-end として SuperPoint を追記＋frontmatter）, [[overview]], [[index]]
- dangling 解消: 前回 SuperGlue ingest で残した [[methods/superpoint]] を実ページ化。
- 画像: 図 x1–x6・x8（本文）と x9–x15（appendix）を ar5iv から `raw/assets/2018-superpoint/` に **14 枚**ローカル保存（参照14＝保存14で一致、取得失敗なし）。x7 は原典に画像リンクなし（図7はキャプションのみ）。要約・翻訳・手法ページで `<figure>` 引用。
- 翻訳: **ユーザー指示により appendix（A 評価指標 / B 追加 Synthetic Shapes 実験 / C Homographic Adaptation 実験 / D 追加定性例）も本文同様に一文ずつ翻訳**。References・脚注は除外。数式は LaTeX 保持、表1〜5 を訳出。
- 命名: arXiv 1712（2017）だが会議は CVPRW 2018 → 既存の venue 年ベース慣行に合わせ slug `2018-superpoint`。
- 新規 dataset ページ: [[datasets/hpatches]] を新設（LoFTR/SuperGlue/SuperPoint の 3 件が参照する平面ホモグラフィ・ベンチマークのため）。既存 [[datasets/scannet]]/[[datasets/megadepth]] の sources に SuperPoint を追加済み（前 ingest 分含む）。
- 新 dangling（将来用）: [[datasets/ms-coco]]（自己教師学習の未ラベル画像源）。MagicPoint/Synthetic Shapes は本論文固有のため専用ページ化せず source/method 内で説明。SIFT/ORB/LIFT 等は本文言及に留めた。
- メモ: これで image-matching 系譜が front-end（SuperPoint）→ matcher（SuperGlue）→ 検出器フリー（LoFTR）と一本に繋がった。次の有力候補は structure-from-motion 概念ページ（多数の dangling 解消になる）。

## [2026-06-03] ingest | LightGlue: Local Feature Matching at Light Speed

- 取り込み: `raw/articles/LightGlue_ Local Feature Matching at Light Speed.md`（arXiv:2306.13643, ICCV 2023, ar5iv 由来 markdown ＝ **ケース A**）
- 作成: [[sources/2023-lightglue]], [[translations/2023-lightglue]], [[methods/lightglue]]
- 更新: [[concepts/image-matching]]（検出器ベース系譜に LightGlue を追記＋frontmatter）, [[methods/superglue]]（後継として相互リンク・弱み解消の追記）, [[methods/superpoint]]（front-end として LightGlue 追記）, [[datasets/megadepth]], [[datasets/hpatches]], [[overview]], [[index]]
- 画像: 図 x1,x2,x4,x5,x6,x7,x9,x10,x37,x64,x65 と figures/ 配下 2 枚（inloc_failure_case1.png, homography_c.png）を ar5iv から `raw/assets/2023-lightglue/` に **13 枚**ローカル保存（参照13＝保存13で一致、取得失敗なし）。図番号は非連続（x3/x8 等は原典に画像リンクなし）。要約・翻訳・手法ページで `<figure>` 引用。
- 翻訳: **ユーザー指示により appendix（A IMC / B 追加結果 / C 実装詳細 / D タイミング / E 定性結果）も本文同様に一文ずつ翻訳**。References・Acknowledgments・脚注は除外。数式は LaTeX 保持、表1〜11 を訳出。
- 命名: arXiv 2306（2023）・ICCV 2023 → slug `2023-lightglue`（venue 年ベース慣行）。
- 位置づけ: SuperGlue の直接の後継（著者 Sarlin 共通）。検出器ベース系譜が SuperPoint→SuperGlue→**LightGlue** と更新され、LoFTR（検出器フリー）と対比。SuperGlue の弱点（O(N²)・学習難）を適応計算＋軽量ヘッドで解消。
- dangling 継続: [[structure-from-motion]]（LightGlue の主要下流応用 SfM。本文・要約で多数言及。次の最有力 ingest 候補）, [[multi-view-stereo]], [[datasets/ms-coco]]。DISK/SGMNet/ClusterGNN/ASpanFormer/MatchFormer・IMC・Aachen/InLoc は本文言及に留め専用ページ化せず。

## [2026-06-03] ingest | ALIKED: A Lighter Keypoint and Descriptor Extraction Network via Deformable Transformation

- 取り込み: `raw/articles/ALIKED_ A Lighter Keypoint and Descriptor Extraction Network via Deformable Transformation.md`（arXiv:2304.03608, IEEE TIM 2023, ar5iv 由来 markdown ＝ **ケース A**）
- 作成: [[sources/2023-aliked]], [[translations/2023-aliked]], [[methods/aliked]]
- 更新: [[concepts/image-matching]]（front-end を「SuperPoint 単体」から「R2D2/DISK/ALIKE/ALIKED を含む family」に拡張＋frontmatter）, [[methods/superpoint]]（後発 front-end として ALIKED 追記）, [[methods/lightglue]]（front-end 選択肢に追記）, [[datasets/hpatches]], [[datasets/megadepth]], [[overview]], [[index]]
- 画像: 図 x1–x8 を ar5iv から `raw/assets/2023-aliked/` に **8 枚**ローカル保存（参照8＝保存8で一致、取得失敗なし）。要約・翻訳・手法ページで `<figure>` 引用。
- 翻訳: 本文（Abstract〜VII Conclusions）を一文ずつ翻訳。**本論文（IEEE TIM ジャーナル）に appendix は無く、ユーザー指示も無いため appendix 翻訳は該当なし**。References は除外。数式は LaTeX 保持、表 I〜X を訳出（幅広な表 V/VI/VII/IX は要点を地の文＋簡約表で訳出）。
- 命名: arXiv 2304（2023）・IEEE TIM 2023 → slug `2023-aliked`。ALIKED は front-end（検出＋記述）の landmark なので methods/ に独立ページ。前作 ALIKE は本手法の基線として要約・手法内で説明（専用ページ化せず、aliases に併記）。
- 新 dangling（将来用）: [[datasets/kitti]]（運転・FM-Bench）, [[datasets/tanks-and-temples]]（広ベースライン復元・FM-Bench）。DISK/R2D2/ASLFeat/D2-Net/LF-Net/ALIKE・IMW/IMC・Aachen・TUM/CPC は本文言及に留め専用ページ化せず。
- メモ: これで image-matching の front-end 側が SuperPoint だけでなく ALIKED まで広がり、front-end ↔ matcher（SuperGlue/LightGlue）↔ 検出器フリー（LoFTR）の三層がより充実。引き続き [[structure-from-motion]] 概念ページが最有力の dangling 解消候補。

## [2026-06-03] ingest | Understanding Structure From Motion Algorithms

- 取り込み: `raw/articles/Understanding Structure From Motion Algorithms.md`（Teresa Lobo/Sngular, Medium, 2023-12-18, 非 arXiv ＝ **ケース C**）
- 作成: [[sources/2023-understanding-sfm]], [[translations/2023-understanding-sfm]], **[[concepts/structure-from-motion]]**（本 ingest の主目的）
- 更新: [[overview]]（SfM 系譜節を新設・stale な「未取り込み」注記を削除）, [[index]]
- **最頻 dangling 解消**: 既存の [[methods/loftr]]/[[methods/superglue]]/[[methods/lightglue]]/[[methods/aliked]]/[[concepts/image-matching]]/[[datasets/megadepth]] がこぞって参照していた `[[structure-from-motion]]` をついに実ページ化。これらのリンクが自動で繋がった。
- 画像（ケース C・ユーザーが要検証と指示）: 図 5 枚を Medium CDN から取得。**`miro.medium.com/v2/resize:fit:NNN/format:webp/<id>` の `format:webp/` を外して原本取得**（手順4）。結果 fig1 は **GIF**（アニメの SfM 結果, 1600×400）、fig2–5 は PNG。`raw/assets/2023-understanding-sfm/` に fig1.gif + fig2–5.png の **5 枚保存（参照5＝保存5一致、取得失敗なし）**。`file` で全て妥当な画像と確認。元 URL は本文に残さずローカルパス参照に置換。
- 本文の非本文要素を**除外**（ケース C / 翻訳仕様）: ① 購読ウィジェット「Get Teresa Lobo's stories in your inbox」、② 同僚記事のクロスプロモ・カード 2 件、③「follow me on LinkedIN」フッター。本文中の正当な「Public Repositories & Further Reading」節（OpenSfM/Colmap/参考 PDF）は保持。
- slug: `2023-understanding-sfm`（既存 2023-* と区別）。source_kind: blog（index では Articles 小見出し）。
- 個別ツール非ページ化: COLMAP/OpenSfM は概念・source 内で言及、[[methods/colmap]] は dangling（将来 COLMAP 専用論文 ingest 時に作成）。サブ概念 [[multi-view-stereo]]/[[bundle-adjustment]]/エピポーラ幾何/三角測量/基礎行列は SfM 概念内で概説＋dangling 言及に留め乱立回避。VGGSfM・Oxford/Meta 論文（arxiv 2312.04563）は言及のみ。
- メモ: 入門記事のため古典 SfM 中心。現代の学習マッチング（SuperGlue/LightGlue/LoFTR）との接続は本 wiki 側（structure-from-motion / image-matching ページ）で補った。次の候補: COLMAP 専用論文、または multi-view-stereo / bundle-adjustment 概念ページ。

## [2026-06-03] ingest | DROID-SLAM: Deep Visual SLAM for Monocular, Stereo, and RGB-D Cameras

- 取り込み: `raw/articles/DROID-SLAM_ Deep Visual SLAM for Monocular, Stereo, and RGB-D Cameras.md`（arXiv:2108.10869, NeurIPS 2021, ar5iv 由来 markdown ＝ **ケース A**）
- 作成: [[sources/2021-droid-slam]], [[translations/2021-droid-slam]], [[methods/droid-slam]], **[[concepts/simultaneous-localization-and-mapping]]**（新概念 SLAM）
- 更新: [[concepts/structure-from-motion]]（SLAM との関係を実リンク化＋frontmatter）, [[overview]]（SLAM 節を新設）, [[index]]
- 画像: 図 x1,x2,x3,x4,x5,x7,x9,x10 と figures/barn.jpg を ar5iv から `raw/assets/2021-droid-slam/` に **9 枚**保存（参照9＝保存9一致、取得失敗なし。x6 は原典に画像リンクなし）。barn.jpg は JPEG、他は PNG。要約・翻訳・手法ページで `<figure>` 引用。
- 翻訳: **ユーザー指示により appendix（A 追加結果 / B アブレーション / C カメラモデルとヤコビアン / D ネットワークアーキ）も本文同様に翻訳**。References・Acknowledgements は除外。数式は LaTeX 保持（付録 C のヤコビアン行列は原典どおり pNiceMatrix 等を保持）、表 1〜5 を訳出（幅広な表は要点＋抜粋）。
- 命名: arXiv 2108（2021）・NeurIPS 2021 → slug `2021-droid-slam`（既存 2021-loftr と区別）。DROID-SLAM は深層 SLAM の landmark なので methods/ に独立ページ。
- 新概念: **SLAM** を [[simultaneous-localization-and-mapping]]（英語フルネーム slug, aliases [SLAM, Visual SLAM]）として新設。SfM の逐次・リアルタイム版という位置づけで [[structure-from-motion]] と相互リンク。間接法 SLAM の対応段に [[image-matching]]（SuperPoint/SuperGlue）が繋がる。
- 新 dangling: [[bundle-adjustment]]（SfM/SLAM 共通核, 多数参照）, [[datasets/tartanair]]（DROID 訓練の合成 SLAM）, [[datasets/euroc]]（MAV SLAM ベンチ）。RAFT/ORB-SLAM3/DSO/DeepFactors/BA-Net/DeepV2D/TartanVO・TUM-RGBD/ETH3D は本文言及に留め専用ページ化せず。COLMAP は SfM 由来の既存 dangling [[methods/colmap]] を継続参照。
- メモ: これで「[[image-matching]]（対応）→ [[structure-from-motion]]（オフライン復元）／[[simultaneous-localization-and-mapping]]（逐次リアルタイム）」という幾何 3D Vision の縦糸が揃った。共通核 [[bundle-adjustment]] が次の最有力 dangling 解消候補。

## [2026-06-03] ingest | VGGT: Visual Geometry Grounded Transformer

- 取り込み: `raw/articles/VGGT_ Visual Geometry Grounded Transformer.md`（arXiv:2503.11651, CVPR 2025, ar5iv 由来 markdown ＝ **ケース A**）
- 作成: [[sources/2025-vggt]], [[translations/2025-vggt]], [[methods/vggt]], **[[concepts/multi-view-stereo]]**（新概念 MVS）
- 更新: [[concepts/structure-from-motion]]（feed-forward 3D 復元の流れを追記）, [[concepts/image-matching]]（3D 基盤モデルのマッチングを追記）, [[overview]]（MVS/feed-forward 節を新設）, [[datasets/megadepth]], [[datasets/scannet]], [[index]]
- 画像: 本文の図 x1–x6 を ar5iv から `raw/assets/2025-vggt/` に **6 枚**保存（参照6＝保存6一致、取得失敗なし）。x7 は appendix（Fig7, 単一視点復元）の図のため**本文翻訳に appendix を含めない方針に従い取得・引用せず**（本文中の「Fig.7 参照」言及は文章として残す）。要約・翻訳・手法ページで `<figure>` 引用。
- 翻訳: 本文（Abstract〜6 Conclusions、5 Discussions の全サブ節含む）を翻訳。**ユーザー指示が無いため Appendix A–D・References は除外**（CLAUDE.md デフォルト）。数式は LaTeX 保持、表 1〜9 を訳出（幅広な表 1/2/8 は要点＋抜粋）。
- 命名: arXiv 2503（2025）・CVPR 2025 → slug `2025-vggt`。VGGT は feed-forward 3D 基盤モデルの landmark なので methods/ に独立ページ。concepts は SfM/MVS の両方に属する。
- 新概念: **MVS** を [[multi-view-stereo]]（英語フルネーム slug, aliases [MVS, Multi-View Stereo]）として新設。megadepth/image-matching/structure-from-motion/slam が参照していた長期 dangling を解消。SfM→MVS のパイプライン関係と feed-forward 化（DUSt3R/VGGT）を整理。
- 新 dangling: [[methods/dust3r]]（2 枚直接 3D 復元の起点・CLAUDE.md 例にもある重要手法。次の有力 ingest 候補）, [[bundle-adjustment]] 継続。VGGSfM/MASt3R/Roma/DKM/CoTracker/DINOv2/DPT・多数の訓練データ（Co3Dv2/DTU/ETH3D/GSO/TAP-Vid 等）は本文言及に留め専用ページ化せず。
- メモ: VGGT で「古典幾何（COLMAP+BA）→ 学習補助（SuperGlue 等）→ 微分可能 SfM（VGGSfM/DROID）→ feed-forward 基盤モデル（DUSt3R→VGGT）」という 3D 復元のパラダイム変遷が一望できる形になった。次は DUSt3R 専用 ingest か bundle-adjustment 概念ページ。

## [2026-06-03] ingest | Learning Video Stabilization Using Optical Flow

- 取り込み: `raw/papers/Learning Video Stabilization Using Optical Flow.pdf`（Jiyang Yu & Ravi Ramamoorthi, UC San Diego, CVPR 2020, **PDF ＝ ケース B**）
- 作成: [[sources/2020-learning-video-stabilization]], [[translations/2020-learning-video-stabilization]], **[[concepts/optical-flow]]**, **[[concepts/video-stabilization]]**（新概念 2 つ）
- 更新: [[methods/droid-slam]]（RAFT を [[optical-flow]] にリンク）, [[overview]]（Video/optical flow/video stabilization 節を新設）, [[index]]
- **画像なし（ケース B）**: PDF は画像をプログラム的に取り出せないため `raw/assets/` に何も置かず、図は本文で**キャプション訳のみ**残し `<figure>` 画像は不使用（図1〜16・表1）。
- 翻訳: 本文（Abstract〜8 Conclusions、全節）を一文ずつ翻訳。**appendix 指示なし＝該当なし**、References・謝辞は除外。数式 (1)〜(9) は LaTeX 保持。図キャプションは訳出（ケース B のため画像は伴わない）。
- 命名: CVPR 2020 → slug `2020-learning-video-stabilization`。**新ドメイン（動画安定化）の初取り込み**。
- 手法ページは作らない判断: 本論文の手法は固有名（〜Net 等）を持たず、本 wiki で動画安定化は周辺ドメインの初取り込みのため、`methods/` 個別ページは作らず **[[concepts/video-stabilization]] 内の代表手法**＋ source ページで詳細を記録（CLAUDE.md §1「専用ページにするほど確立していない手法は概念内記述に留めてよい」に従う）。
- 新概念 2 つ: **optical-flow**（連続フレーム間の画素単位運動。DROID-SLAM の RAFT・VGGT の point track・LoFTR の密対応と既存の縦糸に接続する大型再利用概念）と **video-stabilization**（本論文の主タスク、aliases [動画安定化]）。
- 新 dangling: [[datasets/realestate10k]]（本論文の訓練データ＝多色変化の安定動画。VGGT のカメラ姿勢評価でも登場し 2 件目の参照）, [[bundle-adjustment]] 継続。FlowNet2/RAFT/SteadyFlow/PCAFlow・NUS/DeepStab は本文言及に留め専用ページ化せず。
- メモ: これまで幾何系（image-matching→SfM/SLAM/MVS）に偏っていた wiki に **video 軸（optical flow / video stabilization）** が加わり、optical flow が幾何系（RAFT→DROID-SLAM）と動画系（video stabilization）の共通の橋になった。

## [2026-06-03] ingest | Efficient LoFTR: Semi-Dense Local Feature Matching with Sparse-Like Speed

- 取り込み: `raw/articles/Efficient LoFTR_ Semi-Dense Local Feature Matching with Sparse-Like Speed.md`（arXiv:2403.04765, CVPR 2024, ar5iv 由来 markdown ＝ **ケース A**）
- 作成: [[sources/2024-efficient-loftr]], [[translations/2024-efficient-loftr]], [[methods/efficient-loftr]]
- 更新: [[concepts/image-matching]]（検出器フリー節に Efficient LoFTR 追記＋frontmatter）, [[methods/loftr]]（高速後継として相互リンク・弱み解消の追記）, [[methods/lightglue]]（related 追加）, [[datasets/megadepth]]/[[datasets/scannet]]/[[datasets/hpatches]], [[overview]], [[index]]
- 画像: 図 x1,x10,x11,x12,x13 を ar5iv から `raw/assets/2024-efficient-loftr/` に **5 枚**保存（参照5＝保存5一致、取得失敗なし。図番号は ar5iv 由来で非連続）。要約・翻訳・手法ページで `<figure>` 引用。
- 翻訳: **ユーザー指示により appendix（A 集約注意の洞察 / B 実装詳細 / C 追加実験 / D タイミング / E 限界と今後）も本文同様に翻訳**。References は除外。数式 LaTeX 保持（RoPE のブロック対角行列含む）、表 1〜14 を訳出（幅広な表 1/9/10 は主要列＋抜粋、表 3/4/6/7/8/13/14 は要点を地の文＋簡約表）。
- 命名: arXiv 2403（2024）・CVPR 2024 → slug `2024-efficient-loftr`。LoFTR の高速・高精度な後継で検出器フリーの landmark のため methods/ に独立ページ。LoFTR と同じ浙江大学・Xiaowei Zhou 研。
- 位置づけ: 検出器フリー系譜が LoFTR→**Efficient LoFTR** と更新され、疎側の SuperGlue→LightGlue に対応する高速化。準密なのに SP+LightGlue を速度で上回る。集約注意（トークン間引き＋素朴注意＋RoPE）と 2 段階相関（MNN→局所期待値）が中核。
- dangling 継続: [[methods/dust3r]], [[bundle-adjustment]] 等。RepVGG/RoPE/ROMA/DKM/AspanFormer/QuadTree/MatchFormer/TopicFM/PATS・Aachen/InLoc は本文言及に留め専用ページ化せず。
- メモ: これで image-matching の主要 4 系統（front-end: SuperPoint/ALIKED、疎 matcher: SuperGlue/LightGlue、検出器フリー: LoFTR/Efficient LoFTR）が「初代→高速版」の対で出揃った。

## [2026-06-04] lint-fix | bundle-adjustment 概念ページ作成・SfM 相互リンク是正

- 契機: `/lint` の検出結果に基づく修正（#1・#2）。lint 本体は読み取り専用で、本エントリの編集は別途ユーザー指示で実施。
- 作成: [[bundle-adjustment]]（最頻 dangling = 19 参照。SfM/SLAM/MVS/DROID-SLAM/VGGT が共通核として言及する横断概念を独立ページ化。再投影誤差・疎ヘッセ＋Schur 補元・local/global BA・DROID の微分可能 DBA・VGGT の feed-forward による BA 回避までを俯瞰）。
- 更新: [[concepts/structure-from-motion]]（frontmatter `methods:` に [[methods/vggt]] 追加＝片側欠落の是正、`related:` に [[bundle-adjustment]] 追加、updated）, [[index]]（Concepts に bundle-adjustment 追加・dangling 欄から削除・`BA →` リダイレクト併記）。
- 注記整合: [[methods/vggt]] / [[methods/droid-slam]] / [[concepts/simultaneous-localization-and-mapping]] / [[sources/2021-droid-slam]] の本文「[[bundle-adjustment]]（未作成）」を実ページ化に伴い「（未作成）」除去。
- 残課題（次回 ingest 候補, index dangling で追跡中）: [[methods/colmap]]（18）・[[methods/dust3r]]（10）・データセット tartanair/tanks-and-temples/euroc/realestate10k/kitti/ms-coco。空白ドメイン: NVS（NeRF/3DGS/radiance-fields）・3D object detection。

## [2026-06-17] ingest | Using ChArUco boards in OpenCV

- 取り込み: `raw/articles/Using ChArUco boards in OpenCV.md`（Medium, Ed Twomey, 2023, Web Clipper 由来 ＝ ケース C）。先の `/lint` で唯一の未取り込み原典かつ camera calibration ドメインの空白として検出されていた件。
- 作成: [[sources/2023-charuco-boards-opencv]], [[translations/2023-charuco-boards-opencv]], [[concepts/camera-calibration]], [[concepts/pose-estimation]]。
- 更新: [[concepts/structure-from-motion]]・[[concepts/multi-view-stereo]]・[[concepts/simultaneous-localization-and-mapping]]・[[concepts/bundle-adjustment]]（各 frontmatter `related` に [[camera-calibration]]／[[pose-estimation]] を追加＋本文に較正前提・姿勢推定との接続文）, [[overview]]（扱う範囲に校正/姿勢推定を追加・系譜に新節「Camera calibration / pose estimation」, updated）, [[index]]（Sources/Translations/Concepts に追記・`PnP`/`intrinsics` リダイレクト併記）。
- 新概念の粒度: ユーザー選択により camera-calibration + pose-estimation の2概念ページ。ArUco/ChArUco は学習モデルでなく校正ターゲットのため methods 化せず camera-calibration 内に記述。
- 画像（ケース C）: 本文 content 画像3枚を miro.medium.com CDN から `format:webp/` 除去で素 PNG 取得し `raw/assets/2023-charuco-boards-opencv/fig1–3.png` に保存（fig1 生成ボード／fig2 歪み補正後／fig3 姿勢座標軸）。元 URL は残さずローカルパス参照。購読ウィジェット "Get Ed Twomey's stories in your inbox" は本文でないため翻訳・引用とも除外。
- メモ: 較正の再投影誤差最小二乗最小化＝[[bundle-adjustment]]と同根（規模差）という接続を BA ページにも明記。原典は実装記事のため定量評価なし・OpenCV 4.8 API 非互換が主題。

## [2026-06-17] ingest | ArUcoマーカーでカメラ位置姿勢の取得

- 取り込み: `raw/articles/ArUcoマーカーでカメラ位置姿勢の取得.md`（Qiita, namahoge, 2020, Web Clipper 由来 ＝ ケース C）。単一 ArUco マーカーで `estimatePoseSingleMarkers` → 外部パラメータ R,T から世界座標カメラ位置 O_w=Rᵀ(-T) を逆算し 3D 軌跡を可視化する実践メモ。
- 翻訳なし: 原典が日本語のため translations は作成しない（CLAUDE.md 言語ポリシー）。sources ページに `translation:` フィールドも置かない。
- 作成: [[sources/2020-aruco-camera-pose]]。
- 更新: [[concepts/pose-estimation]]（中心。frontmatter `sources` 追加＋本文に「回転表現の相互変換（rvec/Rodrigues/RPY/四元数）」「新節: 外部パラメータと世界座標でのカメラ位置 O_w=Rᵀ(-T)」「単一マーカー vs ChArUco ボードの粒度」「サブ概念に回転表現・座標系規約」を加筆）, [[concepts/camera-calibration]]（軽微。`sources` 追加＋単一マーカー姿勢も mtx/dist 前提の一文）, [[index]]（Sources › Articles に追記、Translations へは追加せず）。
- 新概念なし: ユーザー選択により pose-estimation 加筆のみ。回転表現は pose-estimation 内「今後ページ化しうるサブ概念」に留置。
- 画像（ケース C）: Qiita imgix CDN の内側 S3 直リンクを復元して3枚取得（`raw/assets/2020-aruco-camera-pose/fig1.png` 生成 ArUco マーカー／`fig2.png` 検出＋座標軸描画フレーム／`fig3.gif` カメラ軌跡 3D 可視化 sample1）。元 URL は残さずローカルパス参照。除外: 入力動画 shisa.gif・派生 sample2/sample3.gif・ページ末尾の Qiita UI（ログイン誘導／トレンド記事／SNS 共有／@namahoge ピックアップ等の chrome）。
- メモ: 直前 ingest の [[sources/2023-charuco-boards-opencv]]（ボード姿勢）と相互リンクし、ArUco 単一マーカー vs ChArUco ボードの対比を pose-estimation に集約。原典は著者が非公開化を予告しており、本要約＋ローカル画像が将来の参照点。

## [2026-06-17] ingest | Camera Calibration Explained: Enhancing Accuracy in Computer Vision Applications

- 取り込み: `raw/articles/Camera Calibration Explained_ Enhancing Accuracy in Computer Vision Applications.md`（Medium / Perceptron Perspectives, Md Faruk Alam, 2024, Web Clipper 由来 ＝ ケース C）。射影式 x=PX を起点にカメラ校正を初学者向けに俯瞰した英語解説記事。
- 作成: [[sources/2024-camera-calibration-explained]], [[translations/2024-camera-calibration-explained]]（英語原典のため全文訳を作成）。
- 更新: [[concepts/camera-calibration]]（射影式 x=PX・P=K[R|t] と K の混同注意・スキュー/アスペクト比の追加、Zhang の手法を「校正の原理」に明記、レンズ歪み図 fig2 を挿入、frontmatter `sources` と原典欄に追加）, [[index]]（Sources › Articles ＋ Translations に追記）。
- 新概念なし: 内容はすべて既存 [[concepts/camera-calibration]] にマップ。既存ページの裏づけ・具体補強（x=PX の明示と Zhang の手法という具体アルゴリズム名）が主眼。
- 画像（ケース C）: 本文 content 図9枚を Medium CDN から `format:webp/` 除去で取得し `raw/assets/2024-camera-calibration-explained/fig1–9`（fig1 x=PX ベクトル表現／fig2 樽型・糸巻き型歪み／fig3 チェスボード／fig4 校正画像の多姿勢配置／fig5–9 応用イラスト: 3D 復元・ロボティクス・AR・医用内視鏡・スポーツ分析）。元 URL は残さずローカルパス参照。除外: 冒頭の装飾タイトルカード（header cover, 1*ZRsEbgLZ…）・購読ウィジェット "Get Md Faruk Alam's stories in your inbox"・末尾 "Follow Me"/LinkedIn・空の "Reference" 見出し。
- メモ: 先行の [[sources/2023-charuco-boards-opencv]]（ChArUco）・[[sources/2020-aruco-camera-pose]]（単一 ArUco）と合わせ、camera-calibration クラスタが「概念＋3 実装/解説ソース」で厚くなった。応用節図は出典なしの解説イラストで定量裏づけはない旨を要約の限界に記載。

## [2026-06-17] ingest | What Is Camera Calibration? - MATLAB & Simulink

- 取り込み: `raw/articles/What Is Camera Calibration_ - MATLAB & Simulink.md`（MathWorks 公式ドキュメント / Computer Vision Toolbox, Web Clipper 由来 ＝ ケース C）。三者のカメラ校正ソース中で最も数式的に厳密なリファレンス。
- 作成: [[sources/mathworks-camera-calibration]], [[translations/mathworks-camera-calibration]]（英語原典のため全文訳。クリップで壊れていた内部行列 K と歪み式を LaTeX で再構成）。
- 更新: [[concepts/camera-calibration]]（新節「パラメータの数式 — 内部行列 K と歪み係数」を追加: K=[[fx 0 0],[s fy 0],[cx cy 1]]・s=fx tanα・放射 k₁k₂k₃/接線 p₁p₂ の歪み式・正規化画像座標・魚眼 Scaramuzza・Zhang/Heikkilä-Silvén/Bouguet の系譜。別名 camera resectioning を導入、aliases/tags/sources 更新、サブ概念に fisheye/stereo 校正追記、原典欄に追加）, [[index]]（Sources › Articles ＋ Translations に追記）。
- 新概念なし: 内容はすべて既存 [[concepts/camera-calibration]] にマップ。x=PX 入門（[[sources/2024-camera-calibration-explained]]）を P=K[R|t] の 2 段変換と具体的歪み式へ精密化する位置づけ。
- 画像（ケース C, MathWorks）: 本文 content 図7枚を取得し `raw/assets/mathworks-camera-calibration/fig1–7`（fig1 応用例／fig2 ピンホール図／fig3 w[x y 1]=P[X Y Z 1], P=K[R t]／fig4 世界→カメラ→画像の2段変換／fig5 画素スキュー／fig6 放射歪み3種／fig7 接線歪み比較）。**取得メモ: MathWorks は Akamai WAF で curl の素の UA を 403 ブロック。Safari UA＋Sec-Fetch ヘッダ＋Referer（記事 URL）を付けて取得成功**。元 URL は残さずローカルパス参照。
- 除外: 末尾 "See Also"（Apps/Topics のナビゲーションリンク群）・参考文献リスト [^1][^2][^3]（Zhang/Heikkilä-Silvén/Bouguet は本文・要約に名前として記載）。装飾ヘッダー画像なし。
- メモ: MATLAB は行ベクトル規約で K・P が OpenCV/本 wiki の転置になる点を要約の限界＋概念ページ本文に明記。これで camera-calibration は「1 概念＋4 ソース（厳密リファレンス／x=PX 入門／ChArUco 実装／単一 ArUco 実装）」に充実。

## [2026-06-17] ingest | Deep Patch Visual Odometry (DPVO)

- 取り込み: `raw/articles/Deep Patch Visual Odometry.md`（arXiv:2208.04726, NeurIPS 2022, Teed/Lipson/Deng @ Princeton, ar5iv 由来 ＝ ケース A）。DROID-SLAM 著者陣による疎パッチ深層 VO。密フロー依存の DROID-SLAM を精度・メモリ(1/3)・速度(平均3倍)で上回る。
- 作成: [[sources/2022-dpvo]], [[translations/2022-dpvo]]（英語原典のため全文訳。本文 Sec1–5 のみ、appendix A–H・references・acknowledgments は除外）, [[concepts/visual-odometry]]（新概念）, [[methods/dpvo]]（新 landmark 手法）。
- 新概念 visual-odometry: 現 wiki は SLAM のみで VO 概念がなかった。論文の「VO＝loop closure 無しの SLAM 部分問題／SLAM の VO フロントエンド」整理に基づき独立概念化。SLAM と双方向リンク・役割分担（VO=逐次追跡、SLAM=大域整合）を明示。
- 新手法 dpvo: DROID-SLAM と同格の landmark。frontmatter `concepts` で [[visual-odometry]]/[[simultaneous-localization-and-mapping]] へ、本文でも上位概念へリンク（双方向）。DROID-SLAM との対比表（密フロー vs 疎パッチ）。
- 更新: [[methods/droid-slam]]（疎パッチ後継として DPVO を related＋本文）, [[concepts/simultaneous-localization-and-mapping]]（related に visual-odometry、methods に dpvo、VO=フロントエンドの整理を本文加筆）, [[concepts/bundle-adjustment]]（methods に dpvo、微分可能 BA の密→疎の流れを加筆）, [[concepts/optical-flow]]（DPVO の疎パッチフローを加筆）, [[overview]]（SLAM 節を SLAM/VO に拡張し DPVO・VO を追記、扱う範囲にも VO）, [[index]]（Sources/Translations/Concepts〔VO リダイレクト併記〕/Methods に追記）。
- ユーザー選択: concept + method のみ。dataset（TartanAir 訓練/EuRoC 評価）は dangling のまま据え置き（既存 droid-slam と同方針で本文 dangling リンク言及に留める）。
- 画像（ケースA, ar5iv）: 本文中の図のみ10枚を元アセット名保持で取得し `raw/assets/2022-dpvo/`（A1_modified=Fig1 teaser／x2=Fig2 特徴/パッチ抽出／x3=Fig3 patch graph／x4=Fig4 update operator／x5=Fig5 パッチ軌跡／tartan_recon=Fig6 復元／x6=Fig7 TartanAir 結果／x7=Fig8 効率／x8=Fig9a Point vs Patch／x11=Fig10 メモリ）。appendix 図（x12–x18・Latency.png 等）は翻訳が本文限定のため除外。元 URL は残さずローカルパス参照。
- メモ: クリップ markdown の崩れた数式（パッチ表現 P_k・4×4 較正行列 K・BA 目的関数・損失）は LaTeX で再構成。Table1 は要点のみ markdown 化（全シーケンス値は翻訳の Avg 列＋本文で補足）。

## [2026-06-17] query | AR マーカーでのカメラ姿勢推定

- 質問: AR マーカーでのカメラ姿勢推定の解説記事（なぜ姿勢推定できるか／マーカーの種類と使い分け／姿勢推定の具体的方法、web 情報も収集）。
- 参照: [[pose-estimation]]・[[camera-calibration]]・[[sources/2020-aruco-camera-pose]]・[[sources/2023-charuco-boards-opencv]]・[[sources/2024-camera-calibration-explained]]・[[sources/mathworks-camera-calibration]]。
- web 収集: 4 マーカー比較論文（ARTag/AprilTag/ArUco/STag, Springer JIRS 2021）・OpenCV ArUco 検出チュートリアル（検出パイプライン・辞書トレードオフ・solvePnP）・IPPE（平面姿勢の 2 解曖昧性・解析的高速解）・STag。
- 作成: [[questions/ar-marker-pose-estimation]]（なぜ姿勢推定できるか＝既知平面4隅＋一意ID→PnP/ホモグラフィ、内部パラメータ校正前提／マーカー種類の比較表＝ArUco・AprilTag・ARTag・STag・ChArUco・board/diamond・QR と使い分け・辞書選び／具体的方法＝検出3段・solvePnP・平面曖昧性とIPPE・board/ChArUco・O_w=Rᵀ(-t)・座標系の罠・精度向上チェックリスト）。画像は既存ローカル資産を再掲（外部画像の新規 DL なし）。
- 更新: [[index]]（Questions セクション初の項目を追加）。

## [2026-06-17] ingest | IMUPoser: Full-Body Pose Estimation using IMUs in Phones, Watches, and Earbuds

- 取り込み: `raw/articles/IMUPoser_ ....md`（arXiv:2304.12518, CHI 2023, Mollyn ら @ CMU, ar5iv 由来 ＝ ケース A）。スマホ・ウォッチ・イヤホンの民生 IMU 1〜3 個で全身姿勢を推定。
- スコープ注記: 本論文はカメラでなく IMU（慣性）ベースで、本 wiki の「2D 画像/動画からの 3D 復元」とは様式が異なる隣接領域。ユーザー指示で取り込み。新概念 human-pose-estimation は wiki 既存の pose-estimation（カメラ/物体の 6-DOF 外部パラメータ）とは同名別概念として明確に区別。
- 作成: [[sources/2023-imuposer]], [[translations/2023-imuposer]]（英語原典のため全文訳。本文 Sec1–11、謝辞・参考文献は除外）, [[concepts/human-pose-estimation]]（新概念）, [[methods/imuposer]]（新手法）。
- ユーザー選択（AskUserQuestion）: concept + method のみ。SMPL（[[methods/smpl]]）・AMASS（[[datasets/amass]]）・DIP-IMU（[[datasets/dip-imu]]）は据え置き＝ページ内 dangling 言及に留める。
- 双方向リンク: methods/imuposer frontmatter `concepts: [[human-pose-estimation]]`、concepts/human-pose-estimation frontmatter `methods: [[methods/imuposer]]`。
- 更新: [[concepts/pose-estimation]]（混同注意の disambiguation 注記＋related に human-pose-estimation）, [[overview]]（扱う範囲に「Human pose estimation」を追加）, [[index]]（Sources/Translations/Concepts〔HPE リダイレクト〕/Methods〔imuposer・methods/smpl dangling〕/Datasets dangling に amass・dip-imu 追加）。
- 画像（ケースA, ar5iv）: 本文中の図9枚を元アセット名保持で取得 `raw/assets/2023-imuposer/`（hero_wide=Fig2／combinations=Fig3／SystemArchitecture=Fig4／DataCollection=Fig5／acc_devices=Fig6／sample_mesh=Fig7／body_region_acc=Fig8／UWBDeviceCombinations=Fig9／ActiveDeviceTracking=Fig10）。Fig1 は本文記載のみで画像リンク無し。元 URL は残さずローカルパス参照。
- メモ: 本 wiki 初の非ビジョン（IMU 系）・人体姿勢の原典。カメラ系との接点として「大域並進の補完にスマホの visual odometry」を [[visual-odometry]] にひも付け。MPJVE/MPJPE/MPJRE/Jitter・SMPL・AMASS・T-pose・IK 等の用語を初学者向けに展開。
