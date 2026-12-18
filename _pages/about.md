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

I am a Ph.D. student at the [University of Sydney](https://www.sydney.edu.au/), supervised by [Prof. Chang Xu](https://changxu.xyz/). Before joining USYD, I spent one year at the [City University of Hong Kong](https://www.cityu.edu.hk/) as a Research Assistant under the supervision of [A/Prof. Minjing Dong](https://www.cs.cityu.edu.hk/~minjdong/). I received my Master's degree from [Tianjin University](http://www.tju.edu.cn/english/index.htm), where I was advised by [Prof. Xiaojie Guo](https://sites.google.com/view/xjguo), and my Bachelor's degree from [Central South University](https://en.csu.edu.cn/).

My research focuses on **efficient and generalizable visual perception**, including Multimodal Large Language Models (MLLMs) with an emphasis on fine-grained perception and efficient vision-language-action models, State Space Models (e.g., Mamba) for vision, Vision Foundation Models for training-free open-vocabulary segmentation, and object detection in images and videos.


# 🔥 News
- *2026.12*: &nbsp;🎉 "Vision-RL²" accepted to **ICLR 2027**.
- *2026.11*: &nbsp;🎉 "Q-Zoom" accepted to **T-PAMI**.
- *2026.09*: &nbsp;📄 New preprint "Region-Level Policy Optimization for Fine-grained MLLM Perception" (Vision-RL²) is on [arXiv](https://arxiv.org/abs/2609.19745), with [code](https://github.com/YuHengsss/VisionRL2), [weights](https://huggingface.co/collections/YuhengSSS/visionrl2) and a [project page](https://yuhengsss.github.io/VisionRL2/).
- *2026.04*: &nbsp;📄 New preprint "Q-Zoom: Query-Aware Adaptive Perception for Efficient Multimodal Large Language Models" is on [arXiv](https://arxiv.org/abs/2604.06912).
- *2026.01*: &nbsp;🎉 Two papers accepted to **ICLR 2026**!
- *2026.01*: &nbsp;🎉 Our paper on practical video object detection is accepted by **IJCV 2026**.
- *2025.09*: &nbsp;I started my PhD at the University of Sydney.
- *2025.07*: &nbsp;🎉 Two papers accepted to **ICCV 2025**.
- *2024.09*: &nbsp;🎉 "Multi-Scale VMamba" accepted to **NeurIPS 2024**.

# 📝 Selected Publications

<sup>†</sup> denotes equal contribution.

<div class="pub-item" markdown="1">

<div class="pub-title" markdown="span">[Region-Level Policy Optimization for Fine-grained MLLM Perception](https://arxiv.org/abs/2609.19745)</div>

<div class="pub-authors" markdown="span">**Yuheng Shi**, Xiaohuan Pei, Minjing Dong, Chang Xu</div>

<div class="pub-links" markdown="span">[\[Code\]](https://github.com/YuHengsss/VisionRL2) [![stars](https://img.shields.io/github/stars/YuHengsss/VisionRL2?style=social)](https://github.com/YuHengsss/VisionRL2) [\[Project Page\]](https://yuhengsss.github.io/VisionRL2/) [\[Weights & Data\]](https://huggingface.co/collections/YuhengSSS/visionrl2) [![citations](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FYuHengsss%2FYuHengsss.github.io%2Fgoogle-scholar-stats%2Fcite_KlAtU1dfN6UC.json&label=Citations&style=social&logo=googlescholar)](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=sn2PeEkAAAAJ&citation_for_view=sn2PeEkAAAAJ:KlAtU1dfN6UC)</div>

<div class="pub-venue" markdown="span">International Conference on Learning Representations (ICLR), 2027</div>

</div>

<div class="pub-item" markdown="1">

<div class="pub-title" markdown="span">[Q-Zoom: Query-Aware Adaptive Perception for Efficient Multimodal Large Language Models](https://doi.org/10.1109/TPAMI.2026.3756943)</div>

<div class="pub-authors" markdown="span">**Yuheng Shi**, Xiaohuan Pei, Linfeng Wen, Minjing Dong, Chang Xu</div>

<div class="pub-links" markdown="span">[\[arXiv\]](https://arxiv.org/abs/2604.06912) [\[Code\]](https://github.com/YuHengsss/Q-Zoom) [![stars](https://img.shields.io/github/stars/YuHengsss/Q-Zoom?style=social)](https://github.com/YuHengsss/Q-Zoom) [![citations](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FYuHengsss%2FYuHengsss.github.io%2Fgoogle-scholar-stats%2Fcite_ULOm3_A8WrAC.json&label=Citations&style=social&logo=googlescholar)](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=sn2PeEkAAAAJ&citation_for_view=sn2PeEkAAAAJ:ULOm3_A8WrAC)</div>

<div class="pub-venue" markdown="span">IEEE Transactions on Pattern Analysis and Machine Intelligence (T-PAMI), 2026</div>

</div>

<div class="pub-item" markdown="1">

<div class="pub-title" markdown="span">[Catching the Details: Self-Distilled RoI Predictors for Fine-Grained MLLM Perception](https://arxiv.org/abs/2509.16944)</div>

<div class="pub-authors" markdown="span">**Yuheng Shi**, Xiaohuan Pei, Minjing Dong, Chang Xu</div>

<div class="pub-links" markdown="span">[\[Code\]](https://github.com/YuHengsss/SD-RPN) [![stars](https://img.shields.io/github/stars/YuHengsss/SD-RPN?style=social)](https://github.com/YuHengsss/SD-RPN) [![citations](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FYuHengsss%2FYuHengsss.github.io%2Fgoogle-scholar-stats%2Fcite_roLk4NBRz8UC.json&label=Citations&style=social&logo=googlescholar)](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=sn2PeEkAAAAJ&citation_for_view=sn2PeEkAAAAJ:roLk4NBRz8UC)</div>

<div class="pub-venue" markdown="span">International Conference on Learning Representations (ICLR), 2026</div>

</div>

<div class="pub-item" markdown="1">

<div class="pub-title" markdown="span">[Practical Video Object Detection via Feature Selection and Aggregation](https://arxiv.org/abs/2407.19650)</div>

<div class="pub-authors" markdown="span">**Yuheng Shi**<sup>†</sup>, Tong Zhang<sup>†</sup>, Xiaojie Guo</div>

<div class="pub-links" markdown="span">[\[Code\]](https://github.com/YuHengsss/YOLOV) [![stars](https://img.shields.io/github/stars/YuHengsss/YOLOV?style=social)](https://github.com/YuHengsss/YOLOV) [![citations](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FYuHengsss%2FYuHengsss.github.io%2Fgoogle-scholar-stats%2Fcite_MXK_kJrjxJIC.json&label=Citations&style=social&logo=googlescholar)](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=sn2PeEkAAAAJ&citation_for_view=sn2PeEkAAAAJ:MXK_kJrjxJIC)</div>

<div class="pub-venue" markdown="span">International Journal of Computer Vision (IJCV), 2026</div>

</div>

<div class="pub-item" markdown="1">

<div class="pub-title" markdown="span">[VSSD: Vision Mamba with Non-Causal State Space Duality](https://openaccess.thecvf.com/content/ICCV2025/html/Shi_VSSD_Vision_Mamba_with_Non-Causal_State_Space_Duality_ICCV_2025_paper.html)</div>

<div class="pub-authors" markdown="span">**Yuheng Shi**, Minjing Dong, Mingjia Li, Chang Xu</div>

<div class="pub-links" markdown="span">[\[Code\]](https://github.com/YuHengsss/VSSD) [![stars](https://img.shields.io/github/stars/YuHengsss/VSSD?style=social)](https://github.com/YuHengsss/VSSD) [![citations](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FYuHengsss%2FYuHengsss.github.io%2Fgoogle-scholar-stats%2Fcite_UebtZRa9Y70C.json&label=Citations&style=social&logo=googlescholar)](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=sn2PeEkAAAAJ&citation_for_view=sn2PeEkAAAAJ:UebtZRa9Y70C)</div>

<div class="pub-venue" markdown="span">IEEE/CVF International Conference on Computer Vision (ICCV), 2025</div>

</div>

<div class="pub-item" markdown="1">

<div class="pub-title" markdown="span">[Harnessing Vision Foundation Models for High-Performance, Training-Free Open Vocabulary Segmentation](https://openaccess.thecvf.com/content/ICCV2025/html/Shi_Harnessing_Vision_Foundation_Models_for_High-Performance_Training-Free_Open_Vocabulary_Segmentation_ICCV_2025_paper.html)</div>

<div class="pub-authors" markdown="span">**Yuheng Shi**, Minjing Dong, Chang Xu</div>

<div class="pub-links" markdown="span">[\[Code\]](https://github.com/YuHengsss/Trident) [![stars](https://img.shields.io/github/stars/YuHengsss/Trident?style=social)](https://github.com/YuHengsss/Trident) [![citations](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FYuHengsss%2FYuHengsss.github.io%2Fgoogle-scholar-stats%2Fcite_hqOjcs7Dif8C.json&label=Citations&style=social&logo=googlescholar)](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=sn2PeEkAAAAJ&citation_for_view=sn2PeEkAAAAJ:hqOjcs7Dif8C)</div>

<div class="pub-venue" markdown="span">IEEE/CVF International Conference on Computer Vision (ICCV), 2025</div>

</div>

<div class="pub-item" markdown="1">

<div class="pub-title" markdown="span">[Multi-Scale VMamba: Hierarchy in Hierarchy Visual State Space Model](https://proceedings.neurips.cc/paper_files/paper/2024/hash/2d69e771d9f274f7c624198ea74f5b98-Abstract-Conference.html)</div>

<div class="pub-authors" markdown="span">**Yuheng Shi**, Minjing Dong, Chang Xu</div>

<div class="pub-links" markdown="span">[\[Code\]](https://github.com/YuHengsss/MSVMamba) [![stars](https://img.shields.io/github/stars/YuHengsss/MSVMamba?style=social)](https://github.com/YuHengsss/MSVMamba) [![citations](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FYuHengsss%2FYuHengsss.github.io%2Fgoogle-scholar-stats%2Fcite_zYLM7Y9cAGgC.json&label=Citations&style=social&logo=googlescholar)](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=sn2PeEkAAAAJ&citation_for_view=sn2PeEkAAAAJ:zYLM7Y9cAGgC)</div>

<div class="pub-venue" markdown="span">Conference on Neural Information Processing Systems (NeurIPS), 2024</div>

</div>

<div class="pub-item" markdown="1">

<div class="pub-title" markdown="span">[YOLOV: Making Still Image Object Detectors Great at Video Object Detection](https://ojs.aaai.org/index.php/AAAI/article/view/25320)</div>

<div class="pub-authors" markdown="span">**Yuheng Shi**, Naiyan Wang, Xiaojie Guo</div>

<div class="pub-links" markdown="span">[\[Code\]](https://github.com/YuHengsss/YOLOV) [![stars](https://img.shields.io/github/stars/YuHengsss/YOLOV?style=social)](https://github.com/YuHengsss/YOLOV) [![citations](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FYuHengsss%2FYuHengsss.github.io%2Fgoogle-scholar-stats%2Fcite_Tyk-4Ss8FVUC.json&label=Citations&style=social&logo=googlescholar)](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=sn2PeEkAAAAJ&citation_for_view=sn2PeEkAAAAJ:Tyk-4Ss8FVUC)</div>

<div class="pub-venue" markdown="span">AAAI Conference on Artificial Intelligence (AAAI), 2023</div>

</div>

<div class="pub-item" markdown="1">

<div class="pub-title" markdown="span">[CaRe: Critical Parameter Rectification for Efficient Visual Modeling](https://doi.org/10.1007/978-3-032-37196-6_36)</div>

<div class="pub-authors" markdown="span">Mingjia Li, Hongkun Xiong, **Yuheng Shi**, Hengxing Liu, Xiaojie Guo</div>

<div class="pub-links" markdown="span">[![citations](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FYuHengsss%2FYuHengsss.github.io%2Fgoogle-scholar-stats%2Fcite_YOwf2qJgpHMC.json&label=Citations&style=social&logo=googlescholar)](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=sn2PeEkAAAAJ&citation_for_view=sn2PeEkAAAAJ:YOwf2qJgpHMC)</div>

<div class="pub-venue" markdown="span">European Conference on Computer Vision (ECCV), 2026</div>

</div>

<div class="pub-item" markdown="1">

<div class="pub-title" markdown="span">[Action-aware Dynamic Pruning for Efficient Vision-Language-Action Manipulation](https://arxiv.org/abs/2509.22093)</div>

<div class="pub-authors" markdown="span">Xiaohuan Pei, Yuxing Chen, **Yuheng Shi**, Siyu Xu, Yunke Wang, Chang Xu</div>

<div class="pub-links" markdown="span">[![citations](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FYuHengsss%2FYuHengsss.github.io%2Fgoogle-scholar-stats%2Fcite_Se3iqnhoufwC.json&label=Citations&style=social&logo=googlescholar)](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=sn2PeEkAAAAJ&citation_for_view=sn2PeEkAAAAJ:Se3iqnhoufwC)</div>

<div class="pub-venue" markdown="span">International Conference on Learning Representations (ICLR), 2026</div>

</div>

# 📄 Preprints

<div class="pub-item" markdown="1">

<div class="pub-title" markdown="span">[TSTTC: A Large-Scale Dataset for Time-to-Contact Estimation in Driving Scenarios](https://arxiv.org/abs/2309.01539)</div>

<div class="pub-authors" markdown="span">**Yuheng Shi**, Zehao Huang, Yan Yan, Naiyan Wang, Xiaojie Guo</div>

<div class="pub-links" markdown="span">[\[Code\]](https://github.com/tusen-ai/TSTTC) [![citations](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FYuHengsss%2FYuHengsss.github.io%2Fgoogle-scholar-stats%2Fcite_Y0pCki6q_DkC.json&label=Citations&style=social&logo=googlescholar)](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=sn2PeEkAAAAJ&citation_for_view=sn2PeEkAAAAJ:Y0pCki6q_DkC)</div>

<div class="pub-venue" markdown="span">arXiv:2309.01539, 2023</div>

</div>

<div class="pub-item" markdown="1">

<div class="pub-title" markdown="span">[Auriga Technical Report: A Task-Agnostic Agent Harness for Zero-Shot Embodied Manipulation](https://arxiv.org/abs/2611.01112)</div>

<div class="pub-authors" markdown="span">Chengcheng Wang, **Yuheng Shi**, Siyu Xu, Yutong Wang, Jinjing Zhao, Chenghao Xia, Jinqi Liao, Jiankun Peng, Ligong Bi, Yuechuan Ma, Jiaqi Liu, Wenbo Wang, Zijian Wang, Yuemin Wu, Minjing Dong, Xiu Su, Tao Huang, Jianyuan Guo, Chengbin Du, Yunke Wang, Chang Xu</div>

<div class="pub-links" markdown="span">[\[Code\]](https://github.com/lose4578/Auriga) [![stars](https://img.shields.io/github/stars/lose4578/Auriga?style=social)](https://github.com/lose4578/Auriga) [\[Project Page\]](https://auriga.stelledge.com/) [![citations](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FYuHengsss%2FYuHengsss.github.io%2Fgoogle-scholar-stats%2Fcite_4TOpqqG69KYC.json&label=Citations&style=social&logo=googlescholar)](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=sn2PeEkAAAAJ&citation_for_view=sn2PeEkAAAAJ:4TOpqqG69KYC)</div>

<div class="pub-venue" markdown="span">arXiv:2611.01112, 2026</div>

</div>

# 🎖 Honors and Awards
- *2025*, Faculty of Engineering Research Support Scholarship, University of Sydney.
- *2023*, 2nd Place, ICCV 2023 VCL Challenge: Robust Raw Object Detection.
- *2021*, Outstanding Graduate, Central South University.
- *2018 – 2020*, Second Class Scholarship, Central South University.

# 📖 Educations
- *2025.09 – Now*, Ph.D. in Computer Science, University of Sydney. Supervisor: Prof. Chang Xu.
- *2021.09 – 2024.06*, M.Sc. in Computer Science and Technology, Tianjin University. Supervisor: Prof. Xiaojie Guo.
- *2017.09 – 2021.06*, B.Eng. in Intelligence Science and Technology, Central South University.

# 💼 Work Experience
- *2024 – 2025*, Research Assistant, City University of Hong Kong. Supervised by A/Prof. Minjing Dong and Prof. Chang Xu.
- *2022 – 2023*, Research Intern, TuSimple. Supervised by Dr. Naiyan Wang and Zehao Huang.

# 🛎 Academic Services
- **Conference Reviewer**: NeurIPS, ICLR, ICML, ICCV, ECCV, AAAI.
- **Journal Reviewer**: T-PAMI, TMLR, TMM, Neurocomputing.
