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
