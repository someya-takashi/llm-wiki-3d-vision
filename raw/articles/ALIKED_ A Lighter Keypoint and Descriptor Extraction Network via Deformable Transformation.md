---
title: "ALIKED: A Lighter Keypoint and Descriptor Extraction Network via Deformable Transformation"
source: "https://ar5iv.labs.arxiv.org/html/2304.03608"
author:
published:
created: 2026-06-03
description: "Image keypoints and descriptors play a crucial role in many visual measurement tasks. In recent years, deep neural networks have been widely used to improve the performance of keypoint and descriptor extraction. Howeve…"
tags:
  - "clippings"
---
Xiaoming Zhao, Xingming Wu, Weihai Chen\*,, Peter C. Y. Chen, Qingsong Xu, and Zhengguo Li, This work was supported by the National Nature Science Foundation of China under Grant No. 61620106012, the Key Research and Development Program of Zhejiang Province under Grant No. 2020C01109, and A\*STAR of Singapore under Robotics Horizontal Technology Coordinating Office Project C221518005. (Corresponding authors: Weihai Chen.)Xiaoming Zhao, Xingming Wu, and Weihai Chen are with the School of Automation Science and Electrical Engineering, Beihang University, Beijing, 100191, China (e-mail: xmzhao@buaa.edu.cn, wxmbuaa@163.com, and whchen@buaa.edu.cn).Qingsong Xu is with Department of Electromechanical Engineering, Faculty of Science and Technology, University of Macau, Taipa, Macau, China (e-mail: qsxu@um.edu.mo).Peter C. Y. Chen is with the Department of Mechanical Engineering, National University of Singapore, Singapore (email: mpechenp@nus.edu.sg).Zhengguo Li is with SRO Department, Institute for Infocomm Research, Agency for Science, Technology and Research (A\*STAR), 1 Fusionopolis Way, #21-01, Connexis South Tower, Singapore 138632 (email: ezgli@i2r.a-star.edu.sg).

###### Abstract

Image keypoints and descriptors play a crucial role in many visual measurement tasks. In recent years, deep neural networks have been widely used to improve the performance of keypoint and descriptor extraction. However, the conventional convolution operations do not provide the geometric invariance required for the descriptor. To address this issue, we propose the Sparse Deformable Descriptor Head (SDDH), which learns the deformable positions of supporting features for each keypoint and constructs deformable descriptors. Furthermore, SDDH extracts descriptors at sparse keypoints instead of a dense descriptor map, which enables efficient extraction of descriptors with strong expressiveness. In addition, we relax the neural reprojection error (NRE) loss from dense to sparse to train the extracted sparse descriptors. Experimental results show that the proposed network is both efficient and powerful in various visual measurement tasks, including image matching, 3D reconstruction, and visual relocalization.

## I Introduction

Efficient and robust extraction of image keypoints and descriptors is critical for many resource-constrained visual measurement applications, such as simultaneous localization and mapping (SLAM) [^1], computational photography [^2], and visual place recognition [^3]. Early methods for keypoint detection and descriptor extraction relied on human heuristics [^4] [^5] [^6]. However, these hand-crafted methods are not sufficiently efficient and robust. To address these issues, many data-driven approaches based on deep neural networks (DNNs) have emerged in recent years. Initially, DNNs were used to extract descriptors of image patches at predefined keypoints [^7]. Subsequently, the mainstream approach became the extraction of keypoints and descriptors with a single network [^8] [^9] [^10], which can often extract more robust keypoints and discriminative descriptors than hand-crafted methods [^11]. We refer to these methods as map-based methods because they estimate a score map and a descriptor map using two heads: the score map head (SMH) and the descriptor map head (DMH). Then they extract keypoints and descriptors from the score map and descriptor map, respectively.

Existing map-based methods use fixed-size vanilla convolutions to encode images, which lack the geometric invariance that is essential for image matching performance. This problem can be alleviated by estimating the scale and orientation of the descriptors on the image [^12] [^13] [^14] [^9]. However, the scale and orientation can only model affine transformations of the image features, not any geometric transformations of the image features. We observe that the deformable convolution network (DCN) [^15] can model any geometric transformation by adjusting the offset for each pixel in the convolution, thereby improving the representational capabilities of the descriptors. Unfortunately, DCN [^15] introduces additional computations when computing the dense descriptor map, which slows down the running speed. In order to improve the running speed when extracting deformable descriptors like DCN [^15], we propose the Sparse Deformable Descriptor Head (SDDH). We studied existing map-based methods and found that the DMH has many redundant convolutions in areas without keypoints, leading to a high computational cost for descriptor extraction. The SDDH extracts deformable descriptors only at detected keypoints rather than on the entire dense feature map, making it more efficient since keypoints are usually fewer than dense image features. In addition, the SDDH estimates offsets at M sample locations, inspired by deformable image alignment [^16], instead of using fixed-size convolutional grids like DCN [^15]. The estimated offsets are used to construct descriptors, and M can be any positive integer, making the SDDH more flexible and efficient in modeling deformable descriptors.

Afterward, we propose A LIghter Keypoint and descriptor Extraction network with Deformable transformation (ALIKED) for visual measurement using the SDDH. However, the SDDH extracts only sparse descriptors, which means there are no descriptor maps for constructing neural reprojection error (NRE) loss [^17] [^10]. To address this challenge, we propose an elegant solution to relax the NRE loss from dense to sparse. Instead of constructing dense probability maps, we construct sparse probability vectors for sparse descriptors, and minimize the distance between the sparse matching and reprojection probability vectors. This approach not only overcomes the challenge of lacking dense descriptor maps but also reduces redundant computations during network training, resulting in significant memory savings on the graphics processing unit (GPU).

Overall, the main contributions of this paper are as follows:

- We propose the SDDH for efficient extraction of deformable descriptors, greatly reducing redundant computations and allowing the modeling of any geometric transformation.
- We develop the ALIKED network for visual measurement using the SDDH, which includes an elegant solution to relax the NRE loss from dense to sparse, allowing sparse descriptor training for NRE loss and reducing redundant computations during network training.
- Experimental results demonstrate that the ALIKED network achieves excellent performance in various visual measurement tasks, including image matching, 3D reconstruction, and visual localization.

For quick reference, Table I lists the most commonly used abbreviations in this paper. The rest of the paper is organized as follows: Section II reviews the deep learning-based keypoint and descriptor extraction methods for visual measurements. Section III first introduces the overall network architecture, and then section IV and section V present the SDDH and the loss functions, respectively. Section VI presents the comparisons with state-of-the-art (SOTA) methods and ablation studies, and we conclude our work in Section VII.

## II Related Works

In this section, we review the geometric modeling for descriptor extraction, the deep learning-based keypoint extraction network used in visual measurement systems, and the use of deformable convolutions in neural networks.

### II-A Geometric Invariant Descriptor Extraction

In hand-crafted methods, the geometric invariance of descriptors is typically defined in two aspects: scale invariance and orientation invariance. For example, SIFT [^4] estimates the scale of each detected keypoint in the scale space and computes the keypoint orientation based on the histogram of image gradients. SIFT also extracts image patches using the estimated scale and orientation and constructs descriptors based on these image patches. On the other hand, ORB [^5] features extract orientations only for keypoints at the center of mass for efficiency, then the image patches are rotated to achieve orientation invariance.

In terms of learning methods, there are two main approaches: patch-based descriptor extraction methods and joint keypoint and descriptor learning methods. Patch-based methods [^18] [^19] [^20] [^7] [^21] as well as most joint keypoint and descriptor learning methods [^8] [^22] [^23] rely on data augmentation to achieve scale and orientation invariance. Some of the joint learning methods explicitly model the orientation and scale for keypoints. For example, LIFT [^12] mimics the SIFT [^4] by detecting keypoints, estimating their orientations, and extracting descriptors with different neural networks. It estimates the orientation and scale for keypoints with a neural network and applies the transformation to the obtained features for orientation- and scale-invariant descriptor extraction. Similarly, AffNet [^24], UCN [^25], and LF-Net [^14] estimate affine parameters and apply affine transformations on image features using Spatial Transformer Networks (STN) [^26] to extract affine invariant descriptors. GIFT [^13] first generates groups of images with different scales and orientations, and then extracts features from these images to produce scale and orientation invariant descriptors. HDD-Net [^27] suggests rotating the convolution kernels instead of the features to extract rotation invariant descriptors.

In the above methods, the geometric transformation is predefined as an affine transformation. Inspired by the ASLFeat [^9], the proposed network ALIKED also employs DCN to extract geometric invariant features. Moreover, based on the deformable philosophy of DCN [^15], we design the SDDH module to efficiently extract geometric invariant descriptors.

TABLE I: The most commonly used abbreviations in this paper.

| Abbreviation | Explanation |
| --- | --- |
| ALIKED | The proposed method. |
| CNN | Convolutional Neural Network. |
| DCN | Deformable Convolution Network. |
| DKD | Differentiable Keypoint Detection. |
| DMH | Descriptor Map Head. |
| DNNs | Deep Neural Networks. |
| FPS | Frames Per Second. |
| GFLOPs | Giga FLoating-point OPerations. |
| GPU | Graphics Processing Unit. |
| mAA | mean Average Accuracy. |
| MHA | Mean Homography Accuracy. |
| MMA | Mean Matching Accuracy. |
| mNN | mutual Nearest Neighbor. |
| MP | Million numbers of Parameters. |
| MS | Matching Score. |
| NMS | Non-Maximum Suppression. |
| NRE | Neural Reprojection Error. |
| NSGD | Normalized Symmetric Geometric Distance. |
| PPC | Performance Per Cost. |
| Rep | Repeatability. |
| SDDH | Sparse Deformable Descriptor Head. |
| SLAM | Simultaneous Localization And Mapping. |
| SMH | Score Map Head. |
| SOTA | State-Of-The-Art. |
| TL | Track Length. |

### II-B Joint Keypoint and Descriptor Learning

Many studies propose to jointly estimate the score map and the descriptor map, detect keypoints from the score map, and sample descriptors from the descriptor map. The SuperPoint [^8] proposes a lightweight network that is trained on homography image pairs generated from Homographic Adaptation. R2D2 [^28] computes the repeatability and reliability maps for keypoint detection, and it trains the descriptors with AP loss. Suwichaya recently added a low-level feature LLF detector to the R2D2 to improve keypoint accuracy [^29]. DISK [^22] uses reinforcement learning to train the score map and descriptor map. ALIKE [^10] has a differentiable keypoint detection module for accurate keypoint training and has the lightest network, thereby allowing its application in real-time visual measurement applications. D2-Net [^23] does not estimate the score map with the network, but rather detects keypoints with channel and spatial maxima on the feature map. However, because it extracts keypoints from a low-resolution feature map, D2-Net [^23] lacks accuracy in keypoint localization. ASLFeat [^9] uses a multi-level feature to detect the keypoint and models the local shape with deformable convolutions to improve localization accuracy and descriptors. D2D [^30], inspired by D2-Net [^23], detects keypoints on a feature map using a descriptor map and absolute and relative saliency. Rao et al. proposed the hierarchical view consistency for general feature descriptors [^31] for visual measurements.

Despite significant advances in joint keypoint and descriptor learning, their complexity remains the primary obstacle to visual measurement applications. Most of these methods extract dense but expensive descriptor maps to improve matching performance, which is computationally expensive. To address this problem, we extract descriptors on deformable local features for each sparse keypoint instead of dense descriptor maps. As a result, we improve the lightweight ALIKE [^10] and propose ALIKED with deformable features and descriptor extraction using computational budget savings.

![Refer to caption](https://ar5iv.labs.arxiv.org/html/2304.03608/assets/x1.png)

Figure 1: The network architecture of ALIKED. The input image 𝑰 \\boldsymbol{I} is initially encoded into multi-scale features { 𝑭 1, 2 3 4 } subscript \\{\\boldsymbol{F}\_{1},\\boldsymbol{F}\_{2},\\boldsymbol{F}\_{3},\\boldsymbol{F}\_{4}\\} with encoding block1 to block4, and the number of channels of i 𝑖 \\boldsymbol{F}\_{i} is c 𝑐 c\_{i} (detailed settings are listed in Table II ). Then, the multi-scale features are aggregated with upsample blocks (ublock4 to ublock1), and the output features u superscript 𝑢 \\boldsymbol{F}\_{i}^{u} are concatenated to obtain the final image feature \\boldsymbol{F}. The Score Map Head (SMH) extracts the score map 𝑺 \\boldsymbol{S} with followed by a Differentiable Keypoint Detection (DKD) module 10 to detect the keypoints 𝒑 … \\{\\boldsymbol{p}\_{1},\\boldsymbol{p}\_{2},...\\}. The SDDH (as shown in Fig. and is proposed in Section IV ) then efficiently extracts deformable invariant descriptors at the detected keypoints. “BN”, “poolingN”, and “DCN3x3” denote batch normalization, N × 𝑁 N\\times N average pooling, and 3\\times 3 deformable convolution 15, respectively.

### II-C Deformable Convolutions in Neural Networks

Regular CNNs have fixed convolutional kernels, which limits the ability to exploit long-range information. To address this issue, the deformable convolution introduces learnable offsets for convolution kernels [^32] [^15]. This approach has been shown to be effective in high-level tasks such as object detection [^33], semantic segmentation [^32], action recognition [^34], and human pose estimation [^35]. It has also been widely used in low-level tasks, including video super-resolution [^36], high dynamic range images [^37], and video frame interpolation [^38]. The DCN has also been used in ASLFeat for descriptor extraction [^9]. However, ASLFeat only uses the DCN to compute dense features, while the proposed SDDH is specifically designed for efficient sparse descriptor extraction.

TABLE II: The network configurations. “ $c_{i}$ ” denotes the channel numbers of features in the $i$ -th block, and “ $dim$ ” is the dimension of the output descriptor.

| Models | $c_{1}$ | $c_{2}$ | $c_{3}$ | $c_{4}$ | $dim$ |
| --- | --- | --- | --- | --- | --- |
| Tiny (-T) | 8 | 16 | 32 | 64 | 64 \[t\] |
| Normal (-N) | 16 | 32 | 64 | 128 | 128 |
| Large (-L) | 32 | 64 | 128 | 128 | 128 <sup>*</sup> |

- In the large model, the descriptor head has two $1\times 1$ conv layers [^10].

In recent years, the vision transformer [^39] has received considerable attention for its impressive performance. However, this model inherits the multi-head self-attention mechanism [^40], resulting in high computational burden during image feature extraction. To address this problem, the deformable DETR model proposes the use of DCN to attend to a small set of sample positions [^41]. More recently, InternImage introduced DCNv3 [^42], which not only reduces the computational burden of vision transformers, but also achieves state-of-the-art performance on basic vision tasks. Our approach follows a similar philosophy to that of InternImage [^42]. We compute descriptors only on sparse keypoints, thereby improving both the computational efficiency and the performance.

## III Network Architecture of ALIKED

In this section, we will first introduce the overall architecture of ALIKED. As shown in Fig. 1, ALIKED consists of three components: feature encoding, feature aggregation, and keypoint and descriptor extraction. Then, in next section, we will present the inspirations and design considerations of SDDH in ALIKED.

### III-A Feature Encoding

The feature encoder transforms the input image $\boldsymbol{I}\in\mathbb{R}^{H\times W\times 3}$ into multi-scale features ${\boldsymbol{F}_{1},\boldsymbol{F}_{2},\boldsymbol{F}_{3},\boldsymbol{F}_{4}}$ using four encoding blocks, each with a channel range from $c_{1}$ to $c_{4}$ (detailed settings are listed in Table II). The first block, as shown in Fig. 1, consists of two convolutions that extract low-level image features $\boldsymbol{F}_{1}$. To cover larger receptive fields and increase computational efficiency, the second block uses $2\times 2$ average pooling to downsample $\boldsymbol{F}_{1}$. The third and fourth blocks first downsample the features using $4\times 4$ average pooling and then extract the image features (Section IV) using the residual block with $3\times 3$ DCNs [^15]. To improve convergence, the ALIKED model uses SELU [^43] activation functions instead of ReLU [^44].

### III-B Feature Aggregation

The feature aggregation part is responsible for aggregating multi-scale features $\{\boldsymbol{F}_{1},\boldsymbol{F}_{2},\boldsymbol{F}_{3},\boldsymbol{F}_{4}\}$ for both localization and representation abilities. As shown in Fig. 1, four ublocks are used to aggregate these features. Each ublock consists of a $1\times 1$ convolution and an upsample layer to align the dimensions and resolutions of the multi-scale features. By concatenating these aligned features $\{\boldsymbol{F}_{1}^{u},\boldsymbol{F}_{2}^{u},\boldsymbol{F}_{3}^{u},\boldsymbol{F}_{4}^{u}\}$, we obtain the aggregated feature $\boldsymbol{F}$ for keypoint and descriptor extraction.

### III-C Differentiable Keypoint Detection

For keypoint detection, the Score Map Head (SMH) estimates the score map $\boldsymbol{S}\in\mathbb{R}^{H\times W}$ using the aggregated feature $\boldsymbol{F}$. As shown in Fig. 1, the SMH first uses a $1\times 1$ convolution layer to reduce the feature channels to eight, followed by two $3\times 3$ convolution layers for feature encoding. Finally, a $3\times 3$ convolution layer and a sigmoid activation layer are used to obtain the score map $\boldsymbol{S}$.

ALIKED uses Differentiable Keypoint Detection (DKD) [^10] to detect trainable differentiable keypoints. As shown in Fig. 1, the DKD module first applies non-maximum suppression (NMS) to the score map $\boldsymbol{S}$ to identify local maxima. The pixel-level keypoints are then determined by setting a threshold for the local maximum scores. The DKD module further improves the accuracy of the pixel-level keypoints by refining their positions with softargmax on the local patches, thus extracting differentiable subpixel keypoints ($\boldsymbol{P}={\boldsymbol{p}_{1},\boldsymbol{p}_{2},...}$). By using these differentiable keypoints $\boldsymbol{P}$, we can directly optimize the reprojection error of the corresponding keypoints between images (as described in Section V-A) to train the score map.

## IV Sparse Deformable Descriptor Head

In this section, we present the Sparse Deformable Descriptor Head in the ALIKED, as shown in Fig. 1.

### IV-A Deformable Invariant Descriptor Modeling

Existing hand-craft methods [^4] model the geometric invariance of descriptors with the affine transformation on a local image patch as

$$
\begin{bmatrix}x^{\prime}\\
y^{\prime}\\
1\end{bmatrix}=\begin{bmatrix}\boldsymbol{A}&\boldsymbol{b}\\
\boldsymbol{0}&1\end{bmatrix}\begin{bmatrix}x\\
y\\
1\end{bmatrix},
$$

where $[x,y,1]^{T}$ and $[x^{\prime},y^{\prime},1]^{T}$ are the homogeneous coordinates before and after the transformation, respectively. $\boldsymbol{A}\in\mathbb{R}^{2\times 2}$ and $\boldsymbol{b}\in\mathbb{R}^{2}$ denote the affine matrix and the bias, respectively. Unfortunately, conventional convolutions cannot directly preserve the affine invariance. To address this issue, some methods explicitly rotate and scale the images [^13] or convolution kernels [^27] with predefined degrees and scales. However, the local shape of the image keypoints can be much more complex than the affine transformation. Therefore, we model the geometric transformation as the following deformable transformation:

$$
\begin{bmatrix}x^{\prime}\\
y^{\prime}\\
\end{bmatrix}=\begin{bmatrix}x\\
y\\
\end{bmatrix}+\begin{bmatrix}\Delta x\\
\Delta y\\
\end{bmatrix},
$$

where $[\Delta x,\Delta y]^{T}$ is the offset for each pixel around the keypoint. Unlike the affine transformation (1), which has six degrees of freedom for a local image patch, the deformable transformation (2) has a degree of freedom equal to the number of pixels. As a result, the deformable transformation can provide general geometric invariance for keypoint descriptors.

### IV-B The Design of Sparse Deformable Descriptor Head

Most learning-based keypoint and descriptor extraction methods [^8] [^28] [^10] first encode the image with a convolutional network into a dense descriptor map and then sample the descriptors from the dense descriptor map. However, extracting the dense descriptor map can be very inefficient. Based on the requirement of efficient and geometrically invariant descriptor extraction, we design the SDDH.

![Refer to caption](https://ar5iv.labs.arxiv.org/html/2304.03608/assets/x2.png)

Figure 2: The SDDH estimates M 𝑀 deformable sample positions on K × 𝐾 K\\times K keypoint feature patches ( = 5 K=5 in this example), samples supporting features on the feature map based on the deformable sample positions, encodes the supporting features, and aggregates them with convM for descriptor extraction.

![Refer to caption](https://ar5iv.labs.arxiv.org/html/2304.03608/assets/x3.png)

Figure 3: The DMH extracts a dense descriptor map by performing convolutions on the dense feature map 𝑭 \\boldsymbol{F}. The descriptors are then sampled from the dense descriptor map at keypoint locations.

#### IV-B1 DCN Revisited

The DCN [^15] estimates sample offsets in the convolution and can be used to extract deformable invariant features. Consider a point $\boldsymbol{p}$ on the feature map $\boldsymbol{F}\in\mathbb{R}^{H\times H\times dim}$. Let $\boldsymbol{p}_{i}\in\mathbb{R}^{2}$ denote the i-th sample position on local feature patches for $K\times K$ convolution (for example, if $K=3$, $\boldsymbol{p}_{i}\in\{(-1,-1),(-1,0),...,(1,1)\}$). The deformable convolution of feature $\boldsymbol{F}$ is given as

$$
\boldsymbol{F}^{\prime}(\boldsymbol{p})=\sum_{i=1}^{K^{2}}w(\boldsymbol{p}_{i})\boldsymbol{F}(\boldsymbol{p}+\boldsymbol{p}_{i}+\Delta\boldsymbol{p}_{i}),
$$

where $\boldsymbol{F}^{\prime}(\boldsymbol{p})\in\mathbb{R}^{dim}$ denotes the output feature, $\boldsymbol{w}\in\mathbb{R}^{K\times K}$ is the convolution weights, and $\Delta\boldsymbol{p}_{i}$ is the offset for the sample position $\boldsymbol{p}_{i}$. The DCN [^15] uses basic convolutions to estimate offsets and extract features, and is therefore suitable for geometrically related features extraction by stacking multiple layers. Therefore, we use DCN [^15] in block3 and block4 of ALIKED (Section III-A).

#### IV-B2 Descriptor Map Head Revisited

Existing methods [^8] [^28] [^10] use convolutional layers to encode a dense feature map $\boldsymbol{F}$ into a dense descriptor map, from which descriptors are sampled. We refer to this module as the DMH, as shown in Fig. 3. However, convolution on an image resolution feature map is computationally expensive, so some existing methods to downsample the feature map [^8] or use lightweight operations [^28] [^10] to extract the dense descriptor map. Consequently, the representational ability of the descriptors is limited. In contrast, we argue that the dense descriptor map is unnecessary since only sparse descriptors corresponding to keypoints are needed. By eliminating the dense descriptor map, the computational effort can be reduced, allowing the extraction of more powerful descriptors while achieving computational savings.

#### IV-B3 Sparse Deformable Descriptor Head

Although DCN [^15] can extract deformable invariant features, it cannot efficiently and effectively extract sparse descriptors because it performs dense and simple convolutions on the feature map. To address this issue, we propose the SDDH for efficient extraction of sparse deformable descriptors, which builds on the philosophy of DCN [^15], as shown in Fig. 2. For a given keypoint $\boldsymbol{p}\in\mathbb{R}^{2}$, the SDDH first extracts a feature patch $\boldsymbol{F}_{K\times K}$ of size $K\times K$, centered at $\boldsymbol{p}$ ($K=5$ in Fig. 2). Then it estimates the deformable sample position $\boldsymbol{p}^{s}\in\mathbb{R}^{M\times 2}$ for the keypoint $\boldsymbol{p}$:

$$
\boldsymbol{p}^{s}=\operatorname{conv1x1}(\operatorname{SELU}(\operatorname{convKxK}(\boldsymbol{F}_{K\times K}))),
$$

where the number of output channels for both $\operatorname{convKxK}$ and $\operatorname{conv1x1}$ is $2M$, but only $\operatorname{convKxK}$ has no padding. Using the deformable sample position $\boldsymbol{p}^{s}\in\mathbb{R}^{M\times 2}$, the SDDH samples the supporting features on the feature map using bilinear sampling. The descriptor $\boldsymbol{d}\in\mathbb{R}^{dim}$ is then obtained as

$$
\boldsymbol{d}=\sum_{i=1}^{M}w_{M}(\boldsymbol{p}_{i})\Phi(\boldsymbol{F}(\boldsymbol{p}+\boldsymbol{p}_{i}^{s})),
$$

where $\Phi(\boldsymbol{x})=\operatorname{SELU}(\operatorname{conv1x1}(\boldsymbol{x}))$. And $\boldsymbol{w}_{M}$ denotes the weights for convM (Fig. 2). The convM is the weighted summation operation (5), which is similar to the convolution except that it calculates over $M$ flexible positions instead of $K\times K$ fixed positions.

The SDDH differs from DCN [^15] in the following aspects:

- The DCN [^15] uses deformable convolutions on a dense feature map, while the SDDH extracts deformable features only for sparse keypoints. As a result, the SDDH can significantly reduce the computational cost, since the number of keypoints is usually much smaller than the number of image pixels.
- The DCN [^15] estimates $K\times K$ offsets for the convolution (as shown in equation (3)), while the SDDH estimates $M$ deformable sample positions. Unlike the DCN, which is limited by the requirement that the sampled positions are the fixed $K\times K$ grid, the SDDH can be used with any positive integer value of $M$. This makes the SDDH more flexible than the DCN in terms of both performance and computational efficiency.
- The DCN [^15] typically uses a simple network and is stacked with multilayers for feature extraction. In contrast, the SDDH uses a more sophisticated network to estimate the positions of deformable samples and extract deformable descriptors directly.

TABLE III: The efficiency comparison between DMH and SDDH. The details are discussed in Section IV-C.

<table><tbody><tr><td>Method</td><td colspan="2">DMH</td><td colspan="3">SDDH   </td></tr><tr><td>Stage</td><td>convolutions</td><td>descriptor sample</td><td>sample position estimation</td><td>feature sample</td><td>descriptor extraction   </td></tr><tr><td>Theoretical complexity</td><td><math><semantics><mrow><mi>H</mi> <mo></mo><mi>W</mi> <mo></mo><msup><mi>C</mi> <mn>2</mn></msup> <mo></mo><mrow><mo>(</mo><mrow><msup><mi>K</mi> <mn>2</mn></msup> <mo>+</mo> <mn>1</mn></mrow><mo>)</mo></mrow></mrow> <apply><ci>𝐻</ci> <ci>𝑊</ci> <apply><csymbol>superscript</csymbol> <ci>𝐶</ci> <cn>2</cn></apply> <apply><apply><csymbol>superscript</csymbol> <ci>𝐾</ci> <cn>2</cn></apply> <cn>1</cn></apply></apply> <annotation>HWC^{2}(K^{2}+1)</annotation></semantics></math></td><td><math><semantics><mrow><mn>4</mn> <mo></mo><mi>N</mi> <mo></mo><mi>C</mi></mrow> <apply><cn>4</cn> <ci>𝑁</ci> <ci>𝐶</ci></apply> <annotation>4NC</annotation></semantics></math></td><td><math><semantics><mrow><mn>2</mn> <mo></mo><mi>N</mi> <mo></mo><mi>M</mi> <mo></mo><mrow><mo>(</mo><mrow><mrow><msup><mi>K</mi> <mn>2</mn></msup> <mo></mo><mi>C</mi></mrow> <mo>+</mo> <mrow><mn>2</mn> <mo></mo><mi>M</mi></mrow></mrow><mo>)</mo></mrow></mrow> <apply><cn>2</cn> <ci>𝑁</ci> <ci>𝑀</ci> <apply><apply><apply><csymbol>superscript</csymbol> <ci>𝐾</ci> <cn>2</cn></apply> <ci>𝐶</ci></apply> <apply><cn>2</cn> <ci>𝑀</ci></apply></apply></apply> <annotation>2NM(K^{2}C+2M)</annotation></semantics></math></td><td><math><semantics><mrow><mn>4</mn> <mo></mo><mi>N</mi> <mo></mo><mi>M</mi> <mo></mo><mi>C</mi></mrow> <apply><cn>4</cn> <ci>𝑁</ci> <ci>𝑀</ci> <ci>𝐶</ci></apply> <annotation>4NMC</annotation></semantics></math></td><td><math><semantics><mrow><mn>2</mn> <mo></mo><mi>N</mi> <mo></mo><mi>M</mi> <mo></mo><msup><mi>C</mi> <mn>2</mn></msup></mrow> <apply><cn>2</cn> <ci>𝑁</ci> <ci>𝑀</ci> <apply><csymbol>superscript</csymbol> <ci>𝐶</ci> <cn>2</cn></apply></apply> <annotation>2NMC^{2}</annotation></semantics></math></td></tr><tr><td>Complexity (K=5, N=5000)</td><td>130.86G</td><td>2.56M</td><td>812.50M</td><td>64.00M</td><td>4096.00M</td></tr><tr><td>Complexity (K=3, N=1000)</td><td>50.33G</td><td>2.56M</td><td>21.06M</td><td>4.61M</td><td>294.91M</td></tr><tr><td>Running time (K=5, N=5000)</td><td>50.79ms</td><td>1.06ms</td><td>3.42ms</td><td>1.56ms</td><td>2.62ms</td></tr><tr><td>Running time (K=3, N=1000)</td><td>14.42ms</td><td>0.28ms</td><td>0.58ms</td><td>0.30ms</td><td>0.37ms</td></tr></tbody></table>

### IV-C Efficiency Comparison between DMH and SDDH

We demonstrate the efficiency of the SDDH by comparing its computational operations with those of the DMH on an $H\times W\times C$ feature map with $N$ keypoints. For the DMH with $\operatorname{convKxK}(\operatorname{SELU}(\operatorname{conv1x1}(\boldsymbol{x})))$ and a convolution kernel size of $K=5$, the equivalent SDDH is the one with $M=K^{2}$. Table III shows the theoretical and typical computational complexity and running time for the DMH and the SDDH.

For the DMH, the theoretical computational operations of $\operatorname{conv5x5}$ and $\operatorname{conv1x1}$ are $HWK^{2}C^{2}$ and $HWC^{2}$, respectively, for a total of $HWC^{2}(K^{2}+1)$. For bilinear sampling, the operations for sampling a descriptor from the descriptor map of channel $C$ are $4C$, and the operations for sampling $N$ descriptors are $4NC$. For the SDDH, the theoretical computational operations for estimating the deformable sample position of a keypoint are $(K^{2}C\times 2M+2M\times 2M)=2M(K^{2}C+2M)$, and the total operations for $N$ keypoints are $2NM(K^{2}C+2M)$. Sampling $M$ deformable features for $N$ keypoints would require $4NMC$ operations. At the descriptor extraction stage, the operations of $\operatorname{conv1x1}$ and $\operatorname{convM}$ are both $NMC^{2}$ for a total of $2NMC^{2}$.

To provide a more intuitive comparison, we report the typical complexity and running time of two configurations (K=5, N=5000) and (K=3, N=1000) when the feature map is $480\times 640\times 128$ in Table III. The running times were evaluated on a mid-end GPU, specifically the NVIDIA GeForce RTX 2060. In both cases, the DMH spends significant computational resources on convolutions to extract the dense descriptor map. In contrast, the SDDH only performs computations on sparse keypoint patches, making it much more efficient than the DMH. The superiority of the SDDH is more evident for smaller patch sizes and fewer keypoints.

## V The Loss Functions

In this section, we introduce the loss function used to train ALIKED. To supervise the keypoints, we adopt the reprojection loss and the dispersity peak loss originally proposed in ALIKE [^10]. Since there is no dense descriptor map available to compute the matching probability map, we propose to relax the Neural Reprojection Error (NRE) loss [^17] [^10] from dense to sparse. In addition, we introduce a reliable loss based on sparse descriptor similarity.

Considering an image pair $(\mathcal{I}_{A},\mathcal{I}_{B})$, the network extracts the score maps $\boldsymbol{S}_{A}$ and $\boldsymbol{S}_{B}$ from an image pair $(\mathcal{I}_{A},\mathcal{I}_{B})$, from which the the DKD module then detects the keypoints $\boldsymbol{P}_{A}\in\mathbb{R}^{N_{A}\times 2}$ and $\boldsymbol{P}_{B}\in\mathbb{R}^{N_{B}\times 2}$, respectively. Corresponding descriptors for $\boldsymbol{P}_{A}$ and $\boldsymbol{P}_{B}$ are denoted by $\boldsymbol{D}_{A}\in\mathbb{R}^{N_{A}\times dim}$ and $\boldsymbol{D}_{B}\in\mathbb{R}^{N_{B}\times dim}$, respectively. We define all loss functions as follows:

### V-A Reprojection Loss

Since the keypoints extracted from the ALIKED are differentiable, we can directly train the position of the keypoints using the reprojection distance [^10]. First, for a keypoint $\boldsymbol{p}_{A}$ in image $\mathcal{I}_{A}$, we warp it to image $\mathcal{I}_{B}$ using 3D perspective projection:

$$
\boldsymbol{p}_{AB}=\pi(d_{A}\boldsymbol{R}_{AB}\pi^{-1}(\boldsymbol{p}_{A})+\boldsymbol{t}_{AB}),
$$

where $\boldsymbol{R}_{AB}$ and $\boldsymbol{t}_{AB}$ denote the rotation and translation matrix from $\mathcal{I}_{A}$ to $\mathcal{I}_{B}$, respectively. $d_{A}$ represents the depth of $\boldsymbol{p}_{A}$, and $\pi(\boldsymbol{P})$ is the process to project a 3D point $\boldsymbol{P}=[X,Y,Z]^{T}$ to the image plane. In $\mathcal{I}_{B}$, we search for the nearest keypoint $\boldsymbol{p}_{B}$ to $\boldsymbol{p}_{AB}$, and their distance must be less than $th_{gt}$ pixels. This keypoint $\boldsymbol{p}_{B}$ is considered to be the matching keypoint of $\boldsymbol{p}_{A}$. Similarly, we also project the $\boldsymbol{p}_{B}$ back to $\mathcal{I}_{A}$ to obtain $\boldsymbol{p}_{BA}$. The reprojection loss of $(\boldsymbol{p}_{A},\boldsymbol{p}_{B})$ is defined as

$$
\mathfrak{L}_{rp}(\boldsymbol{p}_{A},\boldsymbol{p}_{B})=\frac{1}{2}(\left\lVert\boldsymbol{p}_{A}-\boldsymbol{p}_{BA}\right\rVert+\left\lVert\boldsymbol{p}_{B}-\boldsymbol{p}_{AB}\right\rVert),
$$

The overall reprojection loss $\mathfrak{L}_{rp}$ is then calculated as the average reprojection loss of all matching keypoints in both images.

### V-B Dispersity Peak Loss

The dispersity peak loss aims to maximize the scores precisely at the keypoint [^10]. In the DKD module, assuming a window size of $W$, we can obtain a $W\times W$ score patch $\boldsymbol{S}_{p}$ on the score map $\boldsymbol{S}$ corresponding to a keypoint $\boldsymbol{p}$. The dispersity peak loss is defined as the product of the softmax score of the patch and the distance between each coordinate $\boldsymbol{c}$ in $\boldsymbol{S}_{p}$ and the keypoint:

$$
\mathfrak{L}_{pk}(\boldsymbol{p})=\operatorname{mean}(\operatorname{softmax}(\boldsymbol{s}_{p})\cdot\left\lVert\boldsymbol{p}-\boldsymbol{c}\right\rVert),
$$

where $\cdot$ denotes the dot product, $\boldsymbol{s}_{p}\in\boldsymbol{S}_{p}$ represents the score in the patch, and the $\operatorname{softmax}$ function is defined as $\operatorname{softmax}(\boldsymbol{x})=\exp(\boldsymbol{x})/\sum_{i}\exp(\boldsymbol{x_{i}})$. To obtain the overall dispersity peak loss, we calculate the average dispersity peak loss for all keypoints in both images.

### V-C Sparse Neural Reprojection Error Loss

Theoretically, matching keypoints in different images should have identical descriptors. Conversely, the descriptors for non-matching keypoints should be distinct. One method to achieve this property is to use the dense NRE loss, which uses the cross-entropy loss to minimize the difference between the reprojection probability map and the matching probability map [^10]. However, the SDDH only produces sparse descriptors, and a descriptor map is not available for generating matching probability maps. To overcome this limitation, we relax the probability map from dense to sparse.

Let the descriptor of $\boldsymbol{p}_{A}$ be $\boldsymbol{d}_{A}$. Without the dense descriptor map, we can still define the reprojection probability $q_{r}(\boldsymbol{p}_{A},\boldsymbol{P}_{B})$ for $\boldsymbol{p}_{A}$ with respect to $\boldsymbol{P}_{B}$ as a binary vector, where a true element indicates the matching keypoint of $\boldsymbol{p}_{A}$ in $\boldsymbol{P}_{B}$. Similarly, we can also construct a matching similarity vector of $\boldsymbol{d}_{A}$ and $\boldsymbol{D}_{B}$ as follows:

$$
\operatorname{sim}(\boldsymbol{d}_{A},\boldsymbol{D}_{B})=\boldsymbol{D}_{B}\boldsymbol{d}_{A},
$$

where $\boldsymbol{D}_{B}\in\mathbb{R}^{N_{B}\times dim}$ is the descriptors for all keypoints in image $\mathcal{I}_{B}$. Then the matching probability vector is

$$
q_{m}(\boldsymbol{d}_{A},\boldsymbol{D}_{B})=\operatorname{softmax}((\operatorname{sim}(\boldsymbol{d}_{A},\boldsymbol{D}_{B})-1)/t_{des}),
$$

where $t_{des}$ controls the sharpness of the matching probability. Then we can define the sparse NRE loss as the cross-entropy (CE) between the reprojection probability vector $q_{r}(\boldsymbol{p}_{A},\boldsymbol{P}_{B})$ and the matching probability vector $q_{m}(\boldsymbol{d}_{A},\boldsymbol{D}_{B})$:

$$
\displaystyle\mathfrak{L}_{ds}(\boldsymbol{p}_{A},\mathcal{I}_{B})
$$
 
$$
\displaystyle=CE\left(q_{r}(\boldsymbol{p}_{A},\boldsymbol{P}_{B})\|q_{m}(\boldsymbol{d}_{A},\boldsymbol{D}_{B})\right)
$$
 
$$
\displaystyle=-\ln\left(q_{m}(\boldsymbol{d}_{A},\boldsymbol{d}_{B})\right),
$$

where $\boldsymbol{d}_{B}$ is the descriptor of the matching keypoint in $\mathcal{I}_{B}$. We can obtain sparse NRE loss $\mathfrak{L}_{ds}(\boldsymbol{p}_{B},\mathcal{I}_{A})$ for keypoint $\boldsymbol{p}_{B}$ in the same manner. The overall sparse NRE loss $\mathfrak{L}_{ds}$ is the average sparse NRE loss for all descriptors in both images.

### V-D Reliable Loss

The score map shows the probability of a pixel being a keypoint, but reliability should also be considered, as suggested in R2D2 [^28]. Areas of low texture that are not discriminative are unreliable and should not be considered keypoints. To account for these properties, we use a reliability loss to constrain the score map. We define the reliability of $\boldsymbol{p}_{A}$ with respect to $\mathcal{I}_{B}$ based on the matching similarity vector (9) as follows:

$$
r(\boldsymbol{p}_{A},\mathcal{I}_{B})=\operatorname{softmax}(\operatorname{sim}(\boldsymbol{d}_{A},\boldsymbol{D}_{B})/t_{rel}),
$$

where $t_{rel}$ is the temperature for the softmax function. The reliable loss for score map $\boldsymbol{S}_{A}$ with respect to $\mathcal{I}_{B}$ is then defined as follows:

$$
\mathfrak{L}_{re}(\boldsymbol{S}_{A},\mathcal{I}_{B})=\frac{1}{\hat{S}_{A}}\sum_{\begin{subarray}{c}\boldsymbol{p}_{A}\in\boldsymbol{P}_{A},\\
s_{A}=\boldsymbol{S}_{A}(\boldsymbol{p}_{A})\end{subarray}}(1-r(\boldsymbol{p}_{A},\mathcal{I}_{B}))*s_{A},
$$

where $\hat{S}_{A}$ represents the sum of the scores at keypoints. Unlike ALIKE [^10], we only constrain ${s}_{A}$ with $r(\boldsymbol{p}_{A},\mathcal{I}_{B})$ because it only models the reliability of $\boldsymbol{p}_{A}$. In this formulation, the division of the sum scores $\hat{S}_{A}$ normalizes the sum of the weighted scores. To obtain a lower loss value, scores with lower weight $(1-r(\boldsymbol{p}_{A},\mathcal{I}B))$ should have a higher value, which means that the score $s_{A}$ should be high when the reliability is higher, and vice versa. The $\mathfrak{L}{re}(\boldsymbol{S}_{B},\mathcal{I}A)$ can be obtained in the same way. The $\mathfrak{L}{re}(\boldsymbol{S}_{A},\mathcal{I}B)$ and $\mathfrak{L}{re}(\boldsymbol{S}_{B},\mathcal{I}_{A})$ summarize all the reliability losses of the keypoints $\boldsymbol{p}_{A}$ and $\boldsymbol{p}B$, respectively. Therefore, the overall reliability loss $\mathfrak{L}{re}$ is the average of the reliability losses of all keypoints.

### V-E Overall Loss

The overall loss function for training ALIKED is defined as a weighted sum of the four loss functions described above:

$$
\mathfrak{L}=\omega_{rp}\mathfrak{L}_{rp}+\omega_{pk}\mathfrak{L}_{pk}+\omega_{ds}\mathfrak{L}_{ds}+\omega_{re}\mathfrak{L}_{re},
$$

where $\omega{rp}$, $\omega_{pk}$, $\omega_{ds}$, and $\omega_{re}$ are the weights used to balance the losses. During network training, minimizing the dispersity peak loss is straightforward because it involves only a one-dimensional score map. However, minimizing the matching loss is more challenging because it involves high-dimensional descriptors. Therefore, we set $\omega_{pk}=0.5$ and $\omega_{ds}=5$ to compensate for these losses during the training process. The remaining two weights are both set to one during training.

## VI Experiments

In this section, we compare the proposed method with SOTA methods that are widely used in visual measurement tasks, including image matching, 3D reconstruction, and visual relocalization. We also perform ablation studies and analyze the limitations of the proposed network.

### VI-A Implementation Details

By adjusting the number of channels ($c_{i}$), three networks with different computation costs are designed, as shown in Table. II. We take the ALIKE-N [^10] as the baseline network because it has a good balance between running time and matching performance. The radius of the DKD module is two pixels, and keypoints with reprojection distances of less than five pixels are considered ground truth keypoint pairs during training. The normalization temperatures are $t_{det}=0.1$, $t_{des}=0.1$, and $t_{rel}=1$, which are carefully tuned for different tasks to ensure that the normalized distribution is neither too flat nor too sharp. We use the Adam optimizer [^45] with betas of 0.9 and 0.999 to train the networks. To train the score map, the top 400 keypoints are detected with the DKD, and another 400 more points are randomly sampled. To avoid repeating keypoints in the same area, we apply the NMS to these keypoints and construct the loss function using the remaining points. In the training, the images are resized to $800\times 800$, the batch size is 2, and the gradients are accumulated in 6 batches. We use perspective and homographic datasets together to train the proposed network:

- The MegaDepth dataset [^46] is used to train perspective image pairs. This dataset collects tourist photos of famous landmarks and uses COLMAP [^47] to reconstruct the depth and pose for each image. We use the sampled image pairs in the DISK [^22], which excludes the scenes from the IMW2020 validation and test sets [^11]. This dataset has a total of 135 scenes, with 10k image pairs for each scene.
- The R2D2 dataset [^28] is also used to train homographic image pairs. We use the synthetic image pairs on the Oxford and Paris retrieval datasets [^48] and the Aachen dataset [^49] as well as the synthetic style transferred image pairs on the Aachen dataset [^49].

We use ALIKED-\[N/T\](M) to denote the proposed normal/tiny (Table II) network with M sample locations (and K=3). We train three networks, namely, the tiny ALIKED-T(16) for real-time performance, the ALIKED-N(16) for the best balance between running time and matching performance, and the ALIKED-N(32) for better matching performance. We train these networks for 100K steps and select the best models based on their matching performance on the validation dataset.

### VI-B Comparisons with the state-of-the-arts

To evaluate the performance of the proposed method, we utilize the Intel i7-10700F CPU and NVIDIA GeForce RTX 2060 GPU, along with CUDA 10.2 and pytorch 1.11.0 as the software tools. We compare ALIKED with the following SOTA keypoint and descriptor extraction networks:

- D2-Net [^23]: a network that simultaneously performs description and detection from dense feature maps.
- LF-Net [^14]: a network that is trained with the virtual target in a two-branch setup.
- SuperPoint [^8]: a lightweight network that is trained with the Homographic Adaptation strategy.
- R2D2 [^28]: a network that jointly learns the repeatability and reliability maps for keypoint detection.
- ASLFeat [^9]: a network that improves the localization accuracy and geometric invariance of D2-Net [^23].
- DISK [^22]: a method that trains the keypoint and descriptor extraction network with reinforcement learning.
- ALIKE [^10]: a lightweight network with a differentiable keypoint detection module.

#### VI-B1 Real-time Performance

As shown in Table IV, ALIKED-T(16) has only 0.192M parameters. To assess the computational complexity, we measure the GFLOPs of different methods on $640\times 480$ images. Due to the sparse descriptor extraction strategy, the ALIKED networks have the lowest GFLOPs compared to existing methods. To compare the running speed, we test the frame rate on $640\times 480$ images with 1K keypoints. Although ALIKED-N(16) has lower GFLOPs than ALIKE-N [^10], its frame rate is 77.40FPS, which is slightly lower than that of ALIKE-N (84.96FPS), due to the fact that the gathering of image patches is not a standard operation and is not fully optimized (it takes about 1 ms in our implementation). This non-computational operation can be further optimized using low-level techniques. Nevertheless, ALIKED-T(16) achieves a running speed of 125.87 FPS with a matching and reconstruction performance comparable to existing methods (see below).

TABLE IV: The matching performance on the Hpatches [^50] dataset. “MP” denotes million numbers of parameters, GFLOPs, and frames per second (FPS) are evaluated using $640\times 480$ images with 1K keypoints. The top three best results are marked as red, green, and blue.

| Models | MP | GFLOPs | FPS | MMA@3 | MHA@3 |
| --- | --- | --- | --- | --- | --- |
| D2-Net(MS) [^23] | 7.635 | 889.40 | 7.63 | 37.29% | 38.33% \[t\] |
| LF-Net(MS) [^14] | 2.642 | 24.37 | 23.67\* | 55.60% | 57.78% |
| SuperPoint [^8] | 1.301 | 26.11 | 52.63 | 65.37% | 70.19% |
| R2D2(MS) [^28] | 0.484 | 464.55 | 4.10 | 75.77% | 71.48% |
| ASLFeat(MS) [^9] | 0.823 | 44.24 | 7.10\* | 72.44% | 73.52% |
| DISK [^22] | 1.092 | 98.97 | 11.81 | 77.59% | 70.56% |
| ALIKE-N [^10] | 0.318 | 7.91 | 84.96 | 70.78% | 75.74% |
| ALIKE-L [^10] | 0.653 | 19.68 | 56.66 | 70.50% | 76.85% \[b\] |
| ALIKED-T(16) | 0.192 | 1.37 | 125.87 | 72.99% | 78.70% \[t\] |
| ALIKED-N(16) | 0.677 | 4.05 | 77.40 | 74.43% | 77.22% |
| ALIKED-N(32) | 0.980 | 4.62 | 75.64 | 75.23% | 74.44% \[b\] |

- Due to environmental issues, the FPS of LF-Net(MS) [^14] and ASLFeat(MS) [^9] are estimated based on the performance ratio between different GPUs.

TABLE V: Stereo matching and multiview reconstruction results on the IMW test set [^11] (up to 2048 keypoints). “NF”, “Rep”, “PPC”, “NM”, “NL”, and “TL” denote the number of features, repeatability, performance per cost, number of matches, number of landmarks, and track length, respectively. The top three best results are marked as red, green, and blue.

<table><tbody><tr><td rowspan="2">Methods</td><td rowspan="2">GFLOPs</td><td colspan="6">Stereo</td><td colspan="6">Multiview   [t]</td></tr><tr><td>NF</td><td>Rep</td><td>MS</td><td>mAA(5°)</td><td>mAA(10°)</td><td>PPC</td><td>NM</td><td>NL</td><td>TL</td><td>mAA(5°)</td><td>mAA(10°)</td><td>PPC   [b]</td></tr><tr><td>D2-Net(MS) <sup><a href="#fn:23">23</a></sup></td><td>889.40</td><td>2045.6</td><td>16.80%</td><td>29.30%</td><td>6.06%</td><td>12.27%</td><td>0.01</td><td>2045.6</td><td>1999.4</td><td>3.01</td><td>17.77%</td><td>28.30%</td><td>0.03 [t]</td></tr><tr><td>SuperPoint <sup><a href="#fn:8">8</a></sup></td><td>26.11</td><td>2048.0</td><td>36.40%</td><td>63.00%</td><td>19.71%</td><td>28.97%</td><td>1.11</td><td>2048.0</td><td>1185.4</td><td>4.33</td><td>44.35%</td><td>54.66%</td><td>2.09</td></tr><tr><td>R2D2(MS) <sup><a href="#fn:28">28</a></sup></td><td>464.55</td><td>2048.0</td><td>42.90%</td><td>74.60%</td><td>27.20%</td><td>39.02%</td><td>0.08</td><td>2048.0</td><td>1225.9</td><td>4.28</td><td>53.13%</td><td>64.03%</td><td>0.14</td></tr><tr><td>ASLFeat(MS) <sup><a href="#fn:9">9</a></sup></td><td>77.58</td><td>2042.6</td><td>43.10%</td><td>74.90%</td><td>22.62%</td><td>33.65%</td><td>0.43</td><td>157.5</td><td>1106.6</td><td>4.42</td><td>45.28%</td><td>55.61%</td><td>0.72</td></tr><tr><td>DISK <sup><a href="#fn:22">22</a></sup></td><td>98.97</td><td>2048.0</td><td>44.80%</td><td>85.20%</td><td>38.72%</td><td>51.22%</td><td>0.52</td><td>526.4</td><td>2424.8</td><td>5.50</td><td>63.25%</td><td>72.96%</td><td>0.74</td></tr><tr><td>ALIKE-N <sup><a href="#fn:10">10</a></sup></td><td>7.91</td><td>1802.7</td><td>43.30%</td><td>81.10%</td><td>35.12%</td><td>47.18%</td><td>5.97</td><td>276.5</td><td>1644.2</td><td>4.97</td><td>59.18%</td><td>69.21%</td><td>8.75</td></tr><tr><td>ALIKE-L <sup><a href="#fn:10">10</a></sup></td><td>19.68</td><td>1770.6</td><td>42.90%</td><td>82.20%</td><td>37.24%</td><td>49.58%</td><td>2.52</td><td>298.3</td><td>1693.3</td><td>5.02</td><td>60.30%</td><td>70.22%</td><td>3.57 [b]</td></tr><tr><td>ALIKED-T(16)</td><td>1.37</td><td>2031.3</td><td>43.38%</td><td>84.01%</td><td>37.95%</td><td>50.38%</td><td>36.77</td><td>334.9</td><td>1830.6</td><td>5.24</td><td>60.31%</td><td>70.88%</td><td>51.74 [t]</td></tr><tr><td>ALIKED-N(16)</td><td>4.05</td><td>1934.2</td><td>46.30%</td><td>85.47%</td><td>39.53%</td><td>52.28%</td><td>12.91</td><td>401.3</td><td>1975.4</td><td>5.57</td><td>61.44%</td><td>71.78%</td><td>17.72</td></tr><tr><td>ALIKED-N(32)</td><td>4.62</td><td>1731.1</td><td>45.61%</td><td>85.90%</td><td>39.52%</td><td>52.23%</td><td>11.30</td><td>389.9</td><td>1853.2</td><td>5.58</td><td>61.67%</td><td>72.09%</td><td>15.59 [b]</td></tr></tbody></table>

![Refer to caption](https://ar5iv.labs.arxiv.org/html/2304.03608/assets/x4.png)

Figure 4: Visualization of the results of stereo matching and multiview reconstruction on IMW-val 11. For image matching (the first and third rows), the inliers are colored from green to yellow if they are correct (0 to 5 pixels in reprojection error) and red if they are incorrect (more than 5 pixels in reprojection error). For multiview reconstruction (the second and fourth rows), the red and blue points in the image denote the detected and registered keypoints, respectively. Best viewed in color and zoomed in at 400%.

#### VI-B2 Homography Image Matching

We compare the image matching performance of different methods on the Hpatches dataset [^50], which contains planar homography images of 57 illumination and 79 viewpoint scenes. Each scene contains five image pairs with ground truth homography matrices. According to D2Net [^23], eight unreliable scenes are excluded. We extract up to 5000 keypoints with a threshold of 0.2 on the score map and match their descriptors using the mutual Nearest Neighbor (mNN) matcher. Neither the learned matcher [^51] [^52] nor the direct image matcher [^53] [^54] [^55] are included, as they are beyond the scope of our study and are not comparable to the proposed method. Following previous works [^8] [^22] [^10], the following metrics are evaluated with an error threshold of three pixels (@3 in the following):

- MMA (mean matching accuracy): percentage of correct matches to all estimated putative matches.
- MHA (mean homography accuracy): percentage of correct image corners after the image is warped with the estimated homography matrix.
- MS (matching score): percentage of correct matches to all co-visible keypoints.

Table IV reports the MMA@3 and MHA@3 on the Hpatches dataset [^50]. Since the goal of image matching is to estimate the homography transformation, the MHA is more important than the MMA. Although the DISK [^22] achieves the highest MMA, its MHA is lower than that of ALIKE [^10] and ALIKED. In terms of MHA, the ALIKED-T(16) has the highest value of 78.70%, followed by ALIKE-N(16) (77.22%) and ALIKE-L (76.85%). Despite being a very tiny network, ALIKED-T(16) has the best MHA and a slightly lower MMA than the ALIKE-N, indicating that ALIKED-T(16) is well-balanced in terms of performance and speed.

TABLE VI: The matching performance on FM-Bench [^56]. %Recall, %Inlier, and #Corrs denote the percentage of correct pose estimations, the ratio of inlier matches, and the number of corresponding matches after the RANSAC, respectively. The suffix “-m” denotes the metrics before the RANSAC. The top three best results are marked as red, green, and blue.

<table><tbody><tr><td rowspan="2">Methods</td><td rowspan="2">GFLOPs</td><td colspan="4">TUM (indoor SLAM settings) <sup><a href="#fn:57">57</a></sup></td><td colspan="4">KITTI (driving settings) <sup><a href="#fn:58">58</a></sup></td></tr><tr><td>%Recall</td><td>%Inlier</td><td>%Inlier-m</td><td>#Corrs(-m)</td><td>%Recall</td><td>%Inlier</td><td>%Inlier-m</td><td>#Corrs(-m)</td></tr><tr><td>LF-Net(MS) <sup><a href="#fn:14">14</a></sup></td><td>24.37</td><td>53.00</td><td>70.97</td><td>56.25</td><td>143(851)</td><td>80.40</td><td>95.38</td><td>84.66</td><td>202(1045) [t]</td></tr><tr><td>D2-Net(MS) <sup><a href="#fn:23">23</a></sup></td><td>889.40</td><td>34.50</td><td>67.61</td><td>49.01</td><td>74(1279)</td><td>71.40</td><td>94.26</td><td>73.25</td><td>103(1832)</td></tr><tr><td>SuperPoint <sup><a href="#fn:8">8</a></sup></td><td>26.11</td><td>45.80</td><td>72.79</td><td>64.06</td><td>39(200)</td><td>86.10</td><td>98.11</td><td>91.52</td><td>73(392)</td></tr><tr><td>R2D2(MS) <sup><a href="#fn:28">28</a></sup></td><td>464.55</td><td>57.70</td><td>73.70</td><td>61.53</td><td>260(1912)</td><td>78.80</td><td>97.53</td><td>86.49</td><td>278(1804)</td></tr><tr><td>ASLFeat(MS) <sup><a href="#fn:9">9</a></sup></td><td>77.58</td><td>59.90</td><td>76.72</td><td>69.50</td><td>258(1332)</td><td>92.20</td><td>98.76</td><td>96.16</td><td>630(2222)</td></tr><tr><td>DISK <sup><a href="#fn:22">22</a></sup></td><td>98.97</td><td>59.70</td><td>74.85</td><td>68.45</td><td>240(1329)</td><td>90.20</td><td>98.63</td><td>97.34</td><td>506(2527)</td></tr><tr><td>ALIKE-N <sup><a href="#fn:10">10</a></sup></td><td>7.91</td><td>45.10</td><td>73.42</td><td>67.61</td><td>60(235)</td><td>89.60</td><td>98.79</td><td>95.76</td><td>169(687)</td></tr><tr><td>ALIKE-L <sup><a href="#fn:10">10</a></sup></td><td>19.68</td><td>43.70</td><td>87.49</td><td>82.82</td><td>81(368)</td><td>88.70</td><td>98.70</td><td>96.09</td><td>193(799) [b]</td></tr><tr><td>ALIKED-T(16)</td><td>1.37</td><td>59.20</td><td>75.62</td><td>66.94</td><td>104(578)</td><td>92.30</td><td>98.58</td><td>95.82</td><td>409(1405) [t]</td></tr><tr><td>ALIKED-N(16)</td><td>4.05</td><td>63.60</td><td>75.58</td><td>69.39</td><td>93(416)</td><td>92.10</td><td>98.56</td><td>96.12</td><td>315(981)</td></tr><tr><td>ALIKED-N(32)</td><td>4.62</td><td>58.20</td><td>75.91</td><td>69.57</td><td>71(301)</td><td>92.40</td><td>98.81</td><td>96.06</td><td>209(643) [b]</td></tr><tr><td rowspan="2">Methods</td><td rowspan="2">GFLOPs</td><td colspan="4">T&T (wide-baseline reconstruction) <sup><a href="#fn:59">59</a></sup></td><td colspan="4">CPC (wild reconstruction from web images) <sup><a href="#fn:60">60</a></sup></td></tr><tr><td>%Recall</td><td>%Inlier</td><td>%Inlier-m</td><td>#Corrs(-m)</td><td>%Recall</td><td>%Inlier</td><td>%Inlier-m</td><td>#Corrs(-m)</td></tr><tr><td>LF-Net(MS) <sup><a href="#fn:14">14</a></sup></td><td>24.37</td><td>57.40</td><td>66.62</td><td>60.57</td><td>54(362)</td><td>19.40</td><td>44.27</td><td>44.35</td><td>50(114) [t]</td></tr><tr><td>D2-Net(MS) <sup><a href="#fn:23">23</a></sup></td><td>889.40</td><td>68.40</td><td>71.79</td><td>55.51</td><td>78(2603)</td><td>31.30</td><td>56.57</td><td>49.85</td><td>84(1435)</td></tr><tr><td>SuperPoint <sup><a href="#fn:8">8</a></sup></td><td>26.11</td><td>81.80</td><td>83.87</td><td>70.89</td><td>52(535)</td><td>40.50</td><td>75.28</td><td>64.68</td><td>31(225)</td></tr><tr><td>R2D2(MS) <sup><a href="#fn:28">28</a></sup></td><td>464.55</td><td>73.00</td><td>80.81</td><td>65.31</td><td>84(1462)</td><td>43.00</td><td>82.40</td><td>67.28</td><td>91(954)</td></tr><tr><td>ASLFeat(MS) <sup><a href="#fn:9">9</a></sup></td><td>77.58</td><td>88.70</td><td>85.68</td><td>79.74</td><td>327(2465)</td><td>54.40</td><td>89.33</td><td>82.76</td><td>185(1159)</td></tr><tr><td>DISK <sup><a href="#fn:22">22</a></sup></td><td>98.97</td><td>86.60</td><td>87.08</td><td>82.73</td><td>365(3131)</td><td>59.10</td><td>89.75</td><td>86.30</td><td>310(2266)</td></tr><tr><td>ALIKE-N <sup><a href="#fn:10">10</a></sup></td><td>7.91</td><td>82.50</td><td>83.69</td><td>76.50</td><td>92(623)</td><td>40.00</td><td>87.48</td><td>82.81</td><td>80(362)</td></tr><tr><td>ALIKE-L <sup><a href="#fn:10">10</a></sup></td><td>19.68</td><td>86.50</td><td>84.04</td><td>76.61</td><td>91(589)</td><td>43.50</td><td>87.49</td><td>82.82</td><td>81(368) [b]</td></tr><tr><td>ALIKED-T(16)</td><td>1.37</td><td>89.90</td><td>86.19</td><td>80.87</td><td>274(1957)</td><td>56.20</td><td>90.12</td><td>84.60</td><td>200(1183) [t]</td></tr><tr><td>ALIKED-N(16)</td><td>4.05</td><td>92.10</td><td>86.70</td><td>81.55</td><td>233(1427)</td><td>58.00</td><td>90.68</td><td>85.99</td><td>183(1035)</td></tr><tr><td>ALIKED-N(32)</td><td>4.62</td><td>91.70</td><td>87.49</td><td>81.84</td><td>174(1077)</td><td>58.30</td><td>91.37</td><td>86.75</td><td>153(842) [b]</td></tr></tbody></table>

#### VI-B3 Pose Estimation and 3D Reconstruction

We evaluate the performance of stereo pose estimation and 3D reconstruction on the IMW benchmark [^11], where the images were taken by visitors at different times and places with different equipment. Therefore, the appearance of these images varies. We extract up to 2048 keypoints with a threshold of 0.1 on the score map for these images. The benchmark computes the angular difference between the estimated and ground truth translation and rotation vectors and takes the largest of the two as the pose error. The angular error is then thresholded to compute the average accuracy. The mAA(5°) and mAA(10°) are defined as the mean average accuracy when the angular error is less than 5°and 10°, respectively.

Table V shows the results of different learning methods on the test set, including repeatability, matching score, mAA, and performance per cost (PPC). The PPC metric is defined as the ratio of mAA(10°) to GFLOPs and is used to assess the tradeoff between computational cost and performance of each method. For the stereo matching task, the ALIKED-N(16) outperforms the current SOTA method DISK [^22] in terms of Rep, mAA(5°), and mAA(10°) by 1.5%, 0.81%, and 1.06%, respectively. This improvement can be attributed to the ability to model deformable features, resulting in better descriptors. As for the multiview 3D reconstruction task, ALIKED-N(32) performs better than most existing methods except DISK [^22]. This is because DISK produces more matches (NM) than ALIKED, which provides additional constraints in the bundle adjustment process and thus allows for better pose optimization results. However, we observe that the performance of ALIKED-N(32) is similar to that of ALIKED-N(16) on both stereo matching and 3D reconstruction tasks, possibly due to the marginal effect of increasing the number of sample locations beyond 16 on overall performance. Moreover, despite being a very tiny network, ALIKED-T(16) exhibits only slightly worse performance than the best existing methods on both the stereo matching and multiview reconstruction tasks. The PPC of ALIKED-T(16) on these tasks reaches 36.77 and 51.74, respectively, which is about six times higher than that of the best existing method ALIKE-N [^10].

![Refer to caption](https://ar5iv.labs.arxiv.org/html/2304.03608/assets/x5.png)

Figure 5: A failure case for image pairs with uneven textures. The green circles represent matched keypoints, the red and blue lines denote the ground truth and estimated epipolar lines.

For a more intuitive comparison, the matching and reconstruction results of different methods are visualized in Fig. 4. SuperPoint [^8], LF-Net [^14] and D2-Net [^23] all have poor matching performance with large viewpoint differences. For R2D2 [^28], the keypoint distribution is scattered, resulting in poorer localization and matches with larger errors (more yellow match lines). The keypoints of DISK [^22] are evenly distributed on the building, resulting in more error-prone matches (yellow match lines). The keypoints of ALIKED inherit the characteristics of ALIKE [^10] and are more concentrated in key regions, such as building edges and corners. Compared to DISK [^22], ALIKED contains fewer false matches, and compared to ALIKE [^10], ALIKED recovers more matches. These matches are useful for better matching and reconstruction accuracy.

We also perform comparisons on the FM-Bench [^56], which evaluates the extracted local features on four datasets, namely, the TUM SLAM dataset [^57], the KITTI driving dataset [^58], the Tanks and Temples (T&T) dataset [^59], and the Community Photo Collection (CPC) dataset [^60]. The Normalized Symmetric Geometric Distance (NSGD) of the image pairs is evaluated, and its threshold is set to 0.05 by default for the recall calculation. Table VI reports the results of the evaluation. In the experiments, we find a typical failure case in the TUM dataset [^57], which contains some image pairs with an uneven texture distribution (Fig. 5) and many textures on the background. Since the keypoints detected by ALIKED are mainly in texture-rich regions, although the matching results are correct, these matched keypoints are insufficient to establish the geometric constraints, which are not effective for estimating the fundamental matrix. Nevertheless, as shown in Table VI, ALIKED-N(16) achieves the best recall on the TUM [^57] and T&T [^59] datasets, while ALIKED-N(32) achieves the optimal recall on the KITTI dataset [^58]. Considering all metrics together, ALIEKD-N(32) achieves the best overall matching performance. The matching performance of ALIEKD-T(16) is also comparable to that of existing methods, despite its lower computational requirements.

TABLE VII: Visual relocalization results on the Aachen dataset [^49]. The top three best results are marked as red, green, and blue.

<table><tbody><tr><td rowspan="2">Methods</td><td colspan="3">up to 1024 keypoints</td><td colspan="3">up to 2048 keypoints   [t]</td></tr><tr><td>0.25m,2°</td><td>0.5m,5°</td><td>5m,10°</td><td>0.25m,2°</td><td>0.5m,5°</td><td>5m,10°   [b]</td></tr><tr><td>D2-Net(SS) <sup><a href="#fn:23">23</a></sup></td><td>64.3</td><td>78.6</td><td>91.8</td><td>74.5</td><td>85.7</td><td>96.9 [t]</td></tr><tr><td>D2-Net(MS) <sup><a href="#fn:23">23</a></sup></td><td>53.1</td><td>74.5</td><td>86.7</td><td>61.2</td><td>81.6</td><td>94.9</td></tr><tr><td>SEKD(SS) <sup><a href="#fn:61">61</a></sup></td><td>30.6</td><td>33.7</td><td>38.8</td><td>42.9</td><td>51.0</td><td>57.1</td></tr><tr><td>SEKD(MS) <sup><a href="#fn:61">61</a></sup></td><td>35.7</td><td>42.9</td><td>50.0</td><td>50.0</td><td>63.3</td><td>70.4</td></tr><tr><td>SuperPoint <sup><a href="#fn:8">8</a></sup></td><td>58.2</td><td>66.3</td><td>72.4</td><td>69.4</td><td>78.6</td><td>87.8</td></tr><tr><td>R2D2(MS) <sup><a href="#fn:28">28</a></sup></td><td>55.1</td><td>70.4</td><td>77.6</td><td>63.3</td><td>78.6</td><td>87.8</td></tr><tr><td>ASLFeat(SS) <sup><a href="#fn:9">9</a></sup></td><td>35.7</td><td>43.9</td><td>50.0</td><td>54.1</td><td>67.3</td><td>76.5</td></tr><tr><td>ASLFeat(MS) <sup><a href="#fn:9">9</a></sup></td><td>25.5</td><td>32.7</td><td>41.8</td><td>49.0</td><td>59.2</td><td>69.4</td></tr><tr><td>DISK <sup><a href="#fn:22">22</a></sup></td><td>60.2</td><td>72.4</td><td>81.6</td><td>70.4</td><td>82.7</td><td>94.9</td></tr><tr><td>ALIKE-N <sup><a href="#fn:10">10</a></sup></td><td>59.2</td><td>73.5</td><td>83.7</td><td>68.4</td><td>84.7</td><td>96.9</td></tr><tr><td>ALIKE-L <sup><a href="#fn:10">10</a></sup></td><td>66.3</td><td>76.5</td><td>86.7</td><td>74.5</td><td>87.8</td><td>98.0 [b]</td></tr><tr><td>ALIKED-T(16)</td><td>70.4</td><td>87.8</td><td>98.0</td><td>78.6</td><td>87.8</td><td>98.0 [t]</td></tr><tr><td>ALIKED-N(16)</td><td>73.5</td><td>85.7</td><td>98.0</td><td>80.6</td><td>87.8</td><td>99.0</td></tr><tr><td>ALIKED-N(32)</td><td>77.6</td><td>88.8</td><td>100.0</td><td>76.5</td><td>87.8</td><td>100.0 [b]</td></tr></tbody></table>

#### VI-B4 Visual (re-)localization

We test ALIKED on the Aachen Day-Night benchmark [^49], where we use the default configuration, extract keypoints with a score threshold of 0.1, and test the relocalization performance with up to 1024 and 2048 keypoints. The benchmark first creates a 3D map using the detected keypoints and descriptors from daytime images, uses the detected keypoints and descriptors from query night images to match the 3D map, and evaluates the percentage of correctly matched images under three error thresholds (i.e., (0.25m, 2°)/(0.5m,5°)/(5m,10°)). As shown in Table VII, ALIKED-N(32) has the best visual relocalization performance with up to 1024 and 2048 keypoints. When using up to 1024 instead of 2048 points, the relocalization performance of ALIKED-N(32) degrades slightly, thereby indicating that the extracted keypoints and descriptors of ALIKED-N are very robust. Furthermore, although the descriptor of ALIKED-T(16) has only 64 dimensions, it still outperforms the other methods, especially when only up to 1024 keypoints are used.

![Refer to caption](https://ar5iv.labs.arxiv.org/html/2304.03608/assets/x6.png)

Figure 6: Matching accuracy at different rotation angles (above) and scale differences (below).

![Refer to caption](https://ar5iv.labs.arxiv.org/html/2304.03608/assets/x7.png)

Figure 7: Visualization of the focus areas of deformable descriptors on (a) rotation, (b) scale, (c) homography, and (d) perspective image pairs. The detected keypoints and sample positions of the SDDH are marked as blue and red crosses, respectively, and the respective fields of deformable convolutions on the image are overlaid by green masks. Best viewed in color and zoomed in at 400%.

### VI-C Deformable Invariance Evaluation

To evaluate the deformable invariance of the extracted descriptors, we generate rotation and scaling images based on Hpatches [^50]. The reference images in 59 viewpoint scenes are selected and rotated from 0°to 45°with a step of 3°, yielding a total of 840 rotated image pairs. The reference images are scaled by $2^{-s}$, with an $s$ of between 0 and 3 and a step of 0.3, yielding a total of 560 scaled image pairs. We then compare the matching accuracy of ALIKED-N(16) with that of existing methods on these image pairs.

#### VI-C1 Rotation Invariance

As shown in the top chart of Fig. 6, ALIKED-N(16, rot) achieves the best rotation invariance, where ALIKED-N(16, rot) is the ALIKED-N(16) trained with rotation image pair augmentation. SuperPoint [^8] also achieves good rotation invariance because it was trained with Homography Adaptation, which includes rotation augmentation. Although ALIKED-N(16, rot) has good rotation invariance, it performs slightly worse in 3D reconstruction than ALIKED-N(16), which could be due to the fact that image orientation is an important cue in 3D reconstruction (as is the way humans can sense orientation), and our network implicitly learns to encode this orientation. As a result, rotation augmentation is not used in the training of other networks. Nevertheless, ALIKED-N(16) still outperforms the other methods except for SuperPoint [^8] in terms of rotation invariance.

#### VI-C2 Scale Invariance

As shown in the bottom chart of Fig. 6, among all single-scale matching methods, ALIKED-N(16) has the best matching accuracy. However, when the scale difference is larger than 4, all single-scale methods degrade to 0, indicating that they cannot handle large-scale differences. For multi-scale (MS) image matching, we use the same multi-scale matching strategy as R2D2(MS) [^28]. ALIKED-N(16, MS) degrades when the scale difference is as large as 8, which is much better than R2D2(MS) [^28], because the scaled image usually cannot perfectly match the target scale-difference image in multi-scale matching. As a result, scale invariance at small-scale differences can improve the multi-scale matching performance (and ALIKED-N(16) has a good scale invariance at small-scale differences).

#### VI-C3 Visualization of Deformable Descriptors

We visualize the deformable regions of the corresponding keypoints in four different image pairs in Fig. 7. The network focuses on the same local structures for the corresponding keypoints in different images. In Fig. 7(a), the network focuses on the main structure of the ship and rotates along with the image. In Fig. 7(b), the network does not change the focus area in different images. As a result, the relative receptive field in small-size images is larger than that in large images. Nevertheless, the sample positions of the SDDH change along with the scale, which can provide some scale invariance. Figs. 7(c) and 7(d) illustrate the focus areas of the corresponding keypoints in real-world homography and perspective image pairs, respectively. The proposed network can model the focus areas of the corresponding keypoints.

### VI-D Ablation Studies

In the ablation studies, we train the networks with different configurations for 10K steps and evaluate the last checkpoint on the Hpatches dataset [^50] and IMW-validation set [^11].

TABLE VIII: Ablation studies of NRE loss and training datasets. “M” and “H” denote the Megadepth [^50] and Homographic [^11] datasets, respectively. “NRE” indicates the type of NRE loss, “D” and “S” denote dense and sparse NRE losses, respectively. “Mem” denotes the GPU memory (GB) when the batch size is 1. The numbers 480 and 800 denote the image resolutions in the training. The metrics are expressed in percentages. The best results are marked as bold.

<table><tbody><tr><td colspan="2">Datasets</td><td rowspan="2">NRE</td><td rowspan="2">Mem</td><td colspan="3">Hpatches <sup><a href="#fn:50">50</a></sup></td><td colspan="2">IMW-val <sup><a href="#fn:11">11</a></sup>  </td></tr><tr><td>M <sup><a href="#fn:46">46</a></sup></td><td>H <sup><a href="#fn:28">28</a></sup></td><td>MMA@3</td><td>MHA@3</td><td>MS@3</td><td>mAA(10°)</td><td>MS@3  </td></tr><tr><td>480</td><td>-</td><td>D</td><td>11.1</td><td>64.87</td><td>74.26</td><td>36.56</td><td>60.62</td><td>86.19</td></tr><tr><td>480</td><td>-</td><td rowspan="3">S</td><td>3.2</td><td>63.55</td><td>72.78</td><td>32.63</td><td>56.51</td><td>83.60 [t]</td></tr><tr><td>800</td><td>-</td><td>7.2</td><td>61.77</td><td>71.67</td><td>31.98</td><td>60.19</td><td>86.47</td></tr><tr><td>800</td><td>800</td><td>9.6</td><td>70.72</td><td>75.93</td><td>44.24</td><td>54.43</td><td>83.51 [b]</td></tr></tbody></table>

TABLE IX: Ablation studies of network configurations. The row numbers before each configuration are quick indexes for reading the main text. “Stage1” includes feature extraction and keypoint detection, and “Stage2” involves descriptor extraction. The GFLOPs and running times are tested on $640\times 480$ images with 1K keypoints, and the test GPU is a middle-end NVIDIA GeForce RTX 2060. Other abbreviations are defined in Table X. The top three best results are marked as red, green, and blue.

<table><tbody><tr><td rowspan="2">Configurations</td><td colspan="2">GFLOPs</td><td colspan="4">Running time / ms</td><td colspan="3">Hpatches <sup><a href="#fn:50">50</a></sup></td><td colspan="2">IMW-val <sup><a href="#fn:11">11</a></sup></td></tr><tr><td>Stage1</td><td>Stage2</td><td>Extract</td><td>DKD</td><td>Desc</td><td>Total</td><td>MMA@3</td><td>MHA@3</td><td>MS@3</td><td>mAA(10°)</td><td>MS@3</td></tr><tr><td>1: Baseline</td><td colspan="2">7.99</td><td>10.76</td><td>1.44</td><td>0.22</td><td>12.42</td><td>70.72%</td><td>75.93%</td><td>44.24%</td><td>54.43%</td><td>83.51% [t]</td></tr><tr><td>2: Baseline+AVG+SELU</td><td colspan="2">7.99</td><td>10.76</td><td>1.44</td><td>0.22</td><td>12.42</td><td>70.78%</td><td>75.19%</td><td>41.28%</td><td>57.00%</td><td>82.29% [b]</td></tr><tr><td>3: SH1</td><td colspan="2">8.31</td><td>11.22</td><td>1.44</td><td>0.22</td><td>12.88</td><td>71.62%</td><td>74.63%</td><td>43.40%</td><td>57.13%</td><td>83.44% [t]</td></tr><tr><td>4: SH2</td><td colspan="2">9.47</td><td>12.30</td><td>1.44</td><td>0.22</td><td>13.96</td><td>71.00%</td><td>76.30%</td><td>44.68%</td><td>60.87%</td><td>85.40%</td></tr><tr><td>5: SH3</td><td colspan="2">8.41</td><td>10.85</td><td>1.44</td><td>0.22</td><td>12.11</td><td>69.42%</td><td>75.74%</td><td>42.69%</td><td>58.22%</td><td>84.24% [b]</td></tr><tr><td>6: 1xDCN+SH3</td><td colspan="2">8.42</td><td>10.91</td><td>1.44</td><td>0.22</td><td>12.37</td><td>71.23%</td><td>74.81%</td><td>44.32%</td><td>60.12%</td><td>85.93% [t]</td></tr><tr><td>7: 2xDCN+SH3</td><td colspan="2">8.51</td><td>11.25</td><td>1.44</td><td>0.22</td><td>12.91</td><td>70.62%</td><td>75.19%</td><td>45.50%</td><td>63.58%</td><td>87.52% [b]</td></tr><tr><td>8: 2xDCN+SH3+SDH1</td><td>3.48</td><td>0.13</td><td>9.60</td><td>1.44</td><td>0.66</td><td>11.70</td><td>70.63%</td><td>75.93%</td><td>45.92%</td><td>64.30%</td><td>88.05% [t]</td></tr><tr><td>9: 2xDCN+SH3+SDH2</td><td>3.48</td><td>0.59</td><td>9.60</td><td>1.44</td><td>1.25</td><td>12.29</td><td>72.49%</td><td>75.19%</td><td>46.07%</td><td>62.01%</td><td>86.65%</td></tr><tr><td>10: 2xDCN+SH3+SDH3</td><td>3.48</td><td>2.95</td><td>9.60</td><td>1.44</td><td>2.43</td><td>13.47</td><td>72.60%</td><td>76.11%</td><td>45.97%</td><td>63.68%</td><td>88.10% [b]</td></tr><tr><td>11: 2xDCN+SH3+SDDH1_16</td><td>3.48</td><td>0.54</td><td>9.60</td><td>1.44</td><td>1.61</td><td>12.65</td><td>71.53%</td><td>74.26%</td><td>44.81%</td><td>65.68%</td><td>89.21% [t]</td></tr><tr><td>12: 2xDCN+SH3+SDDH3_16</td><td>3.48</td><td>0.57</td><td>9.60</td><td>1.44</td><td>1.88</td><td>12.92</td><td>72.52%</td><td>76.85%</td><td>46.62%</td><td>65.39%</td><td>88.93%</td></tr><tr><td>13: 2xDCN+SH3+SDDH5_16</td><td>3.48</td><td>0.64</td><td>9.60</td><td>1.44</td><td>2.19</td><td>13.23</td><td>71.94%</td><td>75.00%</td><td>44.39%</td><td>65.51%</td><td>89.49% [b]</td></tr><tr><td>14: 2xDCN+SH3+SDDH3_8</td><td>3.48</td><td>0.28</td><td>9.60</td><td>1.44</td><td>1.68</td><td>12.72</td><td>71.16%</td><td>75.37%</td><td>45.85%</td><td>64.72%</td><td>88.28% [t]</td></tr><tr><td>15: 2xDCN+SH3+SDDH3_24</td><td>3.48</td><td>0.86</td><td>9.60</td><td>1.44</td><td>2.03</td><td>13.07</td><td>69.86%</td><td>73.52%</td><td>44.71%</td><td>67.59%</td><td>90.29%</td></tr><tr><td>16: 2xDCN+SH3+SDDH3_32</td><td>3.48</td><td>1.14</td><td>9.60</td><td>1.44</td><td>2.18</td><td>13.22</td><td>72.64%</td><td>75.00%</td><td>47.37%</td><td>67.78%</td><td>90.12% [b]</td></tr></tbody></table>

TABLE X: Abbreviations of network configurations in Table. IX. (KxK,dim) denotes the $K\times K$ convolution layer with output feature dimensions of $dim$.

| nxDCN | Using deformable convolution in the last n blocks. |
| --- | --- |
| SH1 | Score Head 1: \[(3x3,1),sigmoid\]. |
| SH2 | Score Head 2: \[(3x3,d),SELU,\[(3x3,4),SELU\]x2, (3x3,4),sigmoid\]. |
| SH3 | Score Head 3: \[(1x1,8),SELU,\[(3x3,4),SELU\]x2, (3x3,4),sigmoid\]. |
| SDH1 | Sparse Descriptor Head 1: \[(1x1,d),SELU,(1x1,d)\]. |
| SDH2 | Sparse Descriptor Head 2: \[(3x3,d)\]. |
| SDH3 | Sparse Descriptor Head 3: \[(3x3,d),SELU,(3x3,d)\]. |
| SDDHK\_M | Sparse Deformable Descriptor Head with kernel size K and M sample positions. |

#### VI-D1 Ablation Studies on NRE Loss and Training Data

We train the baseline network with different settings to study the NRE loss and training data. As shown in Table VIII, the dense NRE loss is better than the sparse NRE loss. However, since the SDDH only extracts sparse descriptors, we can only use the sparse NRE loss in the training. Fortunately, the sparse NRE loss uses significantly less GPU memory than the dense NRE loss. To compensate for the performance degradation caused by using the sparse NRE loss, we increase the image resolution from $480\times 480$ to $800\times 800$, which improves the matching performance on the IMW-validation set [^11], as shown in the third row. To further improve the matching performance on homography image pairs, we include the homography dataset [^28], which improves the MMA and MS on Hpatches [^50], but degrades the performance on the IMW-validation [^11] due to the fact that the baseline network is not powerful enough to model features for both homography and perspective images.

#### VI-D2 Ablation Studies on Network Architecture

We improve the baseline network from three perspectives:

Feature Extraction: For accurate visual measurements, the extracted image feature should have a good localization performance and a large respective field on the image for a robust descriptor extraction. We expect to achieve these goals by improving the baseline network ALIKE-N [^10]. As shown in the first two rows of Table IX, we start by changing max-pooling to average-pooling (AVG) and ReLU to SELU [^43]. These changes improve the mAA(10°) on the IMW-validation [^11] by 3.43% but have limited improvements on the other metrics. Furthermore, for geometric invariance feature extraction, we replace the vanilla convolutions in the last two blocks with DCN [^15] as shown in the sixth and seventh rows of Table IX. Compared to the network with vanilla convolution (fifth row), the network with DCN [^15] in the last two blocks (2xDCN) increases the computation by only 0.1 GFLOPs and the running time by only 0.8 ms. Besides improving the MS@3 on the Hpatches [^50] by 2.81%, this change also improves the mAA(10°) and MS@3 on the IMW-validation [^11] by 4.36% and 3.28%, respectively. Since the first two blocks have higher feature resolution, using DCN [^15] would significantly increase the computational cost. Moreover, since the front blocks are responsible for low-level feature extraction, using DCN [^15] may degrade performance. Therefore, we use DCN [^15] only in the last two blocks.

Score Head: Due to computational cost considerations, the baseline network has a score head of only one $1\times 1$ convolutional layer. In this paper, we propose an efficient descriptor extraction pipeline that does not require the extraction of dense descriptor maps, but instead extracts descriptors at keypoint locations, thereby greatly reducing the computational cost. As a result, we can use more complex score heads (SH1-SH3). As shown in Table X, we first increase the size of the convolutional kernel to 3 (SH1). This simple modification improves the MMA@3 and MS@3 on Hpatches [^50] by 0.84% and 2.12%, respectively, and the MS@3 on IMW-validation [^11] by 1.15%. We also design the SH2 with deeper layers. As shown in the ninth and eighth rows of Table IX, the SH2 increases the MHA@3 and MS@3 on Hpatches [^50] by 1.67% and 1.28%, respectively, and the mAA(10°) and MS@3 on IMW-validation [^11] by 3.71% and 1.96%, respectively. However, compared to the baseline, the SH2 increases the GFLOPs and running time by 1.41 and 1.54 ms, respectively. Through careful examination, we find that the first $3\times 3$ convolution contributes the most to computational cost. Therefore, we design SH3, which performs a $1\times 1$ convolution to reduce the feature channels to 8 before estimating the score map. As shown in Table IX, SH3 saves 1.06GFLOPs compared to SH2 with similar matching performance.

Descriptor Head: In the baseline network, the descriptor head is a simple $1\times 1$ convolutional layer. To improve efficiency, we sample feature patches from the feature map and then use these feature patches to extract sparse descriptors. Table X shows how we develop the sparse descriptor heads SDH1-SDH3 and SDDH. The SDH1 uses two $1\times 1$ convolutional layers, the SDH2 uses one $3\times 3$ convolutional layer for a larger respective field, and the SDH3 adopts two $3\times 3$ convolutional layers. For the SDHs, since only the descriptors at the keypoint locations are extracted, the computational cost is proportional to the number of keypoints. To evaluate their efficiency, we split the network into two stages, with the first stage including feature extraction and DKD, and the second stage including descriptor extraction. As shown in Table IX, the GFLOPs and running time are tested for each step with 1K keypoints. Deeper and wider descriptor heads result in better overall performance. Specifically, compared to SDH1, SDH3 improves MMA@3 and MHA@3 on Hpatches [^50] by 1.97% and 0.19%, respectively, and increases mAA(10°) and MS@3 on IMW-validation [^11] by 1.68% and 1.45%, respectively. However, compared to SDH1, SDH3 increases the computational cost by 2.82 GFLOPs and 1.77 ms per 1K keypoints. In addition, SDHs still use conventional convolutions, which do not provide geometric invariance. To address these issues, we propose the SDDH in Section IV-B, which provides local geometric invariance through estimated sample positions. To find the appropriate configurations of the SDDH, we vary its kernel size K (1,3,5) and the number of sample locations M (8,16,24,32) as shown in Table IX. The kernel size K slightly improves the matching performance, and as M increases, the descriptors have a larger respective field, thereby allowing the network to find more supporting features on the feature map and resulting in more powerful descriptors. Therefore, we identify K=3 and M=16 as the best tradeoff between runtime and performance, and we use a larger network with M=32 for better performance.

![Refer to caption](https://ar5iv.labs.arxiv.org/html/2304.03608/assets/x8.png)

Figure 8: Matching results of SOTA methods for images with large differences in scale and viewpoint. The matches are colored from green to yellow based on their reprojection error, which ranges from 0 to 5 pixels. False matches are marked in red. Best viewed in color and zoomed in at 400%.

### VI-E Limitations of ALIKED

Although ALIKED performs well in various visual measurement tasks, it still has some limitations. First, for image matching tasks involving significant differences in both scale and viewpoint, ALIKED may have difficulty obtaining correct matches, as shown in Fig. 8. It should be noted, however, that this challenge is not just to ALIKED and is also shared by other SOTA keypoint descriptor methods such as ALSFeat [^9], DISK [^22], and ALIKE [^10]. ALSFeat can recover several matches due to its multi-scale matching strategy, while ALIKED can also recover some correct matches due to its deformable descriptor. However, to save computational effort, the SDDH in ALIKED has only one layer for deformable position estimation, so it has limitations in modeling image deformation. Therefore, it may fail in cases where there are both significant scale and viewpoint differences. To overcome this limitation, one possible solution is to use a learning-based matcher [^52] [^51] instead of a simple mNN matcher. We chose to use the mNN matcher in our study because we focused on the performance of pure keypoint descriptors. Second, ALIKED uses grid-sampling and produces 32-bit floating descriptors, which may not be ideal for mobile platforms. Therefore, one of our future research goals is to develop a hardware-friendly keypoint descriptor extraction network based on ALIKED.

## VII Conclusions

In this paper, we propose the SDDH (Sparse Deformable Descriptor Head) and design the ALIKED (A LIghter Keypoint and descriptor Extraction network with deformable transformation). Unlike existing keypoint and descriptor extraction networks, the proposed method incorporates a deformable transformation into the descriptors, making them more robust. Moreover, the SDDH extracts descriptors only on sparse keypoints, which eliminates redundant convolutions in the descriptor map extraction and reduces the running time. To train the sparse deformable descriptors extracted obtained from the proposed network, we further relax the neural reprojection error loss from dense to sparse. The experiments demonstrate that the proposed network achieves excellent performance in important visual measurement tasks, including image matching, 3D reconstruction, and visual relocalization. In our future work, we plan to train the keypoint descriptor extraction and matching networks simultaneously, develop hardware-friendly keypoint descriptor networks, and further improve the performance of the network.

[^1]: Y. Ding, Z. Xiong, J. Xiong, Y. Cui, and Z. Cao, “Ogi-slam2: A hybrid map slam framework grounded in inertial-based slam,” *IEEE Transactions on Instrumentation and Measurement*, vol. 71, pp. 1–14, 2022.

[^2]: Y. Xu, Z. Li, W. Chen, and C. Wen, “Novel intensity mapping functions: Weighted histogram averaging,” in *2022 IEEE 17th Conference on Industrial Electronics and Applications (ICIEA)*. IEEE, 2022, pp. 1157–1161.

[^3]: H. Yue, J. Miao, W. Chen, W. Wang, F. Guo, and Z. Li, “Automatic vocabulary and graph verification for accurate loop closure detection,” *Journal of Field Robotics*, 2021.

[^4]: D. G. Lowe, “Distinctive image features from scale-invariant keypoints,” *International journal of computer vision*, vol. 60, no. 2, pp. 91–110, 2004.

[^5]: E. Rublee, V. Rabaud, K. Konolige, and G. Bradski, “ORB: An efficient alternative to SIFT or SURF,” in *2011 International conference on computer vision*, 2011, pp. 2564–2571.

[^6]: H. Zhang, Z. Tang, Y. Xie, and W. Gui, “Rpi-surf: A feature descriptor for bubble velocity measurement in froth flotation with relative position information,” *IEEE Transactions on Instrumentation and Measurement*, vol. 70, pp. 1–14, 2021.

[^7]: A. Mishchuk, D. Mishkin, F. Radenovic, and J. Matas, “Working hard to know your neighbor’s margins: Local descriptor learning loss,” in *Advances in Neural Information Processing Systems*, Jan. 2018.

[^8]: D. DeTone, T. Malisiewicz, and A. Rabinovich, “SuperPoint: Self-Supervised Interest Point Detection and Description,” in *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition Workshops*, 2018, pp. 224–236.

[^9]: Z. Luo, L. Zhou, X. Bai, H. Chen, J. Zhang, Y. Yao, S. Li, T. Fang, and L. Quan, “ASLFeat: Learning Local Features of Accurate Shape and Localization,” in *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition*, Apr. 2020.

[^10]: X. Zhao, X. Wu, J. Miao, W. Chen, P. C. Y. Chen, and Z. Li, “Alike: Accurate and lightweight keypoint detection and descriptor extraction,” *IEEE Transactions on Multimedia*, Mar. 2022.

[^11]: J. Ma, X. Jiang, A. Fan, J. Jiang, and J. Yan, “Image Matching from Handcrafted to Deep Features: A Survey,” *International Journal of Computer Vision*, Aug. 2020.

[^12]: K. M. Yi, E. Trulls, V. Lepetit, and P. Fua, “LIFT: Learned Invariant Feature Transform,” in *European Conference on Computer Vision*, vol. 9910. Cham: Springer, 2016, pp. 467–483.

[^13]: Y. Liu, Z. Shen, Z. Lin, S. Peng, H. Bao, and X. Zhou, “Gift: Learning transformation-invariant dense visual descriptors via group cnns,” *Advances in Neural Information Processing Systems*, vol. 32, 2019.

[^14]: Y. Ono, E. Trulls, P. Fua, and K. M. Yi, “LF-Net: Learning Local Features from Images,” in *Advances in Neural Information Processing Systems 31*. Curran Associates, Inc., 2018, pp. 6234–6244.

[^15]: X. Zhu, H. Hu, S. Lin, and J. Dai, “Deformable convnets v2: More deformable, better results,” in *Proceedings of the IEEE/CVF conference on computer vision and pattern recognition*, 2019, pp. 9308–9316.

[^16]: K. C. Chan, X. Wang, K. Yu, C. Dong, and C. C. Loy, “Understanding deformable alignment in video super-resolution,” in *Proceedings of the AAAI conference on artificial intelligence*, vol. 35, no. 2, 2021, pp. 973–981.

[^17]: H. Germain, V. Lepetit, and G. Bourmaud, “Neural reprojection error: Merging feature learning and camera pose estimation,” in *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition*, June 2021, pp. 414–423.

[^18]: X. Han, T. Leung, Y. Jia, R. Sukthankar, and A. C. Berg, “Matchnet: Unifying feature and metric learning for patch-based matching,” in *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition*, 2015, pp. 3279–3286.

[^19]: V. Balntas, E. Riba, D. Ponsa, and K. Mikolajczyk, “Learning local feature descriptors with triplets and shallow convolutional neural networks.” in *BMVC*, vol. 1, 2016, p. 3.

[^20]: Y. Tian, B. Fan, and F. Wu, “L2-Net: Deep Learning of Discriminative Patch Descriptor in Euclidean Space,” in *2017 IEEE Conference on Computer Vision and Pattern Recognition*, Honolulu, HI, Jul. 2017, pp. 6128–6136.

[^21]: Y. Tian, X. Yu, B. Fan, F. Wu, H. Heijnen, and V. Balntas, “SOSNet: Second Order Similarity Regularization for Local Descriptor Learning,” in *Conference on Computer Vision and Pattern Recognition*, Dec. 2019.

[^22]: M. J. Tyszkiewicz, P. Fua, and E. Trulls, “DISK: Learning local features with policy gradient,” in *Neural IPS*, Jun. 2020.

[^23]: M. Dusmanu, I. Rocco, T. Pajdla, M. Pollefeys, J. Sivic, A. Torii, and T. Sattler, “D2-Net: A Trainable CNN for Joint Description and Detection of Local Features,” in *2019 IEEE/CVF Conference on Computer Vision and Pattern Recognition*, Long Beach, CA, USA, Jun. 2019, pp. 8084–8093.

[^24]: D. Mishkin, F. Radenovic, and J. Matas, “Repeatability is not enough: Learning affine regions via discriminability,” in *Proceedings of the European Conference on Computer Vision (ECCV)*, 2018, pp. 284–300.

[^25]: C. B. Choy, J. Gwak, S. Savarese, and M. Chandraker, “Universal correspondence network,” *Advances in neural information processing systems*, vol. 29, 2016.

[^26]: M. Jaderberg, K. Simonyan, A. Zisserman *et al.*, “Spatial transformer networks,” *Advances in neural information processing systems*, vol. 28, 2015.

[^27]: A. Barroso-Laguna, Y. Verdie, B. Busam, and K. Mikolajczyk, “Hdd-net: Hybrid detector descriptor with mutual interactive learning,” in *Proceedings of the Asian Conference on Computer Vision*, November 2020.

[^28]: J. Revaud, P. Weinzaepfel, C. D. Souza, N. Pion, G. Csurka, Y. Cabon, and M. Humenberger, “R2D2: Repeatable and Reliable Detector and Descriptor,” in *NeurIPS*, 2019, p. 12.

[^29]: S. Suwanwimolkul, S. Komorita, and K. Tasaka, “Learning of low-level feature keypoints for accurate and robust detection,” in *2021 IEEE Winter Conference on Applications of Computer Vision (WACV)*. Waikoloa, HI, USA: IEEE, Jan. 2021, pp. 2261–2270.

[^30]: Y. Tian, V. Balntas, T. Ng, A. Barroso-Laguna, Y. Demiris, and K. Mikolajczyk, “D2D: Keypoint Extraction with Describe to Detect Approach,” in *Proceedings of the Asian Conference on Computer Vision*, 2020.

[^31]: Y. Rao, J. Yang, Y. Ju, C. Li, E. Rigall, H. Fan, and J. Dong, “Learning general feature descriptor for visual measurement with hierarchical view consistency,” *IEEE Transactions on Instrumentation and Measurement*, vol. 71, pp. 1–12, 2022.

[^32]: J. Dai, H. Qi, Y. Xiong, Y. Li, G. Zhang, H. Hu, and Y. Wei, “Deformable convolutional networks,” in *Proceedings of the IEEE international conference on computer vision*, 2017, pp. 764–773.

[^33]: G. Bertasius, L. Torresani, and J. Shi, “Object detection in video with spatiotemporal sampling networks,” in *Proceedings of the European Conference on Computer Vision (ECCV)*, 2018, pp. 331–346.

[^34]: Y. Zhao, Y. Xiong, and D. Lin, “Trajectory convolution for action recognition,” *Advances in neural information processing systems*, vol. 31, 2018.

[^35]: X. Sun, B. Xiao, F. Wei, S. Liang, and Y. Wei, “Integral human pose regression,” in *Proceedings of the European conference on computer vision (ECCV)*, 2018, pp. 529–545.

[^36]: Y. Tian, Y. Zhang, Y. Fu, and C. Xu, “Tdan: Temporally-deformable alignment network for video super-resolution,” in *Proceedings of the IEEE/CVF conference on computer vision and pattern recognition*, 2020, pp. 3360–3369.

[^37]: Z. Liu, W. Lin, X. Li, Q. Rao, T. Jiang, M. Han, H. Fan, J. Sun, and S. Liu, “ADNet: Attention-guided Deformable Convolutional Network for High Dynamic Range Imaging,” in *2021 IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)*. Nashville, TN, USA: IEEE, Jun. 2021, pp. 463–470.

[^38]: Z. Shi, X. Liu, K. Shi, L. Dai, and J. Chen, “Video Frame Interpolation via Generalized Deformable Convolution,” *IEEE Transactions on Multimedia*, vol. 24, pp. 426–439, 2022.

[^39]: A. Dosovitskiy, L. Beyer, A. Kolesnikov, D. Weissenborn, X. Zhai, T. Unterthiner, M. Dehghani, M. Minderer, G. Heigold, S. Gelly *et al.*, “An image is worth 16x16 words: Transformers for image recognition at scale,” *arXiv preprint arXiv:2010.11929*, 2020.

[^40]: A. Vaswani, N. Shazeer, N. Parmar, J. Uszkoreit, L. Jones, A. N. Gomez, L. Kaiser, and I. Polosukhin, “Attention is all you need,” in *Proceedings of the 31st International Conference on Neural Information Processing Systems*, ser. NIPS’17. Red Hook, NY, USA: Curran Associates Inc., 2017, p. 6000–6010.

[^41]: X. Zhu, W. Su, L. Lu, B. Li, X. Wang, and J. Dai, “Deformable DETR: Deformable Transformers for End-to-End Object Detection,” *arXiv:2010.04159 \[cs\]*, Oct. 2020.

[^42]: W. Wang, J. Dai, Z. Chen, Z. Huang, Z. Li, X. Zhu, X. Hu, T. Lu, L. Lu, H. Li, X. Wang, and Y. Qiao, “InternImage: Exploring Large-Scale Vision Foundation Models with Deformable Convolutions,” Nov. 2022.

[^43]: G. Klambauer, T. Unterthiner, A. Mayr, and S. Hochreiter, “Self-normalizing neural networks,” *Advances in neural information processing systems*, vol. 30, 2017.

[^44]: V. Nair and G. E. Hinton, “Rectified linear units improve restricted boltzmann machines,” in *Icml*, 2010.

[^45]: D. P. Kingma and J. Ba, “Adam: A Method for Stochastic Optimization,” in *ICLR*, 2015.

[^46]: Z. Li and N. Snavely, “Megadepth: Learning single-view depth prediction from internet photos,” in *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition*, 2018, pp. 2041–2050.

[^47]: J. L. Schönberger and J.-M. Frahm, “Structure-from-motion revisited,” in *Conference on Computer Vision and Pattern Recognition*, 2016.

[^48]: F. Radenović, A. Iscen, G. Tolias, Y. Avrithis, and O. Chum, “Revisiting oxford and paris: Large-scale image retrieval benchmarking,” in *Proceedings of the IEEE conference on computer vision and pattern recognition*, 2018, pp. 5706–5715.

[^49]: T. Sattler, W. Maddern, C. Toft, A. Torii, L. Hammarstrand, E. Stenborg, D. Safari, M. Okutomi, M. Pollefeys, J. Sivic *et al.*, “Benchmarking 6dof outdoor visual localization in changing conditions,” in *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition*, 2018, pp. 8601–8610.

[^50]: V. Balntas, K. Lenc, A. Vedaldi, and K. Mikolajczyk, “HPatches: A benchmark and evaluation of handcrafted and learned local descriptors,” in *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition*, 2017, pp. 5173–5182.

[^51]: X. Zhao, J. Liu, X. Wu, W. Chen, F. Guo, and Z. Li, “Probabilistic spatial distribution prior based attentional keypoints matching network,” *IEEE Transactions on Circuits and Systems for Video Technology*, vol. 32, no. 3, pp. 1313–1327, 2021.

[^52]: P.-E. Sarlin, D. DeTone, T. Malisiewicz, and A. Rabinovich, “SuperGlue: Learning Feature Matching with Graph Neural Networks,” in *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition*, Mar. 2020, pp. 4938–4947.

[^53]: J. Sun, Z. Shen, Y. Wang, H. Bao, and X. Zhou, “Loftr: Detector-free local feature matching with transformers,” in *Proceedings of the IEEE/CVF conference on computer vision and pattern recognition*, 2021, pp. 8922–8931.

[^54]: W. Jiang, E. Trulls, J. Hosang, A. Tagliasacchi, and K. M. Yi, “Cotr: Correspondence transformer for matching across images,” in *Proceedings of the IEEE/CVF International Conference on Computer Vision*, 2021, pp. 6207–6217.

[^55]: J. Revaud, V. Leroy, P. Weinzaepfel, and B. Chidlovskii, “Pump: Pyramidal and uniqueness matching priors for unsupervised learning of local descriptors,” in *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition*, 2022, pp. 3926–3936.

[^56]: J.-W. Bian, Y.-H. Wu, J. Zhao, Y. Liu, L. Zhang, M.-M. Cheng, and I. Reid, “An Evaluation of Feature Matchers for Fundamental Matrix Estimation,” in *British Machine Vision Conference (BMVC)*, 2019, p. 14.

[^57]: J. Sturm, N. Engelhard, F. Endres, W. Burgard, and D. Cremers, “A benchmark for the evaluation of RGB-D SLAM systems,” in *2012 IEEE/RSJ International Conference on Intelligent Robots and Systems*, Oct. 2012, pp. 573–580.

[^58]: A. Geiger, P. Lenz, and R. Urtasun, “Are we ready for autonomous driving? The KITTI vision benchmark suite,” in *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition*. IEEE, Jun. 2012, pp. 3354–3361.

[^59]: A. Knapitsch, J. Park, Q.-Y. Zhou, and V. Koltun, “Tanks and temples: Benchmarking large-scale scene reconstruction,” *ACM Transactions on Graphics (ToG)*, vol. 36, no. 4, pp. 1–13, 2017.

[^60]: K. Wilson and N. Snavely, “Robust global translations with 1dsfm,” in *European conference on computer vision*. Springer, 2014, pp. 61–75.

[^61]: Y. Song, L. Cai, J. Li, Y. Tian, and M. Li, “SEKD: Self-Evolving Keypoint Detection and Description,” *arXiv:2006.05077 \[cs\]*, Jun. 2020.