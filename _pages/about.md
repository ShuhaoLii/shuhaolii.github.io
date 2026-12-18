---
permalink: /
title: "👋 About Me"
seo_title: "Shuhao Li (李舒豪)"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am currently a Ph.D. candidate at the [**School of Computer Science, Fudan University**](https://cs.fudan.edu.cn/24248/list.htm) (2023–present), under the supervision of [**Prof. Weidong Yang**](https://datascience.fudan.edu.cn/5a/cc/c13398a154316/page.htm). I am also a joint Ph.D. student at [**Nanyang Technological University**](https://www.ntu.edu.sg/) (2025–present), advised by [**Prof. Siqiang Luo**](https://siqiangluo.com/). Prior to this, I received my M.S. degree from Guangzhou University in June 2023, advised by [**Prof. Xiaofang Zhou**](https://sites.google.com/view/xiaofang-zhou/home).


# 🔍 Research Interests

My research focuses on **spatio-temporal data intelligence**, with an emphasis on **spatio-temporal data management**, **time-series modeling**, **intelligent transportation**, and **automated data science**. I am interested in building scalable and generalizable methods that transform heterogeneous spatio-temporal data into reliable prediction, analysis, and decision-support systems. My current work covers:

<div class="research-grid">
  <div class="research-card">
    <div class="research-card-title"><i class="fas fa-database"></i> Spatio-temporal data mining and management</div>
    <div class="research-card-desc">Modeling and organizing heterogeneous graphs, sequences, regions, roads, lanes, and urban sensing data.</div>
    <div class="research-card-papers"><a class="paper-chip" href="#pub-grasp">GRASP · KDD'27</a><a class="paper-chip" href="#pub-st-moe">ST-MoE · CIKM'23</a></div>
  </div>
  <div class="research-card">
    <div class="research-card-title"><i class="fas fa-road"></i> Intelligent transportation and urban computing</div>
    <div class="research-card-desc">Developing fine-grained forecasting and inference methods for regional, road-level, and lane-level traffic systems.</div>
    <div class="research-card-papers"><a class="paper-chip" href="#pub-roaddiff">RoadDiff · KDD'25</a><a class="paper-chip" href="#pub-benchmark">Lane-level Benchmark · TKDE'25</a><a class="paper-chip" href="#pub-mcgvae">McgVAE · CIKM'24</a><a class="paper-chip" href="#pub-st-abc">ST-ABC · ICDE'24</a></div>
  </div>
  <div class="research-card">
    <div class="research-card-title"><i class="fas fa-layer-group"></i> Pre-trained models for spatio-temporal data</div>
    <div class="research-card-desc">Designing efficient and transferable pre-training frameworks for cross-scale and cross-domain spatio-temporal prediction.</div>
    <div class="research-card-papers"><a class="paper-chip" href="#pub-minitraffic">MiniTraffic · ICML'26</a><a class="paper-chip" href="#pub-roi-demand">ROI-demand · ICDE'23</a></div>
  </div>
  <div class="research-card">
    <div class="research-card-title"><i class="fas fa-robot"></i> LLMs and agents for automated data science</div>
    <div class="research-card-desc">Exploring how LLMs and agentic systems can assist data understanding, model design, workflow automation, and human-AI collaboration.</div>
    <div class="research-card-papers"><a class="paper-chip" href="#pub-autobricks">AutoBricks · ICLR'27</a><a class="paper-chip" href="#pub-st-lego">ST-LEGO · WWW'26</a></div>
  </div>
</div>

I warmly welcome collaborations with researchers interested in **spatio-temporal data mining, intelligent transportation, time-series modeling, and large models**.

For more information, please visit my academic profiles: [Google Scholar](https://scholar.google.com/citations?user=lS915b8AAAAJ&hl=zh-CN) · [DBLP](https://dblp.org/pid/25/5081-1.html).

# 💥 News 

<div class="news-box" markdown="1">

- <span style="color:#FF8C00;">[Dec 2026]</span> Our paper **AutoBricks** on LLM-driven automated model building for spatio-temporal forecasting has been accepted to **ICLR 2027**.  
- <span style="color:#FF8C00;">[Nov 2026]</span> Our paper **GRASP** on large-scale spatio-temporal forecasting has been accepted to **KDD 2027**.  
- <span style="color:#FF8C00;">[May 2026]</span> Our paper **MiniTraffic** on fine-grained traffic prediction has been accepted to **ICML 2026**.  
- <span style="color:#FF8C00;">[Jan 2026]</span> Our paper **ST-LEGO** on LLM-based spatio-temporal model design has been accepted to **WWW 2026**.  
- <span style="color:#FF8C00;">[May 2025]</span> Our paper on **fine-grained traffic inference** has been accepted to **KDD 2025**.  
- <span style="color:#FF8C00;">[Feb 2025]</span> Our work on the **lane-level traffic prediction benchmark and baselines** has been accepted to **TKDE**.  
- <span style="color:#FF8C00;">[Jul 2024]</span> Our paper **McgVAE** on lane-level traffic prediction has been accepted to **CIKM 2024**.  
- <span style="color:#FF8C00;">[Mar 2024]</span> Our paper **ST-ABC** on lane-level traffic prediction has been accepted to **ICDE 2024**.  

</div>

# 📑 Selected Publications {#selected-publications}

<div class="pub-list">

<p class="pub-year">2027</p>

<div class="pub-item" id="pub-autobricks">
  <div class="pub-badge-col">
    <img src="/images/pub/AutoBricks.png" class="pub-thumb" alt="AutoBricks thumbnail">
    <span class="pub-venue-abbr">ICLR</span>
  </div>
  <div class="pub-body">
    <div class="pub-title">AutoBricks: LLM-Driven Automated Brick Building for Spatio-Temporal Forecasting</div>
    <div class="pub-authors"><strong>Shuhao Li</strong>, Weidong Yang, Yue Cui, Lipeng Ma, Yingbo Zhou, Siqiang Luo</div>
    <div class="pub-venue-line"><em>International Conference on Learning Representations (ICLR), 2027</em><span class="ccf-badge ccf-a">CCF A</span></div>
  </div>
</div>

<div class="pub-item" id="pub-grasp">
  <div class="pub-badge-col">
    <img src="/images/pub/GRASP.png" class="pub-thumb" alt="GRASP thumbnail">
    <span class="pub-venue-abbr">KDD</span>
  </div>
  <div class="pub-body">
    <div class="pub-title">LLM-Guided Semantic Graph Decomposition with Adaptive Operator Allocation for Large-Scale Spatio-Temporal Forecasting</div>
    <div class="pub-authors"><strong>Shuhao Li</strong>, Weidong Yang, Wei Zhuo, Yue Cui, Fan Zhang, Siqiang Luo</div>
    <div class="pub-venue-line"><em>ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD), 2027</em><span class="ccf-badge ccf-a">CCF A</span></div>
  </div>
</div>

<p class="pub-year">2026</p>

<div class="pub-item" id="pub-minitraffic">
  <div class="pub-badge-col">
    <img src="/images/pub/MiniTraffic.png" class="pub-thumb" alt="MiniTraffic thumbnail">
    <span class="pub-venue-abbr">ICML</span>
  </div>
  <div class="pub-body">
    <div class="pub-title">Being More Lightweight and Practical: Mini-sized Contrastive Learning Pre-trained Models for Fine-grained Traffic Task</div>
    <div class="pub-authors"><strong>Shuhao Li</strong>, Weidong Yang, Ben Fei, Yue Cui, Lipeng Ma, Fan Zhang</div>
    <div class="pub-venue-line"><em>International Conference on Machine Learning (ICML), 2026</em><span class="ccf-badge ccf-a">CCF A</span></div>
    <div class="pub-links">
      <a href="https://icml.cc/virtual/2026/poster/66525" class="pub-btn" target="_blank"><i class="fas fa-file-pdf"></i> PDF</a>
      <a href="https://github.com/ShuhaoLii/Mini-Traffic" class="pub-btn" target="_blank"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<div class="pub-item" id="pub-st-lego">
  <div class="pub-badge-col">
    <img src="/images/pub/ST-LEGO.png" class="pub-thumb" alt="ST-LEGO thumbnail">
    <span class="pub-venue-abbr">WWW</span>
  </div>
  <div class="pub-body">
    <div class="pub-title">ST-LEGO: Large Language Models as Modular Architects for Traffic Prediction</div>
    <div class="pub-authors"><strong>Shuhao Li</strong>, Weidong Yang, Yue Cui, Lipeng Ma, Yixuan Li, Chaoteng Wu, Lu Qin, Fan Zhang</div>
    <div class="pub-venue-line"><em>Proceedings of the ACM Web Conference (WWW), 2026</em><span class="ccf-badge ccf-a">CCF A</span></div>
    <div class="pub-links">
      <a href="https://dl.acm.org/doi/abs/10.1145/3774904.3792132" class="pub-btn" target="_blank"><i class="fas fa-file-pdf"></i> PDF</a>
      <a href="https://github.com/ShuhaoLii/ST-LEGO" class="pub-btn" target="_blank"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<p class="pub-year">2025</p>

<div class="pub-item" id="pub-roaddiff">
  <div class="pub-badge-col">
    <img src="/images/pub/RoadDiff.png" class="pub-thumb" alt="RoadDiff thumbnail">
    <span class="pub-venue-abbr">KDD</span>
  </div>
  <div class="pub-body">
    <div class="pub-title">Fine-Grained Traffic Inference from Road to Lane via Spatio-Temporal Graph Node Generation</div>
    <div class="pub-authors"><strong>Shuhao Li</strong>, Weidong Yang, Yue Cui, Xiaoxing Liu, Lingkai Meng, Lipeng Ma, Fan Zhang</div>
    <div class="pub-venue-line"><em>ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD), 2025</em><span class="ccf-badge ccf-a">CCF A</span></div>
    <div class="pub-links">
      <a href="https://dl.acm.org/doi/abs/10.1145/3711896.3736961" class="pub-btn" target="_blank"><i class="fas fa-file-pdf"></i> PDF</a>
      <a href="https://github.com/ShuhaoLii/RoadDiff" class="pub-btn" target="_blank"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<div class="pub-item" id="pub-benchmark">
  <div class="pub-badge-col">
    <img src="/images/pub/Benchmark.png" class="pub-thumb" alt="Benchmark thumbnail">
    <span class="pub-venue-abbr journal">TKDE</span>
  </div>
  <div class="pub-body">
    <div class="pub-title">Unifying Lane-Level Traffic Prediction From a Graph Structural Perspective: Benchmark and Baseline</div>
    <div class="pub-authors"><strong>Shuhao Li</strong>, Yue Cui, Jingyi Xu, Libin Li, Lingkai Meng, Weidong Yang, Fan Zhang, Xiaofang Zhou</div>
    <div class="pub-venue-line"><em>IEEE Transactions on Knowledge and Data Engineering (TKDE), 37(9): 5699–5718, 2025</em><span class="ccf-badge ccf-a">CCF A</span><span class="ccf-badge sci-q1">SCI Q1</span></div>
    <div class="pub-links">
      <a href="https://ieeexplore.ieee.org/abstract/document/11039090/" class="pub-btn" target="_blank"><i class="fas fa-file-pdf"></i> PDF</a>
      <a href="https://github.com/ShuhaoLii/LaneLevel-Traffic-Benchmark" class="pub-btn" target="_blank"><i class="fab fa-github"></i> Code</a>
      <a href="https://mp.weixin.qq.com/s/5j2wy0n0YbDL2nUaQubm0A" class="pub-btn" target="_blank"><i class="fas fa-blog"></i> Blog</a>
    </div>
  </div>
</div>

<p class="pub-year">2024</p>

<div class="pub-item" id="pub-mcgvae">
  <div class="pub-badge-col">
    <img src="/images/pub/McgVAE.png" class="pub-thumb" alt="McgVAE thumbnail">
    <span class="pub-venue-abbr">CIKM</span>
  </div>
  <div class="pub-body">
    <div class="pub-title">Seeing the Forest for the Trees: Road-Level Insights Assisted Lane-Level Traffic Prediction</div>
    <div class="pub-authors"><strong>Shuhao Li</strong>, Yue Cui, Jingyi Xu, Jing Zhao, Fan Zhang, Weidong Yang, Xiaofang Zhou</div>
    <div class="pub-venue-line"><em>ACM International Conference on Information and Knowledge Management (CIKM), 2024</em><span class="ccf-badge ccf-b">CCF B</span></div>
    <div class="pub-links">
      <a href="https://dl.acm.org/doi/abs/10.1145/3627673.3679600" class="pub-btn" target="_blank"><i class="fas fa-file-pdf"></i> PDF</a>
      <a href="https://github.com/ShuhaoLii/McgVAE" class="pub-btn" target="_blank"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<div class="pub-item" id="pub-st-abc">
  <div class="pub-badge-col">
    <img src="/images/pub/ST-ABC.png" class="pub-thumb" alt="ST-ABC thumbnail">
    <span class="pub-venue-abbr">ICDE</span>
  </div>
  <div class="pub-body">
    <div class="pub-title">ST-ABC: Spatio-Temporal Attention-Based Convolutional Network for Multi-Scale Lane-Level Traffic Prediction</div>
    <div class="pub-authors"><strong>Shuhao Li</strong>, Yue Cui, Libin Li, Weidong Yang, Fan Zhang, Xiaofang Zhou</div>
    <div class="pub-venue-line"><em>IEEE International Conference on Data Engineering (ICDE), 2024</em><span class="ccf-badge ccf-a">CCF A</span></div>
    <div class="pub-links">
      <a href="https://ieeexplore.ieee.org/abstract/document/10597952/" class="pub-btn" target="_blank"><i class="fas fa-file-pdf"></i> PDF</a>
      <a href="https://github.com/ShuhaoLii/ICDE2024" class="pub-btn" target="_blank"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<p class="pub-year">2023</p>

<div class="pub-item" id="pub-st-moe">
  <div class="pub-badge-col">
    <img src="/images/pub/ST-MoE.png" class="pub-thumb" alt="ST-MoE thumbnail">
    <span class="pub-venue-abbr">CIKM</span>
  </div>
  <div class="pub-body">
    <div class="pub-title">ST-MoE: Spatio-Temporal Mixture-of-Experts for Debiasing in Traffic Prediction</div>
    <div class="pub-authors"><strong>Shuhao Li</strong>, Yue Cui, Yan Zhao, Weidong Yang, Ruiyuan Zhang, Xiaofang Zhou</div>
    <div class="pub-venue-line"><em>ACM International Conference on Information and Knowledge Management (CIKM), 2023</em><span class="ccf-badge ccf-b">CCF B</span></div>
    <div class="pub-links">
      <a href="https://dl.acm.org/doi/abs/10.1145/3583780.3615068" class="pub-btn" target="_blank"><i class="fas fa-file-pdf"></i> PDF</a>
      <a href="https://github.com/ShuhaoLii/Spatio-Temporal-Mixture-of-Experts" class="pub-btn" target="_blank"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<div class="pub-item" id="pub-roi-demand">
  <div class="pub-badge-col">
    <img src="/images/pub/ICDE-2023.png" class="pub-thumb" alt="ICDE-2023 thumbnail">
    <span class="pub-venue-abbr">ICDE</span>
  </div>
  <div class="pub-body">
    <div class="pub-title">ROI-demand Traffic Prediction: A Pre-train, Query and Fine-tune Framework</div>
    <div class="pub-authors">Yue Cui, <strong>Shuhao Li</strong>, Wenjin Deng, Zhaokun Zhang, Jing Zhao, Kai Zheng, Xiaofang Zhou</div>
    <div class="pub-venue-line"><em>IEEE International Conference on Data Engineering (ICDE), 2023</em><span class="ccf-badge ccf-a">CCF A</span></div>
    <div class="pub-links">
      <a href="https://ieeexplore.ieee.org/abstract/document/10184520/" class="pub-btn" target="_blank"><i class="fas fa-file-pdf"></i> PDF</a>
    </div>
  </div>
</div>

</div>  

# 🎤 Oral Presentations {#oral-presentations}

<div class="talk-strip">
  <a class="talk-card" href="/images/talks/WWW2026.jpg" target="_blank"><img src="/images/talks/WWW2026.jpg" alt="ST-LEGO presentation at WWW 2026" loading="lazy"><span class="talk-venue">WWW 2026 · Online (originally Dubai, UAE)</span><span class="talk-paper">ST-LEGO</span></a>
  <a class="talk-card" href="/images/talks/KDD2025.jpg" target="_blank"><img src="/images/talks/KDD2025.jpg" alt="RoadDiff presentation at KDD 2025" loading="lazy"><span class="talk-venue">KDD 2025 · Toronto, Canada</span><span class="talk-paper">Fine-Grained Traffic Inference (RoadDiff)</span></a>
  <a class="talk-card" href="/images/talks/CIKM2024.jpg" target="_blank"><img src="/images/talks/CIKM2024.jpg" alt="McgVAE presentation at CIKM 2024" loading="lazy"><span class="talk-venue">CIKM 2024 · Boise, USA</span><span class="talk-paper">McgVAE</span></a>
  <a class="talk-card" href="/images/talks/ICDE2024.jpg" target="_blank"><img src="/images/talks/ICDE2024.jpg" alt="ST-ABC presentation at ICDE 2024" loading="lazy"><span class="talk-venue">ICDE 2024 · Utrecht, Netherlands</span><span class="talk-paper">ST-ABC</span></a>
  <a class="talk-card" href="/images/talks/CIKM2023.jpg" target="_blank"><img src="/images/talks/CIKM2023.jpg" alt="ST-MoE presentation at CIKM 2023" loading="lazy"><span class="talk-venue">CIKM 2023 · Birmingham, UK</span><span class="talk-paper">ST-MoE</span></a>
</div>

# 🎓 Education {#education}

<div class="edu-timeline">
  <div class="edu-item">
    <div class="edu-logo"><img src="/images/edu/fudan.png" alt="Fudan University logo"></div>
    <div class="edu-body">
      <div class="edu-head"><span class="edu-school">Fudan University</span><span class="edu-time">2023 – Present</span></div>
      <div class="edu-degree">Ph.D. Candidate, School of Computer Science</div>
      <div class="edu-advisor">Advisor: <a href="https://datascience.fudan.edu.cn/5a/cc/c13398a154316/page.htm">Prof. Weidong Yang</a></div>
    </div>
  </div>
  <div class="edu-item">
    <div class="edu-logo"><img src="/images/edu/ntu.png" alt="Nanyang Technological University logo"></div>
    <div class="edu-body">
      <div class="edu-head"><span class="edu-school">Nanyang Technological University</span><span class="edu-time">2025 – Present</span></div>
      <div class="edu-degree">Joint Ph.D. Student</div>
      <div class="edu-advisor">Advisor: <a href="https://siqiangluo.com/">Prof. Siqiang Luo</a></div>
    </div>
  </div>
  <div class="edu-item">
    <div class="edu-logo"><img src="/images/edu/gzu.png" alt="Guangzhou University logo"></div>
    <div class="edu-body">
      <div class="edu-head"><span class="edu-school">Guangzhou University</span><span class="edu-time">Jun 2023</span></div>
      <div class="edu-degree">M.S.</div>
      <div class="edu-advisor">Advisor: <a href="https://sites.google.com/view/xiaofang-zhou/home">Prof. Xiaofang Zhou</a></div>
    </div>
  </div>
</div>

# 📖 Academic Services {#academic-services}
### Conference PC Member  
- **2026**: ICML, KDD, AAAI, SIGIR, ICLR, MM  
- **2025**: NeurIPS, KDD, WWW, ICML, ICLR  
- **2024**: NeurIPS  

### Invited Journal Reviewer  
- **2026**: DKE, KBS, Neural Networks
- **2025**: TKDE, TEENG  
- **2024**: TKDE, Neural Networks, TCCN  

### External Reviewer  
- **2024**: ICDE, CIKM, DASFAA, ICASSP  
- **2023**: ICDM  

# 🏆 Honors & Awards {#honors-awards}
- CAST Youth Talent Support Project for Doctoral Students (2025)
- Fudan–Tencent Scholarship (2025)  
- Fudan–Huawei Scholarship (2024)  
- First-Class Academic Scholarship, Fudan University (2023)  
- GZU–Jinhang Technology Scholarship (2022)
