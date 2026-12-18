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

[//]: # (**Welcome to my homepage**! I am a third-year Ph.D. candidate in the Machine Learning Group of the Department of Computer Science at Technische Universität Berlin, Germany, supervised by [**Prof. Klaus-Robert Müller**]&#40;https://web.ml.tu-berlin.de/author/prof.-dr.-klaus-robert-muller/&#41; and [**Prof. Jürgen Kurths**]&#40;https://www.pik-potsdam.de/members/kurths/homepage&#41;. )

[//]: # ()
[//]: # (In parallel, I am a doctoral researcher at the Potsdam Institute for Climate Impact Research &#40;PIK&#41;, working on the project “Explainable AI for Dynamic Stability Assessment” under the guidance of [**Dr. Frank Hellmann**]&#40;https://www.pik-potsdam.de/members/hellmann&#41;.)

[//]: # ()
[//]: # (My research is situated at the intersection of artificial intelligence, graph theory, and data mining, with a particular emphasis on graph-structured data. Current topics include:)

[//]: # (- Graph Representation Learning &#40;GRL&#41; problems, such as node classification, link prediction, and graph classification.)

[//]: # ()
[//]: # (- Generative models for graphs, e.g., diffusion models for GRL.)

[//]: # (- AI for scientific problems, including the dynamic stability prediction in complex networks, and the pattern mining of extreme climate events.)

[//]: # ()
[//]: # (Please feel free to contact me if you are interested in any collaboration.)

Welcome to my homepage! I am a postdoctoral researcher in the Machine Learning Group at Technische Universität Berlin (TU Berlin) and at the Potsdam Institute for Climate Impact Research (PIK), Germany. At PIK, I work under the guidance of [Dr. Frank Hellmann](https://www.pik-potsdam.de/members/hellmann).

I received my Ph.D. from TU Berlin in 2026 with highest distinction (*summa cum laude*). My doctoral research was conducted in the Machine Learning Group at the Department of Computer Science under the supervision of [Prof. Klaus-Robert Müller](https://web.ml.tu-berlin.de/author/prof.-dr.-klaus-robert-muller/) and [Prof. Jürgen Kurths](https://www.pik-potsdam.de/members/kurths/homepage).

My research focuses on graph machine learning and machine learning for climate science. Current topics include:
- Graph Representation Learning: theoretical and methodological aspects of node classification, link prediction, and graph classification.
- Machine Learning for Climate Science: using machine learning to better understand and anticipate changes in climate extremes under global warming, and to assess their impacts, with a particular focus on extreme heat events.
Please feel free to contact me if you are interested in potential research collaborations.

# 🔥 News
- *12.2026*: &nbsp;🎉🎉 Our paper [**WaveGSSM**](https://arxiv.org/abs/2610.06540) on spatio-temporal graph learning has been accepted to **ICLR 2027**!
- *10.2026*: &nbsp;🎓 I successfully defended my doctoral dissertation at Technische Universität Berlin, receiving **summa cum laude (highest distinction)**!
- *05.2026*: &nbsp;🎉🎉 One paper on landscapes learning for synchronization networks was accepted to **ICML 2026**! 
- *04.2026*: &nbsp;🎉🎉 One paper on robust graph learning for fake news detection was accepted to **IEEE TKDE**! 
- *10.2025*: &nbsp;🎉🎉 One paper on AI for power grids was accepted to **IEEE TKDE**! 
- *05.2025*: &nbsp;🎉🎉 One paper on graph representation learning was accepted to **ICML 2025**! 
- *04.2025*: &nbsp; I have officially joined the ‘Explainable AI for Dynamic Stability Assessment’ project at PIK!
- *05.2024*: &nbsp;🎉🎉 One paper on graph-based fake news detection was accepted to **KDD 2024**!


# 📝 Selected Publications
<small><sup style="font-size: 0.9em; font-weight: 700;">*</sup> Corresponding author.</small>

<div class="paper-box paper-box--wide-figure">
  <div class="paper-box-image">
    <a href="images/ICLR2027.png">
      <span class="badge">ICLR 2027</span>
      <img src="images/ICLR2027.png" alt="WaveGSSM architecture showing how pattern and motion states evolve together">
    </a>
  </div>
  <div class="paper-box-text" markdown="1">

**WaveGSSM: Graph Wave State Space Models for Propagating Spatio-Temporal Patterns**

**Junyou Zhu**, Fenying Cai, Ping Xiong, Christian Nauck, Langzhou He, Chao Gao, Jürgen Kurths, Frank&nbsp;Hellmann

*Accepted at the 15th International Conference on Learning Representations.* (**ICLR 2027**)

[Paper](https://arxiv.org/pdf/2610.06540) · [arXiv](https://arxiv.org/abs/2610.06540)

  </div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='images/ICML2026.png' alt="sym" width="100%" height="100%"></div></div>
<div class='paper-box-text' markdown="1">

[//]: # ([Deep Residual Learning for Image Recognition]&#40;https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf&#41;)
**Learning Dynamic Stability Landscapes in Synchronization Networks**

Christian Nauck, **Junyou Zhu**<sup style="font-size: 0.9em; font-weight: 700;">*</sup>, Michael Lindner, Frank Hellmann

*In Proceedings of the 43rd International Conference on Machine Learning.* (**ICML 2026**) 

[//]: # (*&#40;ICML 2025, CCF-A, Poster Paper&#41;*)

[Paper Link](https://arxiv.org/pdf/2605.23708)

[//]: # ([**Project**]&#40;https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC&#41; <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>)

[//]: # (- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. )
</div>
</div>


[//]: # (<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE TKDE</div><img src='images/IEEE_TKDE2026_fake_news.png' alt="sym" width="100%" height="100%"></div></div>)

[//]: # (<div class='paper-box-text' markdown="1">)

[//]: # ()
[//]: # ([//]: # &#40;[Deep Residual Learning for Image Recognition]&#40;https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf&#41;&#41;)
[//]: # (**Noise-Filtering Enhanced Graph Transformer for Robust Fake News Detection**)

[//]: # ()
[//]: # (**Junyou Zhu**, Chao Gao, Ze Yin, Xianghua Li, Zhen Wang, Jürgen Kurths)

[//]: # ()
[//]: # (*IEEE Transactions on Knowledge and Data Engineering &#40;2026&#41;: early access*. &#40;**IEEE TKDE**&#41;)

[//]: # ()
[//]: # ([Paper Link]&#40;https://ieeexplore.ieee.org/document/11455959&#41;)

[//]: # ()
[//]: # (</div>)

[//]: # (</div>)

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE TKDE</div><img src='images/IEEE_TKDE_grid.png' alt="sym" width="100%" height="100%"></div></div>
<div class='paper-box-text' markdown="1">

[//]: # ([Deep Residual Learning for Image Recognition]&#40;https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf&#41;)
**Network Measure-Enriched GNNs: A New Framework for Power Grid Stability Prediction**

**Junyou Zhu**, Christian Nauck, Michael Lindner, Langzhou He, Philip S Yu, Klaus-Robert Müller, Jürgen Kurths, Frank Hellmann

*IEEE Transactions on Knowledge and Data Engineering 38.1 (2025): 518-531*. (**IEEE TKDE**)

[//]: # (*&#40;ICML 2025, CCF-A, Poster Paper&#41;*)

[Paper Link](https://ieeexplore.ieee.org/abstract/document/11214469)

[//]: # ([**Project**]&#40;https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC&#41; <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>)

[//]: # (- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. )
</div>
</div>
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2025</div><img src='images/ICML2025.png' alt="sym" width="100%" height="100%"></div></div>
<div class='paper-box-text' markdown="1">

[//]: # ([Deep Residual Learning for Image Recognition]&#40;https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf&#41;)
**SDMG: Smoothing Your Diffusion Models for Powerful Graph Representation Learning**

**Junyou Zhu**, Langzhou He, Chao Gao, Zhen Su, Philip S. Yu, Jürgen Kurths, Frank Hellmann

*In Proceedings of the 42nd International Conference on Machine Learning.* (**ICML 2025**) 

[//]: # (*&#40;ICML 2025, CCF-A, Poster Paper&#41;*)

[Paper Link](https://proceedings.mlr.press/v267/zhu25g.html)

[//]: # ([**Project**]&#40;https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC&#41; <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>)

[//]: # (- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. )
</div>
</div>
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">KDD 2024</div><img src='images/KDD2024.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Propagation Structure-Aware Graph Transformer for Robust and Interpretable Fake News Detection** 

**Junyou Zhu**, Chao Gao, Ze Yin, Xianghua Li, Jürgen Kurths

*In Proceedings of the 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining.* (**KDD 2024**) 

[//]: # (*&#40;KDD 2024, CCF-A, Oral Paper&#41;*)

[Paper Link](https://dl.acm.org/doi/abs/10.1145/3637528.3672024)
</div>
</div>

[//]: # (<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE TCYB</div><img src='images/IEEE TCYB.png' alt="sym" width="100%"></div></div>)

[//]: # (<div class='paper-box-text' markdown="1">)

[//]: # ()
[//]: # (**A Novel Representation Learning For Dynamic Graphs Based On Graph Convolutional Networks**)

[//]: # ()
[//]: # (Chao Gao, **Junyou Zhu**, Fan Zhang, Zhen Wang, Xuelong Li)

[//]: # ()
[//]: # (*IEEE Transactions on Cybernetics 53.6 &#40;2023&#41;: 3599-3612.* &#40;**IEEE TCYB**&#41; )

[//]: # ()
[//]: # ([//]: # &#40;*&#40;IF: 9.4, JCR Q1, CCF-B&#41;*&#41;)
[//]: # ()
[//]: # ([Paper Link]&#40;https://ieeexplore.ieee.org/abstract/document/9743367&#41;)

[//]: # (</div>)

[//]: # (</div>)
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE TNSE</div><img src='images/IEEE TNSE.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Community Detection in Graph: An Embedding Method**

**Junyou Zhu**, Chunyu Wang, Chao Gao, Fan Zhang, Zhen Wang, Xuelong Li

*IEEE Transactions on Network Science and Engineering 9.2 (2022): 689-702.* (**IEEE TNSE**)

[//]: # (*&#40;IF: 6.7, JCR Q1&#41;*)

[Paper Link](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9626627)
</div>
</div>
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NJP</div><img src='images/NJP.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Unsupervised Community Detection In Attributed Networks Based On Mutual Information Maximization**

**Junyou Zhu**, Xianghua Li, Chao Gao, Zhen Wang, Jürgen Kurths

*New Journal of Physics 23.11 (2021): 113016.* (**NJP**)

[//]: # (*&#40;IF: 2.8, JCR Q2&#41;*)

[Paper Link](https://iopscience.iop.org/article/10.1088/1367-2630/ac2fbd/pdf)
</div>
</div>

[//]: # (<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE TKDE</div><img src='images/IEEE TKDE_Community.png' alt="sym" width="100%"></div></div>)

[//]: # (<div class='paper-box-text' markdown="1">)

[//]: # ()
[//]: # (**Evolutionary Markov Dynamics For Network Community Detection**)

[//]: # ()
[//]: # (Zhen Wang, Chunyu Wang, Xianghua Li, Chao Gao, Xuelong Li, **Junyou Zhu**)

[//]: # ()
[//]: # (*IEEE Transactions on Knowledge and Data Engineering 34.3 &#40;2022&#41;: 1206-1220*. &#40;**IEEE TKDE**&#41;)

[//]: # ()
[//]: # ([//]: # &#40;*&#40;IF: 8.9, JCR Q1, CCF-A&#41;*&#41;)
[//]: # ()
[//]: # ([Paper Link]&#40;https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9099469&#41;)

[//]: # (</div>)

[//]: # (</div>)
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IJCNN 2021</div><img src='images/IJCNN 2021.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Unsupervised Dynamic Network Embedding Using Global Information**

**Junyou Zhu**, Zheng Luo, Fan Zhang, Haiqiang Wang, Jiaxin Wang, Chao Gao

*In 2021 International Joint Conference on Neural Networks.* (**IJCNN 2021**) 

[//]: # (*&#40;IF: 6.0, JCR Q2, CCF-C&#41;*)

[//]: # (*&#40;IJCNN 2021, CCF-C, Oral Paper&#41;*)

[Paper Link](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9533668)
</div>
</div>

[//]: # (- [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet]&#40;https://github.com&#41;, A, B, C, **CVPR 2020**)

[//]: # (# 🚀 Projects)

[//]: # (- *01.2025-12.2027*,   Explainable AI for Dynamic Stability Assessment.)

# 👔 Work Experience
<div class='project-logo-box'><div class='project-box-image'><div><div class="badge"></div><img src='images/PIK_logo.png' alt="sym" width="100%"></div></div>
<div class='project-box-text' markdown="1">
*04.2025 - 12.2027*, Researcher at Department of Complexity Science, Potsdam Institute for Climate Impact Research.

14473 Potsdam, Germany
</div>
</div>
<div class='project-logo-box'><div class='project-box-image'><div><div class="badge"></div><img src='images/PIK_logo.png' alt="sym" width="100%"></div></div>
<div class='project-box-text' markdown="1">
*03.2023 - 03.2025*, Guest Researcher at Department of Complexity Science, Potsdam Institute for Climate Impact Research.

14473 Potsdam, Germany
</div>
</div>

[//]: # (- *04.2025 - 12.2027*, Research Project Member at Department of Complexity Science, Potsdam Institute for Climate Impact Research, 14473 Potsdam, Germany. )

[//]: # (- *03.2023 - 03.2025*, Guest Researcher at Department of Complexity Science, Potsdam Institute for Climate Impact Research, 14473 Potsdam, Germany.)


# 🔍 Reviewer Service
- IEEE Transactions on Knowledge and Data Engineering (IEEE TKDE)
- IEEE Transactions on Neural Networks and Learning Systems (IEEE TNNLS)
- IEEE Transactions on Network Science and Engineering (IEEE TNSE)
- IEEE Transactions on Emerging Topics in Computing (IEEE TETC)
- CAAI Transactions on Intelligence Technology (CAAI TIT)
- ICLR 2026
- ICML 2026; ICML 2025
- NeurIPS 2024
- KDD 2024

{% include visitor-map.html %}
