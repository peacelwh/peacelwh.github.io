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

<!--Since September 2023, I have been pursuing a Master-Doctor Program in Artificial Intelligence at Shandong University (SDU), advised by Prof.  [Yilong Yin](https://faculty.sdu.edu.cn/ylyin) and co-advised by Associate Prof.  [Qiangchang Wang](https://faculty.sdu.edu.cn/wangqiangchang).-->

Since September 2023, I have been pursuing an integrated master’s and Ph.D. program in Artificial Intelligence at Shandong University (SDU), under the supervision of [Prof. Yilong Yin](https://faculty.sdu.edu.cn/ylyin/). During my studies, I have also worked closely with [Prof. Qiangchang Wang](https://faculty.sdu.edu.cn/wangqiangchang/) and [Prof. Zhongyi Han](https://faculty.sdu.edu.cn/hanzhongyi/zh_CN/index.htm). Since September 2025, I have been a joint Ph.D. candidate at Shenzhen Loop Area Institute (SLAI), under the supervision of [Prof. Liqiang Nie](https://liqiangnie.github.io/), where I also work closely with [Prof. Liang Han](https://homepage.hit.edu.cn/hanlianghit).

My research focuses on multimodal perception, learning, and interaction with the physical world under constrained conditions, such as Few-Shot Learning (FSL), Multimodal Sentiment Analysis (MSA), and Vision-Language-Action models (VLA). Relevant work has been published at notable conferences and journals, including NeurIPS, ICLR, and ACM MM. I have served as a reviewer for leading conferences and journals in computer vision and machine learning, including IEEE TPAMI, IEEE TIP, IEEE TMM, NeurIPS, ICLR, and CVPR. My research interests include Embodied AI, Agentic RSI, and Multimodal Large Language Models.

<p style="color: red;"> I’m very willing to participate in academic discussions and collaborations, so please feel free to contact me! </p>


# 🔥 News
- *2026.12*: &nbsp;🎉 One paper is accepted by ICLR 2027!
- *2026.12*: &nbsp;🎉 One paper and co-authored paper are accepted by AAAI 2027!
- *2026.12*: &nbsp;🎉 Won Third Prize in RoboSynChallenge at the NeurIPS 2026 Competition Workshop!
- *2026.11*: &nbsp;🎉 Awarded the National Scholarship!
- *2026.10*: &nbsp;🎉 入选中国科协青培博士生专项！
- *2026.09*: &nbsp;🎉 One paper is accepted by NeurIPS 2026!
- *2026.05*: &nbsp;🎉 Co-authored papers are accepted by IEEE TCSVT, IEEE TAI, and Neurcomputing!
- *2026.01*: &nbsp;🎉 One paper is accepted by ICLR 2026!
- *2025.09*: &nbsp;🎉 One paper is accepted by NeurIPS 2025!
- *2025.03*: &nbsp;🎉 One paper is accepted by ICME 2025 (oral)!
- *2024.10*: &nbsp; Attending ACM MM in Melbourne, Australia.
- *2024.07*: &nbsp;🎉 One paper is accepted by ACM MM 2024!


# 📝 Publications 
<!-- Paper7 -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='images/Consensus-Complement.png' alt="Consensus-Complement Subspace Fusion framework for multimodal sentiment analysis" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Consensus-Complement Subspace Fusion for Multimodal Sentiment Analysis

**Wenhao Li**, Xusheng Liang, Chong Xiao, Taihua Chen, Qiangchang Wang, Rundong He, Pu Wang, Zhibin Wu, Yilong Yin

_ICLR 2027_

</div>
</div>


<!-- Paper6 -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027</div><img src='images/StateVLA.png' alt="StateVLA framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

StateVLA: Persistent 3D State Learning for Geometry-Grounded Vision-Language-Action Models

**Wenhao Li**, Changfeng Sun, Yuhao Wei, Liang Han, Yilong Yin, Liqiang Nie

_AAAI 2027_

[**Code**](https://github.com/peacelwh/StateVLA)

</div>
</div>


<!-- PeaceVLA -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2026 Competition</div><img src='images/PeaceVLA.png' alt="PeaceVLA sim-real co-training and guarded execution for dual-arm manipulation" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Time-Aligned Sim-Real Co-Training and Guarded Execution for Dual-Arm Manipulation

**Wenhao Li**, Yurong Liu, Kai Kang, Yilong Yin, Liqiang Nie

_NeurIPS 2026 RoboSynChallenge Competition Third Prize_

[**Paper**](https://arxiv.org/abs/2612.27965) &emsp; [**Code**](https://github.com/peacelwh/robosyn_team_submission)

</div>
</div>


<!-- Paper5 -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2026</div><img src='images/SemMSA.png' alt="SemMSA framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

SemMSA: Latent Semantic-Aided Robust Multimodal Sentiment Analysis with Incomplete Data

**Wenhao Li**, Zhibin Wu, Chong Xiao, Qiangchang Wang

_NeurIPS 2026_

[**Paper**](https://arxiv.org/abs/2609.30238) &emsp; [**Code**](https://github.com/peacelwh/SemMSA) &emsp; [**Project**](https://peacelwh.github.io/SemMSA/)

</div>
</div>


<!-- Paper4 -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img src='images/DVLA-RL.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

DVLA-RL: Dual-Level Vision–Language Alignment with Reinforcement Learning Gating for Few-Shot Learning

**Wenhao Li**,  Xianjing Meng, Qiangchang Wang, Zhongyi Han, Zhibin Wu, Yilong Yin

_ICLR 2026_

[**arXiv**](https://arxiv.org/abs/2602.00795) 

</div>
</div>


<!-- Paper3 -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2025</div><img src='images/VT-FSL.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

VT-FSL: Bridging Vision and Text with LLMs for Few-Shot Learning

**Wenhao Li**, Qiangchang Wang, Xianjing Meng, Zhibin Wu, Yilong Yin

_NeurIPS 2025_

[**Paper**](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a52969d383a4588c8a3857017a0195f8-Abstract-Conference.html) &emsp; [**arXiv**](https://arxiv.org/abs/2509.25033) &emsp; [**Code**](https://github.com/peacelwh/VT-FSL) 

</div>
</div>


<!-- Paper2 -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICME 2025 (oral)</div><img src='images/SAA.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Semantic-Aware Adaptation with Hierarchical Multimodal Prompts for Few-Shot Learning

**Wenhao Li**, Qiangchang Wang, Jing Li, Shengnan Zhao, Mindi Ruan, Yilong Yin

_ICME 2025 (oral)_

[**Paper**](https://doi.org/10.1109/ICME59968.2025.11210237) 

</div>
</div>


<!-- Paper1 -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACM MM 2024</div><img src='images/KTPP.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

KNN Transformer with Pyramid Prompts for Few-Shot Learning

**Wenhao Li**, Qiangchang Wang, Peng Zhao, Yilong Yin

_ACM MM 2024_

[**arXiv**](https://arxiv.org/abs/2410.10227) &emsp; [**Paper**](https://doi.org/10.1145/3664647.3680601) 


<!-- [**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong> -->
<!-- - Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
</div>
</div>



# 🎖 Honors and Awards 
- *2026.12* NeurIPS 2026 Competition Workshop RoboSynChallenge Third Prize
- *2026.11* National Scholarship, China
- *2026.10* 中国科协青年科技人才培育工程博士生专项计划（托举单位：中国计算机学会）
- *2026.10* “华为杯”第八届中国研究生人工智能创新大赛全国三等奖（开放赛题-机器人与具身智能）
- *2025.10* NeurIPS 2025 Scholar Award.
- *2024.12* SDU Outstanding Student (First-Class)
- *2024.11* WEICHAI Power Scholarship (Top 2%)
- *2023.04* Shandong Outstanding Graduate, China
- *2022.12* Shandong Government Scholarship, China
- *2022.05* President Scholarship (Top 1%)

# 📖 Educations
- *2025.09 - Present*, Joint Ph.D, Shenzhen Loop Area Institute. 
- *2023.09 - Present*, Master-Doctor Program, Shandong University, Artificial Intelligence.


<!-- # 💬 Invited Talks -->
<!-- - *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->

<!--# 💻 Internships-->

<!-- # 📘 Notes -->
