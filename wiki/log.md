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
