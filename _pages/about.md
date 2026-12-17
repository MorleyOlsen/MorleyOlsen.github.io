---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I'm a master student at SIGS, THU. Prior to that, I received my bachelor's degree at CIEE, CAU. Previously, I was focusing on the interdisciplinary applications of both Agriculture and Artificial Intelligence. Now my research interests include Computer Vision, Multi-modal Large Language Models, Generative Models, etc. I am now actively looking for **internships and collaborations** in these fields! Feel free to contact with me through email(morleyolsen [AT] foxmail [DOT] com)!

# 🔥 News
<style>
.news-scroll {
  max-height: 220px;
  overflow-y: auto;
  padding-right: 10px;
}
</style>
<div class="news-scroll" markdown="1">
- *2026.12*: 🎉🎉 1 paper was accepted by ICLR 2027 (CCF-A Conference)!
- *2026.11*: 🎉🎉 1 paper was accepted by Expert Systems With Applications (SCI JCR-Q1 Journal)!
- *2026.10*: 🙌🙌 We released [UP-MOPD](https://arxiv.org/abs/2610.08398) on arXiv!
- *2026.10*: 🙌🙌 We released [Trim-ReID](https://arxiv.org/abs/2610.04361) on arXiv!
- *2026.09*: 🎉🎉 1 paper was accepted by EMNLP 2026 Workshop (CCF-B Conference Workshop)!
- *2026.08*: 🎉🎉 1 paper was accepted by ICONIP 2026 (CCF-C Conference)!
- *2026.08*: 🎈🎈 I joined Ant Group as an intern!
- *2026.08*: 🙌🙌 We released [EffectLearner](https://arxiv.org/abs/2608.05565) on arXiv!
- *2026.05*: 🙌🙌 We released [AVBench](https://arxiv.org/abs/2605.24652) on arXiv!
- *2026.04*: 🙌🙌 We released [MemGround](https://arxiv.org/abs/2604.14158) on arXiv!
- *2026.04*: 🎈🎈 I joined Huawei as an intern!
- *2026.03*: 🙌🙌 We released [VisBrowse-Bench](https://arxiv.org/abs/2603.16289) on arXiv!
- *2026.01*: 🎉🎉 1 paper was accepted by ICLR 2026 (CCF-A Conference)!
- *2025.12*: 🙌🙌 We released [EgoLCD](https://arxiv.org/abs/2512.04515) on arXiv!
- *2025.12*: 🎉🎉 1 paper was accepted by AAAI 2026 Workshop (CCF-A Conference Workshop)!
- *2025.08*: 🎉🎉 1 paper was accepted by CAIT 2025 (EI Conference)!
- *2025.05*: 🎉🎉 1 paper was accepted by Plants (SCI JCR-Q1 Journal)!
- *2024.10*: 🎈🎈 I joined Xiaomi as an intern!
- *2024.09*: 🎉🎉 I am pre-admitted to THU as a master student!
</div>

# 📝 Papers 
▲: Equal contribution. <a href="https://scholar.google.com/citations?hl=en&user=hectR7oAAAAJ" target="_blank">
  <img
    src="https://img.shields.io/badge/dynamic/json?label=Citations&query=total_citations&url=https%3A%2F%2Fcse.bth.se%2F~fer%2Fgooglescholar-api%2Fgooglescholar.php%3Fuser%3DhectR7oAAAAJ&logo=googlescholar&logoColor=white&labelColor=4285F4&color=4285F4&style=flat-square"
    alt="Google Scholar Citations">
</a>

<h3>Conference Papers</h3>
- <img src="https://img.shields.io/badge/ICLR-2027-blue?style=flat-square"> *[UP-MOPD: Update Projection in Multi-Teacher On-Policy Distillation](https://openreview.net/forum?id=LZxfSX1Oqu)*

  Taojie Zhu, Jing Jin, Yuan Xia, Chenyang Ding, Qunshan He, `Wanke Xia`, Tao Sun, Yan Chen, Jian Wang, Jinjie Gu, Tao Feng.
- <img src="https://img.shields.io/badge/EMNLP(Workshop)-2026-blue?style=flat-square"> *[MemGround: Evaluating Memory Behavior of Large Language Models in Long-Horizon Gamified Scenarios](https://openreview.net/forum?id=nWU9cZhrgc)*

  Yiting Zhao▲, `Wanke Xia▲`, Yihang Ding▲, Jinbo Su, Jialiang Yang, Zhengbo Zhang, Ke Wang, Wenming Yang.
- <img src="https://img.shields.io/badge/ICONIP-2026-blue?style=flat-square"> *[IRGNN: Efficient Invariant Radar Graph Neural Network for Radar Point Cloud Object Detection](https://link.springer.com/chapter/10.1007/978-981-92-8233-3_31)*

  Xiao Guo, `Wanke Xia`, Lili Yang, Caicong Wu.
- <img src="https://img.shields.io/badge/ICLR-2026-blue?style=flat-square"> *[HSSBench: Benchmarking Humanities and Social Sciences Ability for Multimodal Large Language Models](https://openreview.net/forum?id=iQsKotob31)*

  Zhaolu Kang, Junhao Gong, Jiaxu Yan, `Wanke Xia`, Yian Wang, Zhuo Cheng, Wenhao Cao, Ziwen Wang, Zhiyuan Feng, Huaxuan Ding, Siqi He, Shannan Yan, Xiaomin He, Junzhe Chen, Chaoya Jiang, Wei Ye, Kaidong Yu, Xuelong Li.
- <img src="https://img.shields.io/badge/AAAI(Workshop)-2026-blue?style=flat-square"> *[An Overall Real-Time Mechanism for Classification and Quality Evaluation of Rice](https://openreview.net/forum?id=l6HwDE5Qi5)*

  `Wanke Xia▲`, Ruoxin Peng▲, Haoqi Chu, Xinlei Zhu, Zhiyu Yang, Yiting Zhao, Lili Yang.
- <img src="https://img.shields.io/badge/CAIT-2025-blue?style=flat-square"> *[An Improved Pure Fully Connected Neural Network for Rice Grain Classification](https://ieeexplore.ieee.org/abstract/document/11424698/)*

  `Wanke Xia`, Bo Lv, Xunwen Xiang, Ruoxin Peng, Haoqi Chu, Xinlei Zhu, Zhiyu Yang, Lili Yang.

<h3>Jounral Papers</h3>
- <img src="https://img.shields.io/badge/ESWA-2026-green?style=flat-square"> *[DSFC-Net: A Dual-Encoder Spatial and Frequency Co-Awareness Network for Rural Road Extraction](https://www.sciencedirect.com/science/article/pii/S0957417426040431)*

  Zhengbo Zhang, Yihe Tian, `Wanke Xia`, Lin Chen, Yue Sun, Kun Ding, Ying Wang, Bing Xu, Shiming Xiang.
- <img src="https://img.shields.io/badge/Plants-2025-green?style=flat-square"> *[A Comprehensive Review of Deep Learning Applications in Cotton Industry: From Field Monitoring to Smart Processing](https://www.mdpi.com/2223-7747/14/10/1481)*

  Zhiyu Yang, `Wanke Xia`, Haoqi Chu, Wenhao Su, Ruifeng Wang, Haihua Wang.


<h3>Preprints</h3>
- <img src="https://img.shields.io/badge/arXiv-2026-red?style=flat-square"> *[TRIM-ReID: Duplication-Aware Token Reduction and Modality-Aligned Interaction for Multi-Modal Object Re-Identification](https://arxiv.org/abs/2610.04361)*

  `Wanke Xia▲`, Ruiding Zhu▲, Xingguo Xu, Zhengbo Zhang, Dongxia Liu, Yuan Jin, Taojie Zhu, Yiting Zhao, Yihang Ding.
- <img src="https://img.shields.io/badge/arXiv-2026-red?style=flat-square"> *[EffectLearner: World-Aware Object-Effect Reasoning for Real-World Video Object Removal](https://arxiv.org/abs/2608.05565)*

  Feier Wu▲, `Wanke Xia▲`, Xu He▲, Zilang Zhou, Si Chen, Dongxia Liu, Liyang Chen, Qimeng Wu, Zhengbo Zhang, Wenming Yang, Zhiyong Wu.
- <img src="https://img.shields.io/badge/arXiv-2026-red?style=flat-square"> *[AVBench: Human-Aligned and Automated Evaluation Benchmark for Audio-Video Generative Models](https://arxiv.org/abs/2605.24652)*

  Jialiang Yang, Bin Xia, Ruihang Chu, Dingdong Wang, `Wanke Xia`, Zhun Mou, Tianyang Zhong, Yiting Zhao, Wenming Yang.
- <img src="https://img.shields.io/badge/arXiv-2026-red?style=flat-square"> *[VisBrowse-Bench: Benchmarking Visual-Native Search for Multimodal Browsing Agents](https://arxiv.org/abs/2603.16289)*

  Zhengbo Zhang, Jinbo Su, Zhaowen Zhou, Changtao Miao, Yuhan Hong, Qimeng Wu, Yumeng Liu, Feier Wu, Yihe Tian, Yuhao Liang, Zitong Shan, `Wanke Xia`, Yifan Zhang, Bo Zhang, Zhe Li, Shiming Xiang, Ying Yan.
- <img src="https://img.shields.io/badge/arXiv-2025-red?style=flat-square"> *[EgoLCD: Egocentric Video Generation with Long Context Diffusion](https://arxiv.org/abs/2512.04515)*

  Liuzhou Zhang, Jiarui Ye, Yuanlei Wang, Ming Zhong, Mingju Gao, `Wanke Xia`, Bowen Zeng, Zeyu Zhang, Hao Tang.

# 🎖 Honors
<style>
.news-scroll {
  max-height: 220px;
  overflow-y: auto;
  padding-right: 10px;
}
</style>
<div class="news-scroll" markdown="1">
- *2026.10*, Second-Class Comprehensive Merit Scholarship (SIGS).
- *2025.06*, Outstanding Graduate of Beijing Ordinary Colleges and Universities.
- *2024.12*, National Scholarship.
- *2024.10*, Lenovo Scholarship.
- *2023.12*, National Encouragement Scholarship.
- *2023.11*, Lenovo Scholarship.
- *2022.12*, National Encouragement Scholarship.
- *2021.12*, National Encouragement Scholarship.
</div>

# 📖 Educations
- *2025.09 - 2028.06 (expected)*, M.S. in Electronic and Information Engineering, Shenzhen International Graduate School, Tsinghua University. 
- *2021.09 - 2025.06*, B.E. in Computer Science and Technology, College of Information and Electrical Engineering, China Agricultural University. 

<!-- - *2025.02 - 2025.03*, LLM Agent Group, `Easthome`, Beijing, China. -->
# 💻 Internships
- *2026.08 - Present*, CTO (Ling Foundation Model), `Ant Group`, Hangzhou, China.
- *2026.04 - 2026.08*, 2012 Laboratories (Pangu Foundation Model), `Huawei`, Shenzhen, China.
- *2024.10 - 2025.02*, International Internet Business Department, `Xiaomi`, Beijing, China.
