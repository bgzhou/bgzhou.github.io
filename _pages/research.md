---
layout: default
title: "Research"
permalink: /research/
author_profile: true
---

# 🔎 Research

[**Research Interests**](#research-interests) | [**Research Highlights**](#research-highlights) | [**Collaborators**](#collaborators)
## <font color=MediumAquaMarine>Research Interests</font>


### <font color=CornflowerBlue>Methods</font>
- **Machine Learning**: Statistical Machine Leanring (SML), Deep Learning (DL), Graph Machine Learning (GML), Generative Artificial Intelligence (GAI), Neural Natural Language Processing (Neural NLP)

- **Data Science**: Statistical Analysis, Data Efficiency, Correlation Mining

<!-- - **Natural Language Processing**: Neural Natural Language Processing (Neural NLP); Knowledge Base/Graph -->

### <font color=CornflowerBlue>Applications</font>
- **Wireless Communications and Sensing**: Massive/Extremely Large-Scale MIMO; Beyond Diagonal Reconfigurable Intelligent Surfaces (BD-RIS); Integrated Sensing and Communications

- **Applied Data Mining**: Spatial-Temporal (Demand) Forecasting, Energy Disaggregation

- **Smart Healthcare**: Digital Health Mornitoring, Health Informatics

## <font color=MediumAquaMarine>Research Highlights</font>

### <font color=CornflowerBlue>1. Knowledge-and-Data Driven CSI Acquisition</font>

<img src='/images/KDD_CSI.png' width = "1200" alt="" align=center />

Currently, mobile communications have evolved into 5G/B5G and we are now anticipating what 6G will be like. According to [1], the usage scenarios of IMT-2030 (6G) include immersive communication, hyper reliable and low-latency communication, massive communication, ubiquitous connectivity, integrated sensing and communication, etc. These usage scenarios raise **high data rate requirements**, **hyper reliability requirements**, and **massive connection requirements** to current wireless communication systems. To meet these requirements, extreme/massive MIMO has been recognized as an essential technology to provide spatial degrees of freedom, diversity or multiplexing gain, and array gain, thereby improving the spectral and energy efficiencies of wireless communication systems.

However, extreme/massive MIMO also brings out **complicated channel characteristics** and **high overhead and computational complexity**, which are significantly challenging for channel state information (CSI) acquisition. It is fortunate that by learning from extensive data, some deep learning-based algorithms have been proposed to capture the complicated channel characteristics of massive MIMO channels and further improve the spectral and energy efficiencies of massive MIMO systems. Nonetheless, the high overhead and computational complexity of massive MIMO systems are not significantly reduced by existing deep learning-based algorithms. In addition, most existing deep learning-based algorithms are purely data-driven and basically rely on extensive collected data for learning the features of complicated wireless channels, leading to unaffordable data collection costs.

To simultaneously improve spectral and energy efficiencies, reduce overhead and computational complexity, and circumvent extensive data collection towards accurate and efficient CSI acquisition, we investigate how to realize knowledge-and-data driven CSI estimation and feedback, particularly for massive MIMO systems. Both **domain knowledge**, e.g., multi-domain correlations and channel sparsity, and **learning data,** e.g., historical data and cross-domain data, are exploited for framework design, learning paradigm design, and computationally efficient design to achieve the aforementioned goals. Some frameworks and algorithms we proposed are listed in the above figure, and interested readers are referred to the following publications:

<div class="notice--info" markdown="1">

**[J1]** **Binggui Zhou**, Xi Yang, Shaodan Ma, Feifei Gao, and Guanghua Yang, “Pay Less But Get More: A Dual-Attention-based Channel Estimation Network for Massive MIMO Systems with Low-Density Pilots,” **IEEE Transactions on Wireless Communications**, vol. 23, no. 6, pp. 6061-6076, Jun. 2024. **(JCR Q1, IF: 8.9)** [Published Version](https://ieeexplore.ieee.org/document/10315065) \| [Preprint](https://arxiv.org/abs/2303.00986) \| [Code](https://github.com/bgzhou/DACEN)

**[J2]** **Binggui Zhou**, Xi Yang, Jintao Wang, Shaodan Ma, Feifei Gao, and Guanghua Yang, “A Low-Overhead Incorporation-Extrapolation Based Few-Shot CSI Feedback Framework for Massive MIMO Systems,” **IEEE Transactions on Wireless Communications**, vol. 23, no. 10, pp. 14743-14758, Oct. 2024.  **(JCR Q1, IF: 8.9)** [Published Version](https://ieeexplore.ieee.org/document/10600118) \| [Preprint](https://arxiv.org/abs/2312.04062)

**[J3]** **Binggui Zhou**, Xi Yang, Shaodan Ma, Feifei Gao, and Guanghua Yang, “Low-Overhead Channel Estimation via 3D Extrapolation for TDD mmWave Massive MIMO Systems Under High-Mobility Scenarios,” **IEEE Transactions on Wireless Communications**, vol. 24, no. 4, pp. 2797-2813, Apr. 2025. **(JCR Q1, IF: 8.9)** [Published Version](https://ieeexplore.ieee.org/document/10836149) \| [Preprint](https://arxiv.org/abs/2406.08887)

</div>

### <font color=CornflowerBlue>2. Spectral- and Energy-Efficient BD-RIS and Multiport Wireless Systems</font>

<img src='/images/BDRIS_Multiport_Overview.png' width="1200" alt="Resource-constrained architecture design for BD-RIS and MiLAC, with learned sparse and effective TAC connections" />

Beyond-diagonal reconfigurable intelligent surfaces (BD-RISs) and reconfigurable multiport microwave networks offer programmable control over **wireless propagation and analog signal processing**. BD-RISs shape the propagation environment through tunable interconnections among reflecting elements, while microwave linear analog computers (MiLACs) implement precoding and combining directly in the analog domain. Both motivate architecture designs that improve communication performance without excessive circuit complexity.

Practical hardware introduces a fundamental design challenge: **more interconnections do not always yield better performance**. Mutual coupling, component losses, and finite-resolution tuning affect BD-RIS operation. In lossy MiLACs, additional interconnections can improve interference suppression, but also accumulate hardware losses and power consumption. Consequently, architecture selection and hardware configuration must account for the tradeoff between spectral efficiency (SE), energy efficiency (EE), and circuit complexity.

For **non-ideal BD-RISs**, we develop a learning-based two-tier architecture discovery framework that couples an architecture generator with a graph-neural-network-based performance optimizer. It learns useful interconnections under a specified circuit-complexity budget and optimizes their configurations while accounting for mutual coupling, component losses, or discrete-valued tuning. The numerical studies show that increasing connectivity can be detrimental in lossy BD-RISs and that circuit complexity and tuning resolution can compensate for each other's limitations.

For **lossy MiLAC-aided MIMO**, we jointly learn transmitter/receiver architectures, analog beamforming configurations, and power allocation under separate SE- and EE-oriented objectives. The framework combines a differentiable architecture generator, physics-informed capacitance learning, and a physics-constrained differentiable water-filling layer. A dual-rate loss structure addresses shortcut learning during training. Simulations demonstrate that **objective-dependent, asymmetrically sparse architectures** can outperform fixed stem-connected and fully connected baselines under the studied loss models, exposing the SE–EE tradeoff in analog-computing-assisted MIMO.

<div class="notice--info" markdown="1">

**[J1]** **Binggui Zhou** and Bruno Clerckx, “Beyond-Diagonal RIS Under Non-Idealities: Learning-Based Architecture Discovery and Optimization,” **IEEE Transactions on Wireless Communications**, vol. 25, pp. 20606-20622, 2026. [Published Version](https://ieeexplore.ieee.org/document/11631638) \| [Preprint](https://arxiv.org/abs/2510.15701)

**[J2]** **Binggui Zhou** and Bruno Clerckx, “Lossy Microwave Linear Analog Computer (MiLAC) for Future MIMO: Learning-based Architecture Designs for Spectral and Energy Efficiency Maximization,” submitted to **IEEE Transactions on Mobile Computing**. [Preprint](https://arxiv.org/abs/2606.02369)

</div>

### <font color=CornflowerBlue>3. Out-of-Band Modality Empowered Wireless Communications</font>

Vision-aided multi-user sensing and communications prototyping system:

<img src='/images/VisionDemo_Diagram.png' width = "1200" alt="" align=center />

Details of the prototyping system can be found in our [Lab Pages](https://www.fst.um.edu.mo/personal/shaodanma/research/) and the following publications.


<div class="notice--info" markdown="1">

**[J1]** Kehui Li, **Binggui Zhou**\*, Jiajia Guo, Feifei Gao, Guanghua Yang\*, and Shaodan Ma, “Out-of-Band Modality Synergy Based Multi-User Beam Prediction and Proactive BS Selection with Zero Pilot Overhead”, **IEEE Transactions on Communications**, vol. 74, pp. 3858-3874, 2026. **(JCR Q1, IF: 8.3)** [Published Version](https://ieeexplore.ieee.org/document/11358948) \| [Preprint](https://arxiv.org/abs/2506.15136)

**[C1]** Kehui Li, **Binggui Zhou**, Jiajia Guo, Xi Yang, Qing Xue, Feifei Gao, and Shaodan Ma, “Vision-aided Multi-user Beam Tracking for mmWave Massive MIMO System: Prototyping and Experimental Results,” in **Proceedings of IEEE Vehicular Technology Conference: VTC2024-Spring**, pp. 1-6, 2024. [Published Version](https://ieeexplore.ieee.org/document/10683659)
</div>


### <font color=CornflowerBlue>4. Pratical Verifications of Machine Learning Empowered Wireless Communications</font>

(1) Check out [Our Solution](https://mp.weixin.qq.com/s/iZAZn3NxvLZKTBuukFsbsQ) to the **First 6G AI Competition** held by the Guangdong OPPO Mobile Communications Corp., Ltd, which won the **Second Prize** and ranked **2/727 teams**.

Channel modeling is an important area of 6G pre-research. To cope with the increasingly complex wireless communication environment and make full use of data-driven/knowledge-and-data driven algorithms for complex channel modeling, we propose a generative adversarial network (GAN) for channel modeling and constructing an extensive wireless channel dataset of high-quality samples using a small number of real channel samples. The proposed GAN is based on the multi-head self-attention mechanism and convolution operations. We decouple the channel generation problem into two parts: valid (meaningful) delayed **path position generation** and valid (meaningful) delayed **path generation**. Therefore, the generator contains two sub-networks. The path generation sub-network mainly exploits Transformer layers as the backbone, while the backbone of the path position generation sub-network is with a two-layer multi-layer perceptron structure. The discriminator exploits multiple convolutional downsampling modules to distinguish between generated samples and real samples.

<img src='/images/AICompetition_ChannelModeling.png' width = "1200" alt="" align=center />

(2) Our recent solution to **CSI feedback with limited samples** won the **Winning Prize (ranking 9/1252 teams)** of the **First 6G Intelligent Wireless Communication System Competition** held by the IMT-2030 (6G) Promotion Group and Guangdong OPPO Mobile Communications Corp., Ltd.

Deep learning based CSI feedback has received widespread attention from academia and industry in recent years. However, most of the existing deep learning based CSI feedback methods are purely data-driven. In addition to obtaining high-performance gains brought by data-driven, such methods also show poor generalization performance in different scenarios. Currently, to mitigate this issue, expensive data collection costs and long training time for different scenarios are inevitable, and thus poses further challenges for the implementation of such deep learning based CSI feedback methods. To address these challenges, we propose a CSI feedback method that uses only a small number of samples to obtain better generalization capabilities. Through **frequency domain data augmentation** and the advanced **dual-attention-based CSI feedback model**, the proposed CSI feedback method can achieve CSI feedback with good generalization ability in a very concise way. In addition, to mitigate quantization errors, we further propose a **quantization ensemble framework** which exploits several quantizers and dequantizers for ensemble. Specifically, constrained by 30-bit CSI feedback overhead and to balance the number of feedback bits, quantization error and the size of backbone networks, we use 27 bits for quantization and 3 bits as the quantizer index (which indicates that a total of 8 quantizers with different configurations can be utilized). Hybrid scalar quantization is considered, and each two quantizers share an Encoder backbone network to ensure that each Encoder backbone network has larger model scale and learning capabilities.

The dual-attention-based CSI feedback model (left) and the quantization ensemble framework (right):

<img src='/images/6GAICompetition_CSIFeedback.png' width = "1200" alt="" align=center />


<!-- ### 3. Machine Learning and Data Science

### 4. Smart Healthcare -->

<!-- ### Other Topics, such as machine learning methodology -->

## Collaborators

I collaborate closely with [Prof. Shaodan Ma (Professor, University of Macau)](https://scholar.google.co.uk/citations?user=43edNugAAAAJ&hl=en), [Prof. Guanghua Yang (Professor, IET Fellow, Jinan University)](https://scholar.google.co.uk/citations?user=0GaD5AEAAAAJ&hl=en), [Prof. Bruno Clerckx (Professor, IEEE Fellow, Imperial College London)](https://profiles.imperial.ac.uk/b.clerckx), [Prof. Xi Yang (Professor, East China Normal University)](https://faculty.ecnu.edu.cn/_s15/yx2/main.psp), [Prof. Feifei Gao (Professor, IEEE Fellow, Tsinghua University)](https://scholar.google.com/citations?user=_VDYtKMAAAAJ&hl=en), [Prof. Zheng Shi (Professor, Jinan University)](https://scholar.google.com/citations?user=_DQ7HfQAAAAJ&hl=en), [Prof. Qing Xue (Associate Professor, Chongqing University of Posts and Telecommunications)](https://scholar.google.com/citations?user=kK2thisAAAAJ&hl=zh-CN), [Prof. Weiqiang Tan (Professor, Guangzhou University)](https://aicom.gzhu.edu.cn/info/1160/1033.htm), and [Dr. Jintao Wang (Postdoctoral Researcher, University of Macau)](https://scholar.google.com/citations?hl=zh-CN&user=dkQrb10AAAAJ) on wireless communications, and with [Prof. Yunxuan Dong (Assistant Professor, Guangxi University)](https://scholar.google.com/citations?user=dYcYJfUAAAAJ&hl=en&authuser=1) on applied data mining.

Feel free to [drop me an email](mailto:binggui.zhou@imperial.ac.uk) if you would like to collaborate with me.
