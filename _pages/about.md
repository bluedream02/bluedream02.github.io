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

I am a master’s student in Software Engineering at [Zhejiang University](https://www.zju.edu.cn/english/), advised by [Dr. Tianyu Du](https://tydusky.github.io/) and [Prof. Shouling Ji](https://nesa.zju.edu.cn/webpage/crew/jsl.html). Before that, I received my bachelor’s degree in Cyberspace Security from Nanjing University of Science and Technology.

My research focuses on **LLM post-training, reliable agents, and AI safety**. I am particularly interested in enhancing the reasoning and agentic capabilities of large language models through post-training and reinforcement learning, while improving their safety and reliability in real-world applications.

I have **seven first-author papers** accepted at NeurIPS, ICLR, AAAI, WWW, ACL, and EMNLP. During my master’s studies, I have also had the opportunity to collaborate with researchers from industry, including **Taobao & Tmall Group of Alibaba** and **OPPO Research Institute**.

**I am currently open to opportunities in LLM algorithm engineering.** Feel free to [get in touch](mailto:xunaen@zju.edu.cn).


# 🔥 News
- *2026.12*: &nbsp; 🎉 One paper was accepted by [AAAI 2027]([https://nips.cc/](https://aaai.org/conference/aaai/aaai-27/)).
- *2026.09*: &nbsp; 🎉 One paper was accepted by [NeurIPS 2026](https://nips.cc/).
- *2026.04*: &nbsp; 🎉 One paper was accepted by [ACL 2026](https://2026.aclweb.org/).
- *2026.01*: &nbsp; 🎉 One paper was accepted by [ICLR 2026](https://iclr.cc/).
- *2026.01*: &nbsp; 🎉 One paper was accepted by [WWW 2026](https://www2026.thewebconf.org/).
- *2025.11*: &nbsp; 🎉 One paper was selected for **ORAL** presentation at AAAI’26!
- *2025.11*: &nbsp; 🎉 One paper was accepted by [AAAI 2026](https://aaai.org/conference/aaai/aaai-26/).
- *2025.08*: &nbsp; 🎉 One paper was accepted by [EMNLP 2025](https://2025.emnlp.org/).

# 📝 Publications

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2026</div><img src='images/neurips2026.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[StateTree: Enhancing Long-term Dialogue Reasoning via Reinforcement Learning](https://arxiv.org/abs/2609.38809)

**Naen Xu**\*, Wanqing Cui\*, Yibo Hu, Shixin Hong, Hengyu An, Meiguang Jin, Junfeng Ma, Tianyu Du, **NeurIPS 2026**. [[Code](https://github.com/bluedream02/StateTree)] [CCF A] 

<strong><span class='show_paper_citations' data='kBqTzrwAAAAJ:5nxA0vEk-isC'></span></strong>
- A state-tree reasoning task that teaches models to retrieve, update, and combine information across long conversations through reinforcement learning. StateTree-14B generalizes from 10K-context training to 128K dialogue evaluation, reaching 74.2 F1 on LoCoMo. 

</div>
</div>

- ``AAAI 2027`` [MemForage: Learning to Forage in Structured Memory via Reinforcement Learning](https://arxiv.org/abs/), **Naen Xu**, Wanqing Cui, Yibo Hu, Shixin Hong, Hengyu An, Meiguang Jin, Junfeng Ma, Chunyi Zhou, Yuyuan Li, Tianyu Du, **AAAI 2027**. [[Code](https://github.com/bluedream02/MemForage)] [CCF A]
- ``NeurIPS 2026`` [StateTree: Enhancing Long-term Dialogue Reasoning via Reinforcement Learning](https://arxiv.org/abs/2609.38809), **Naen Xu**\*, Wanqing Cui\*, Yibo Hu, Shixin Hong, Hengyu An, Meiguang Jin, Junfeng Ma, Tianyu Du, **NeurIPS 2026**. [[Code](https://github.com/bluedream02/StateTree)] [CCF A]
- ``ICLR 2026`` [When Agents “Misremember” Collectively: Exploring the Mandela Effect in LLM-based Multi-Agent Systems](https://openreview.net/forum?id=yIoMqDes7O), **Naen Xu**, Hengyu An, Shuo Shi, Jinghuai Zhang, Chunyi Zhou, Changjiang Li, Tianyu Du, Zhihui Fu, Jun Wang, Shouling Ji, **ICLR 2026**. [[Code](https://github.com/bluedream02/Mandela-Effect)] [CCF A]
- ``WWW 2026`` [FraudShield: Knowledge Graph Empowered Defense for LLMs against Fraud Attacks](https://arxiv.org/abs/2601.22485), **Naen Xu**\*, Jinghuai Zhang\*, Ping He, Chunyi Zhou, Jun Wang, Zhihui Fu, Tianyu Du, Zhaoxiang Wang, Shouling Ji, **WWW 2026**. [[Code](https://github.com/bluedream02/FraudShield)] [CCF A]
- ``AAAI 2026`` [Bridging the Copyright Gap: Do Large Vision-Language Models Recognize and Respect Copyrighted Content?](https://arxiv.org/abs/2512.21871), **Naen Xu**\*, Jinghuai Zhang\*, Changjiang Li, Hengyu An, Chunyi Zhou, Jun Wang, Boyu Xu, Yuyuan Li, Tianyu Du, Shouling Ji, **AAAI <span style="color:red">(Oral)</span> 2026**. [[Code](https://github.com/bluedream02/CopyGuard)] [CCF A]
- ``ACL 2026`` [“I See What You Did There”: Can Large Vision-Language Models Understand Multimodal Puns?](https://arxiv.org/pdf/2604.05930), **Naen Xu**, Jiayi Sheng, Changjiang Li, Chunyi Zhou, Yuyuan Li, Jun Wang, Zhihui Fu, Tianyu Du, Jinbao Li, Shouling Ji, **ACL Main 2026**. [[Code](https://github.com/bluedream02/MultiPun)] [CCF A]
- ``EMNLP 2025`` [VideoEraser: Concept Erasure in Text-to-Video Diffusion Models](https://arxiv.org/abs/2508.15314), **Naen Xu**\*, Jinghuai Zhang\*, Changjiang Li, Zhi Chen, Chunyi Zhou, Qingming Li, Tianyu Du, Shouling Ji, **EMNLP (Main) 2025**. [[Code](https://github.com/bluedream02/VideoEraser)] [TH-CPL A]

# 🎓 Education
- *2024.09 – 2027.06 (expected)*, M.E., Software Engineering, Zhejiang University, Hangzhou. 
- *2020.09 - 2024.06*, B.E., Cyberspace Security, Nanjing University of Science and Technology, Nanjing. 


# 🎖 Honors and Awards
- *2026.10* National Scholarship (Master)
- *2023.10* National Scholarship (Undergraduate)
