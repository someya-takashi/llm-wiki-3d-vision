# Index — 3D Vision LLM Wiki カタログ

全ページの一覧。1 行 = 1 ページ（`- [[<slug>]] — <一行の説明>`）。ingest / query で新規ページを作るたびに更新する（CLAUDE.md §5）。

## Overview

- [[overview]] — 3D Vision 全体の総括ページ

## Sources

### Papers

- [[sources/2018-superpoint]] — SuperPoint: 自己教師ありの関心点検出と記述（CVPRW 2018）
- [[sources/2020-learning-video-stabilization]] — オプティカルフローを用いた動画安定化の学習（CVPR 2020）
- [[sources/2020-superglue]] — SuperGlue: GNN＋最適輸送による検出器ベース特徴マッチング（CVPR 2020）
- [[sources/2021-loftr]] — LoFTR: Transformer による検出器フリーな局所特徴マッチング（CVPR 2021）
- [[sources/2021-droid-slam]] — DROID-SLAM: 微分可能 Dense BA による深層視覚 SLAM（NeurIPS 2021）
- [[sources/2022-dpvo]] — DPVO: 疎パッチ＋微分可能 BA の深層ビジュアルオドメトリ（NeurIPS 2022）
- [[sources/2023-lightglue]] — LightGlue: 適応計算で高速化した SuperGlue 後継の深層マッチャー（ICCV 2023）
- [[sources/2023-aliked]] — ALIKED: 疎な変形記述子（SDDH）で軽量な検出器+記述子 front-end（IEEE TIM 2023）
- [[sources/2024-efficient-loftr]] — Efficient LoFTR: 集約注意で高速化した LoFTR 後継の準密マッチャー（CVPR 2024）
- [[sources/2025-vggt]] — VGGT: 全 3D 属性を 1 発予測する feed-forward Transformer（CVPR 2025）
- [[sources/2023-imuposer]] — IMUPoser: スマホ・ウォッチ・イヤホンの IMU で全身姿勢推定（CHI 2023, 非ビジョン隣接）

### Articles

- [[sources/2023-understanding-sfm]] — Understanding Structure From Motion Algorithms（Medium 入門記事, 2023）
- [[sources/2023-charuco-boards-opencv]] — Using ChArUco boards in OpenCV（カメラ校正・姿勢推定の実装記事, Medium 2023）
- [[sources/2020-aruco-camera-pose]] — ArUcoマーカーでカメラ位置姿勢の取得（単一マーカーで世界座標カメラ位置を逆算, Qiita 2020・日本語のため翻訳なし）
- [[sources/2024-camera-calibration-explained]] — Camera Calibration Explained（x=PX・Zhang の手法・応用の入門解説, Medium 2024）
- [[sources/mathworks-camera-calibration]] — What Is Camera Calibration?（K・歪み式・ピンホール/魚眼の厳密リファレンス, MathWorks ドキュメント）

## Translations

- [[translations/2018-superpoint]] — SuperPoint 全文訳（appendix 含む）
- [[translations/2020-learning-video-stabilization]] — 動画安定化（optical flow）全文訳
- [[translations/2020-superglue]] — SuperGlue 全文訳
- [[translations/2021-loftr]] — LoFTR 全文訳
- [[translations/2021-droid-slam]] — DROID-SLAM 全文訳（appendix 含む）
- [[translations/2022-dpvo]] — DPVO 全文訳（本文 Sec1–5、appendix 除く）
- [[translations/2023-lightglue]] — LightGlue 全文訳（appendix 含む）
- [[translations/2023-aliked]] — ALIKED 全文訳
- [[translations/2024-efficient-loftr]] — Efficient LoFTR 全文訳（appendix 含む）
- [[translations/2023-understanding-sfm]] — Understanding SfM 全文訳
- [[translations/2023-charuco-boards-opencv]] — Using ChArUco boards in OpenCV 全文訳（コード含む）
- [[translations/2024-camera-calibration-explained]] — Camera Calibration Explained 全文訳（図9枚・コード含む）
- [[translations/mathworks-camera-calibration]] — What Is Camera Calibration?（MATLAB）全文訳（K・歪み式・図7枚）
- [[translations/2025-vggt]] — VGGT 全文訳
- [[translations/2023-imuposer]] — IMUPoser 全文訳（本文 Sec1–11、図9枚・表2）

## Concepts

- [[image-matching]] — 画像マッチング／局所特徴マッチング（検出器ベース vs 検出器フリー）
- [[structure-from-motion]] — SfM（複数視点画像からカメラ姿勢＋3D 構造を同時推定する標準パイプライン）
- [[simultaneous-localization-and-mapping]] — SLAM（逐次・リアルタイムに地図構築と自己位置推定を同時実行）
- [[visual-odometry]] — VO（映像からカメラの自己運動を逐次推定。ループ閉じ込み無しの SLAM フロントエンド）
- [[multi-view-stereo]] — MVS（既知カメラ下で密な深度・点群を復元。feed-forward 化の流れ）
- [[optical-flow]] — オプティカルフロー（連続フレーム間の画素単位の動きベクトル場）
- [[video-stabilization]] — 動画安定化（手ぶれ等のカメラ運動を除去）
- [[bundle-adjustment]] — バンドル調整（再投影誤差最小化で全姿勢・3D 点を一括最適化。SfM/SLAM の共通核）
- [[camera-calibration]] — カメラ校正（内部パラメータ・レンズ歪みを再投影誤差最小化で推定。幾何系の最上流）
- [[pose-estimation]] — 姿勢推定（カメラ/物体の回転・並進を推定。PnP・fiducial マーカー・SfM/SLAM の核）
- [[human-pose-estimation]] — 人体姿勢推定（人体の関節配置を推定。RGB/深度/IMU 系。pose-estimation とは同名別概念）

略称リダイレクト: `SfM → [[structure-from-motion]]`、`SLAM → [[simultaneous-localization-and-mapping]]`、`VO → [[visual-odometry]]`、`MVS → [[multi-view-stereo]]`、`BA → [[bundle-adjustment]]`、`PnP → [[pose-estimation]]`、`HPE → [[human-pose-estimation]]`、`intrinsics → [[camera-calibration]]` をここに併記する。

## Methods

- [[methods/superpoint]] — SuperPoint（自己教師あり検出＋記述の深層 front-end、Homographic Adaptation）
- [[methods/aliked]] — ALIKED（疎な変形記述子ヘッド SDDH で軽量・幾何不変な front-end）
- [[methods/superglue]] — SuperGlue（GNN＋attention＋最適輸送の検出器ベース matcher、learnable middle-end）
- [[methods/lightglue]] — LightGlue（SuperGlue 後継、適応計算で高速・学習容易な深層 matcher）
- [[methods/loftr]] — LoFTR（Local Feature TRansformer, 検出器フリーな準密マッチング）
- [[methods/efficient-loftr]] — Efficient LoFTR（集約注意＋2段階相関で約2.5倍高速化した LoFTR 後継）
- [[methods/droid-slam]] — DROID-SLAM（微分可能 Dense BA を組み込んだ深層視覚 SLAM）
- [[methods/dpvo]] — DPVO（疎パッチ＋微分可能 sparse BA の深層ビジュアルオドメトリ。DROID-SLAM を軽量・高速化）
- [[methods/imuposer]] — IMUPoser（民生 IMU 1〜3 個で全身姿勢を推定。双方向 LSTM→SMPL。非ビジョン隣接）

- 未作成（dangling）: [[methods/smpl]]（統計的人体メッシュモデル）
- [[methods/vggt]] — VGGT（全 3D 属性を 1 発で出す feed-forward 3D 基盤 Transformer）

略称リダイレクト（例: `3DGS → [[methods/3d-gaussian-splatting]]`）はここに併記する。

- 未作成（dangling）: [[methods/colmap]]（標準 SfM/MVS）, [[methods/dust3r]]（2 枚直接 3D 復元の起点）

## Datasets

- [[datasets/hpatches]] — HPatches（平面ホモグラフィ・ベンチマーク。検出器/記述子/マッチング評価）
- [[datasets/scannet]] — ScanNet（屋内 RGB-D、姿勢・深度付き。屋内マッチング/姿勢推定の標準）
- [[datasets/megadepth]] — MegaDepth（屋外インターネット写真、SfM 再構成・深度付き）

- 未作成（dangling）: [[datasets/ms-coco]]（SuperPoint 自己教師学習）, [[datasets/kitti]]（運転）, [[datasets/tanks-and-temples]]（広ベースライン復元）, [[datasets/tartanair]]（合成 SLAM・DROID/DPVO 訓練）, [[datasets/euroc]]（MAV SLAM/VO ベンチ）, [[datasets/realestate10k]]（VGGT 評価・動画安定化の訓練）, [[datasets/amass]]（mocap 統合・IMUPoser 訓練）, [[datasets/dip-imu]]（IMU mocap・人体姿勢評価）

## Questions

- [[questions/ar-marker-pose-estimation]] — AR マーカーでのカメラ姿勢推定（なぜできるか／種類と使い分け／具体的方法。web 調査込み）
