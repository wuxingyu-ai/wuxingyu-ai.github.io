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


Dr. Xingyu Wu is an Assistant Professor in the [Department of Data Science and Artificial Intelligence](https://www.polyu.edu.hk/dsai/), [The Hong Kong Polytechnic University (PolyU)](https://www.polyu.edu.hk/), Hong Kong SAR, China. He previously served as a Postdoctoral Fellow in the same department. Before joining PolyU, he received the Bachelor degree from the [School of Computer Science and Engineering](https://www.scse.uestc.edu.cn/), [University of Electronic Science and Technology of China (UESTC)](https://www.uestc.edu.cn/), Chengdu, China, in 2018, and PhD degree from [School of Computer Science and Technology](https://cs.ustc.edu.cn/main.htm), [University of Science and Technology of China (USTC)](https://www.ustc.edu.cn/), Hefei, China, in 2023. Dr. Wu is currently affiliated with the [MIND Lab@PolyU](https://www.mindlab-ai.com/), which is dedicated to advancing the frontiers of nature-inspired artificial intelligence research. He is fortunate to be advised by Prof. [Kay Chen Tan](https://www.polyu.edu.hk/dsai/people/academic-staff/tankaychen/) in MIND Lab. His research interests encompass a wide range of areas, focusing on automated machine learning, causality-based machine learning, and large foundation model reuse.

Dr. Wu has actively published in prestigious conferences and journals in machine learning, such as TPAMI, TNNLS, TEVC, TCYB, CIM, ICML, ACL, AAAI, IJCAI, ICLR, and NeurIPS. Currently, he serves as Vice Chair of IEEE Computational Intelligence Society (CIS) [Task Force on LLMs and Computational Intelligence for General-Purpose Artificial Intelligence Systems](https://cis.taskforce.ieee.org/gpais/), and the Associate Editors for [Pattern Recognition](https://www.sciencedirect.com/journal/pattern-recognition). He also serves as the reviewer for 40+ prestigious journals and 20+ top conferences. 

For anything about the research, resources, and other related matters, please feel free to contact him via **WeChat (wuxingyu-uestc)** or Email ([xingy.wu@polyu.edu.hk](xingy.wu@polyu.edu.hk)). Additionally, we welcome you to follow MIND Lab's official WeChat account for the latest research updates, recruitment information, and more: **MINDLAB POLYU**.

<p>
  <a href="{{ '/assets/CV_Xingyu_Wu.pdf' | relative_url }}"
     download="CV_Xingyu_Wu.pdf"
     style="display: inline-block; padding: 8px 16px;
            background: #007acc; color: #fff;
            border-radius: 5px; text-decoration: none;">
    📄 Download CV
  </a>
</p>

# 🔥 Recruitment
We are actively looking for self-motivated **PhD Students, Postdoctoral Researchers, and Research Assistants** to work and have fun together on multiple research projects. Drop me an email (xingy.wu@polyu.edu.hk) with your complete CV if you are interested. Candidates with strong programming and mathematics backgrounds are preferred. **Visiting Students/Researchers** (onsite/remote) are also welcome!


# 📖 Educations

- *2014.09 - 2018.06*, University of Electronic Science and Technology of China, Bachelor
  - Computer Science and Technology, School of Computer Science and Engineering
- *2018.09 - 2023.06*, University of Science and Technology of China, Ph.D.
  - Computer Science and Technology, School of Computer Science and Technology
- *2023.08 - 2025.12*, The Hong Kong Polytechnic University, Postdoctoral Research Fellow.
  - Department of Data Science and Artificial Intelligence, Faculty of Computer and Mathematical Sciences

# 💻 Research

- **Large Language Model Reuse**: LLM Router, LLM Merging, LLM Reassembly, LLM Self-Evolution
- **Automated Machine Learning**: Automated Feature Selection, Automated Algorithm Selection, Hyperparameter Optimization, Automated Algorithm Design
- **Causality-based Machine Learning**: Markov Boundary Learning, Causality-based AutoML, Causality-based Real-world Application


<!-- # 🔥 News
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->

# 📝 Publications 
1. **Xingyu Wu**, Haiyun Qiu, Kay Chen Tan. Knowledge-Capability Co-Evolution for Industrial Agents. Science China Information Sciences, vol X (x), pp. xxxx-xxxx, 2027.
2. Ruoxin Peng, Haiyun Qiu, **Xingyu Wu** *, Xun Zhou, Ping Guo, Liang Feng, Kay Chen Tan. HeteroWeave: Variable-Cardinality Block Composition in Pretrained Model Reassembly, The 15th International Conference on Learning Representations, April 26 - 30, 2027, San Francisco, USA.
3. Zhiyao Zhang, Yichen Li, **Xingyu Wu** *, Liang Feng, Kay Chen Tan. Online Automated Algorithm Design with Large Language models, The 15th International Conference on Learning Representations, April 26 - 30, 2027, San Francisco, USA.
4. Jian Yao, Songheng Li, Heng Cao, Hao Wang, Zhiyao Zhang, **Xingyu Wu** *, Kay Chen Tan. Task Vectors in the Loop: Online Geometric Coordination for Multi-Task RL for LLM, The 15th International Conference on Learning Representations, April 26 - 30, 2027, San Francisco, USA.
5. Yuhan Wang, Chaoda Peng, **Xingyu Wu** *, Shenghao Wu *, Zhi-Hui Zhan. How to Guide LLM Generation: Dual-Surrogate Guided Search for Automated Heuristic Design, The 41st AAAI Conference on Artificial Intelligence, February 16 - 23, 2027, Montréal, Canada.
6. Yihan Ye, Jian Yao, **Xingyu Wu**, Kay Chen Tan. TabPFN as an In-Context Surrogate for Evolutionary Optimization: When and Where It Helps. IEEE Computational Intelligence Letters, vol X (x), pp. xxxx-xxxx, 2027.
7. Jian Yao, Zhiyao Zhang, Yichen Li, **Xingyu Wu** *, Kay Chen Tan *. Algorithm Modelization: Transforming Optimization Algorithms into Evolvable Intelligence. IEEE Computational Intelligence Magazine, vol X (x), pp. xxxx-xxxx, 2027.
8. Zhaolong Ling, Bowen Liu, **Xingyu Wu** *, Xinran Wu, Peng Zhou, Debo Cheng, Yanming Chen, Kui Yu. A Meta-Feature Benchmark Dataset for Causal Discovery Algorithm Selection. Automated Software Engineering, vol 34 (8), pp. 1-21, 2027.
9. **Xingyu Wu**, Kui Yu, Jibin Wu, Kay Chen Tan. Reassessing the Role of LLMs in Causal Discovery: Critical Analysis, Benchmark Evaluation, and Exploratory Framework. Pattern Recognition, vol 182 (2), art 114825, 2027.
10. Zhiyao Zhang, **Xingyu Wu** *, Kay Chen Tan. Evolution of Surrogates: Towards Autonomous Surrogate Discovery via Multi-Space Co-Evolution. The 2026 International Conference on Machine Intelligence and Nature-inspireD Computing (MIND'26, Poster), November 13 - 15, 2026, Chongqing, China. (**Best Poster Award**)
11. Jiangeng Chang, **Xingyu Wu** *, Kay Chen Tan, Mengling Feng. A Systematic Survey of Large Language Model Routing. The 2026 Conference on Empirical Methods in Natural Language Processing (EMNLP'26), October 24 - 29, 2026, Budapest, Hungary.
12. Zhaolong Ling, Dongliang Liang, Xinyan Liang, **Xingyu Wu** *, Peng Zhou, Kui Yu, Xindong Wu. Multi-view Causal Feature Selection. IEEE Transactions on Pattern Analysis and Machine Intelligence, vol 48 (10), pp. 13236-13251, 2026.
13. Yu Zhou, **Xingyu Wu** *, Jibin Wu, Liang Feng, Kay Chen Tan. CausalBN-Bench: A Comprehensive Benchmark for Causal Learning Capability of LLMs. IEEE Transactions on Artificial Intelligence, vol 7 (11), pp. 5892-5907, 2026.
14. Yan Zhong, **Xingyu Wu**, Xinping Zhao, Li Zhang, Xinyuan Song, Lei Shi, Bingbing Jiang. Semi-supervised multi-label feature selection with consistent sparse graph learning. Neural Networks, vol 204 (12), art 109265, 2026.
15. Sheng-hao Wu, **Xingyu Wu** *, Kay Chen Tan, Zhi-hui Zhan. SAFAS: Simulated Algorithm Feature-enhanced Automated Algorithm Selection for Black-Box Optimization. The 19th International Conference on Parallel Problem Solving From Nature (PPSN'26), August 29 - September 2, 2026, Trento, Italy.
16. **Xingyu Wu**, Yu Zhou, Kay Chen Tan. Building LLMs Like LEGO: Two-dimensional Architecture Reassembly of Large Language Models. The 64th Annual Meeting of the Association for Computational Linguistics (ACL'26, Main Conference), July 2 - 7, 2026, San Diego, California, United States.
17. Hengyi Sim, Junjia Liu, Donatien Delehelle, **Xingyu Wu**, Darwin Caldwell, Fei Chen. Learning Robot Dynamic Cloth Manipulation Based on Differentiable Dynamics Optimization and Motion Transfer. IEEE Transactions on Emerging Topics in Computational Intelligence, vol 10 (2), pp. 1641-1653, 2026.
18. Yu Zhou, **Xingyu Wu** *, Jibin Wu, Liang Feng, Kay Chen Tan *. HM3: Hierarchical Multi-Objective Model Merging for Pretrained Models. The 39th Annual Conference on Neural Information Processing Systems (NeurIPS'25, Spotlight), December 2 - 7, 2025, California, United States.
19. Jian Yao, Ran Cheng, **Xingyu Wu**, Jibin Wu, Kay Chen Tan. Diversity-Aware Policy Optimization for Large Language Model Reasoning. The 39th Annual Conference on Neural Information Processing Systems (NeurIPS'25, Spotlight), December 2 - 7, 2025, California, United States.
20. Haiyun Qiu, **Xingyu Wu** *, Ran Cheng, Kay Chen Tan. DB-Merging: Distribution-Aware Model Merging for Multi-Task Inference. The 2025 International Conference on Machine Intelligence and Nature-inspireD Computing (MIND'25, Poster), October 31 - November 2, 2025, Xiamen, China.
21. **Xingyu Wu**, Yinglan Feng, Jibin Wu. LLM-driven Evolutionary Algorithm Selection: Bidirectional Framework and Sampling Paradigm. The 2025 International Conference on Machine Intelligence and Nature-inspireD Computing (MIND'25, Oral), October 31 - November 2, 2025, Xiamen, China. (**Best Paper Award**)
22. Beichen Huang, **Xingyu Wu** *, Yu Zhou, Jibin Wu, Liang Feng, Ran Cheng, Kay Chen Tan. Evaluation of Large Language Models as Solution Generators in Complex Optimization. IEEE Computational Intelligence Magazine, vol. 20 (4), pp. 56 - 70, 2025.
23. **Xingyu Wu**, Jibin Wu, Yu Zhou, Liang Feng, Kay Chen Tan. Towards Robustness and Explainability of Automatic Algorithm Selection. The 42rd International Conference on Machine Learning (ICML'25, Spotlight), July 13-19, 2025, Vancouver, Canada.
24. Zhaolong Ling, Mengxiang Guo, **Xingyu Wu** *, Debo Cheng, Peng Zhou, Tianci Li, Zhangling Duan. Gradient-based Causal Feature Selection. The 34th International Joint Conference on Artificial Intelligence (IJCAI'25, Oral), August 16-22, 2025, Montreal, Canada.
25. Zhaolong Ling, Honghui Peng, Yiwen Zhang, Debo Cheng, **Xingyu Wu**, Peng Zhou, Kui Yu. Hybrid Local Causal Discovery. The 34th International Joint Conference on Artificial Intelligence (IJCAI'25), August 16-22, 2025, Montreal, Canada.
26. Sheng-Hao Wu, Yuxiao Huang, **Xingyu Wu**, Liang Feng, Zhi-Hui Zhan, Kay Chen Tan. Learning to Transfer for Evolutionary Multitasking. IEEE Transactions on Cybernetics, vol. 55 (7), pp. 3342 - 3355, 2025.
27. Li Zhang, Dong Li, Yan Zhong, Jiaying Zhu, Rujing Wang, **Xingyu Wu** *, Xue Wang *, Liu Liu *. Rethinking Image Forgery Detection and Localization via Regression Perspective. IEEE Transactions on Emerging Topics in Computational Intelligence, vol 9 (5), pp. 3488 - 3500, 2025.
28. Zhaolong Ling, Mengxiang Guo, Jingxuan Wu, Yiwen Zhang, Peng Zhou, **Xingyu Wu**, Kui Yu, Xindong Wu. Label-aware Causal Feature Selection. IEEE Transactions on Knowledge and Data Engineering, vol 37 (3), pp. 1268-1281, 2025.
29. Xun Zhou, **Xingyu Wu** *, Liang Feng *, Zhichao Lu, Kay Chen Tan. Design Principle Transfer in Neural Architecture Search via Large Language Models. The 39th AAAI Conference on Artificial Intelligence (AAAI'25, Oral), February 25 - March 4, 2025, Philadelphia, Pennsylvania, USA.
30. Bingbing Jiang, Chenglong Zhang, Xinyan Liang, Peng Zhou, Jie Yang, **Xingyu Wu**, Junyi Guan, Weiping Ding, Weiguo Sheng. Collaborative Similarity Fusion and Consistency Recovery for Incomplete Multi-view Clustering. The 39th AAAI Conference on Artificial Intelligence (AAAI'25), February 25 - March 4, 2025, Philadelphia, Pennsylvania, USA.
31. Zhaolong Ling, Jiale Yu, Yiwen Zhang, Debo Cheng, Peng Zhou, **Xingyu Wu**, Bingbing Jiang, Kui Yu. Local Causal Discovery without Causal Sufficiency. The 39th AAAI Conference on Artificial Intelligence (AAAI'25), February 25 - March 4, 2025, Philadelphia, Pennsylvania, USA.
32. Yuxiao Huang, Wenjie Zhang, Liang Feng, **Xingyu Wu**, Kay Chen Tan. How multimodal integration boost the performance of llm for optimization: Case study on capacitated vehicle routing problems, The 2025 IEEE Symposium for Multidisciplinary Computational Intelligence Incubators (MCII'25), 17 - 20 March, 2025, Trondheim, Norway.
33. Zhangling Duan, Tianci Li, Zhaolong Ling, **Xingyu Wu**, Jingye Yang, Zhaohong Jia. Fair Streaming Feature Selection. Neurocomputing, vol 624 (4), pp. 129394, 2025.
34. **Xingyu Wu**, Sheng-hao Wu, Jibin Wu, Liang Feng, Kay Chen Tan. Evolutionary Computation in the Era of Large Language Model: Survey and Roadmap. IEEE Transactions on Evolutionary Computation, vol 29 (2), pp. 534-554, 2025. ([Repository](https://github.com/wuxingyu-ai/LLM4EC)) (**ESI Highly Cited Paper**)
35. Zhaolong Ling, Bo Li, Yiwen Zhang, Peng Zhou, **Xingyu Wu**, Kui Yu, Xindong Wu. Causal Discovery Using Weight-Based Conditional Independence Test. ACM Transactions on Knowledge Discovery from Data, vol 19 (1), pp. 1-24, 2024.
36. Chenglong Zhang, Xinyan Liang, Peng Zhou, Zhaolong Ling, Yingwei Zhang, **Xingyu Wu**, Weiguo Sheng, Bingbing Jiang. Scalable Multi-view Unsupervised Feature Selection with Structure Learning and Fusion. The 32nd ACM International Conference on Multimedia (MM'24), 28 October - 1 November, 2024, Melbourne, Australia.
37. Li Zhang, Zean Han, Yan Zhong, Qiaojun Yu, **Xingyu Wu**, Xue Wang, Rujing Wang. VoCAPTER: Voting-based Pose Tracking for Category-level Articulated Object via Inter-frame Priors. The 32nd ACM International Conference on Multimedia (MM'24), 28 October - 1 November, 2024, Melbourne, Australia.
38. Yan Zhong, **Xingyu Wu**, Li Zhang, Chenxi Yang, Tingting Jiang. Causal-IQA: Towards the Generalization of Image Quality Assessment Based on Causal Inference. The 41st International Conference on Machine Learning (ICML'24), July 21-27, 2024, Vienna, Austria.
39. **Xingyu Wu**, Yan Zhong, Jibin Wu, Bingbing Jiang, Kay Chen Tan. Large Language Model-Enhanced Algorithm Selection: Towards Comprehensive Algorithm Representation. The 33rd International Joint Conference on Artificial Intelligence (IJCAI'24, Oral), August 3-9, 2024, Jeju, South Korea.
40. Chenglong Zhang, Yang Fang, Xinyan Liang, Han Zhang, Peng Zhou, **Xingyu Wu**, Jie Yang, Bingbing Jiang, Weiguo Sheng. Efficient Multi-view Unsupervised Feature Selection with Adaptive Structure Learning and Inference. The 33rd International Joint Conference on Artificial Intelligence (IJCAI'24), August 3-9, 2024, Jeju, South Korea.
41. **Xingyu Wu**, Yan Zhong, Zhaolong Ling, Jie Yang, Li Li, Weiguo Sheng, Bingbing Jiang. Nonlinear Learning Methods for Local Causal Structures. Information Sciences, vol. 654 (1), pp. 119789, 2024.
42. Chenglong Zhang, Bingbing Jiang, Zidong Wang, Jie Yang, Yangfeng Lu, **Xingyu Wu**, Weiguo Sheng. Efficient multi-view semi-supervised feature selection. Information Sciences, vol 649 (11), pp. 119675, 2023.
43. Bingbing Jiang, Chenglong Zhang, Yan Zhong, Yi Liu, Yingwei Zhang, **Xingyu Wu** *, Weiguo Sheng *. Adaptive Collaborative Fusion for Multi-view Semi-supervised Classification. Information Fusion, vol 96 (8), pp. 37 - 50, 2023.
44. Shengfei Lyu, Xiren Zhou, **Xingyu Wu**, Qiuju Chen, Huanhuan Chen. Self-Attention Over Tree for Relation Extraction With Data-Efficiency and Computational Efficiency. IEEE Transactions on Emerging Topics in Computational Intelligence, vol. 8 (2), pp. 1253 - 1263, 2024.
45. **Xingyu Wu**, Bingbing Jiang, Xiangyu Wang, Taiyu Ban, Huanhuan Chen. Feature Selection in the Data Stream Based on Incremental Markov Boundary Learning. IEEE Transactions on Neural Networks and Learning Systems, vol. 34 (10), pp. 6740 - 6754, 2023.
46. Xiangyu Wang, Lyuzhou Chen, Taiyu Ban, Derui Lyu, Yifeng Guan, **Xingyu Wu**, Xiren Zhou, Huanhuan Chen. Accurate Label Refinement from Multi-Annotator of Remote Sensing Data. IEEE Transactions on Geoscience and Remote Sensing, vol. 61, pp. 4700413, 2023.
47. **Xingyu Wu**, Bingbing Jiang, Tianhao Wu, Huanhuan Chen. Practical Markov Boundary Learning without Strong Assumptions. The 37th AAAI Conference on Artificial Intelligence (AAAI'23, Oral), February 7-14, 2023, Washington, DC, USA.
48. Xin Wang, Shengfei Lyu, Xiangyu Wang, **Xingyu Wu**, Huanhuan Chen. Temporal Knowledge Graph Embedding via Sparse Transfer Matrix. Information Sciences, vol. 623, no. 4, pp. 56–69, 2023.
49. Xin Wang, Shengfei Lyu, **Xingyu Wu**, Tianhao Wu, Huanhuan Chen. Generalization Bounds for Estimating Causal Effects of Continuous Treatments. The 36th Conference on Neural Information Processing Systems (NeurIPS'22), November 29 - December 1, 2022, New Orleans, Louisiana, USA.
50. Xiangyu Wang, Taiyu Ban, Lyuzhou Chen, **Xingyu Wu**, Derui Lyu, Huanhuan Chen. Knowledge Verification from Data. IEEE Transactions on Neural Networks and Learning Systems, vol. 35, no. 3, pp. 4324 - 4338, 2024.
51. **Xingyu Wu**, Bingbing Jiang, Yan Zhong, Huanhuan Chen. Multi-target Markov Boundary Discovery: Theory, Algorithm, and Application. IEEE Transactions on Pattern Analysis and Machine Intelligence, vol. 45, no. 4, pp. 4964 - 4980, 2023.
52. Bingbing Jiang, Junhao Xiang, **Xingyu Wu**, Yadi Wang, Huanhuan Chen, Yi Liu, Weiwei Cao, Weiguo Sheng. Robust Multi-view Learning via Adaptive Regression. Information Sciences, vol. 610, no. 9, pp. 916–937, 2022.
53. Tianhao Wu, **Xingyu Wu**, Xin Wang, Shikang Liu, Huanhuan Chen. Nonlinear Causal Discovery in Time Series. The 31st ACM International Conference on Information and Knowledge Management (CIKM'22), October 17–21, 2022, Atlanta, Georgia, USA.
54. Bingbing Jiang, **Xingyu Wu**, Xiren Zhou, Anthony Cohn, Yi Liu, Weiguo Sheng, Huanhuan Chen. Semi-Supervised Multi-View Feature Selection with Adaptive Graph Learning. IEEE Transactions on Neural Networks and Learning Systems, vol. 35, no. 3, pp. 3615 - 3629, 2024.
55. Taiyu Ban, Xiangyu Wang, Lyuzhou Chen, **Xingyu Wu**, Qiuju Chen, Huanhuan Chen. Quality Evaluation of Triples in Knowledge Graph by Incorporating Internal with External Consistency. IEEE Transactions on Neural Networks and Learning Systems, vol. 35, no. 2, pp. 1980 - 1992, 2024.
56. **Xingyu Wu**, Zhenchao Tao, Bingbing Jiang, Tianhao Wu, Xin Wang, Huanhuan Chen. Domain Knowledge-enhanced Variable Selection for Biomedical Data Analysis. Information Sciences, vol. 606 (8), pp. 469 - 488, 2022.
57. Jiarun Zhu, **Xingyu Wu**, Muhammad Usman, Xiangyu Wang, Huanhuan Chen. Link Prediction in Continuous-Time Dynamic Heterogeneous Graphs with Causality of Event Types. International Journal of Crowd Science, vol. 6, no. 2, pp. 80–91, 2022.
58. **Xingyu Wu**, Bingbing Jiang, Shengfei Lyu, Xiangyu Wang, Qiuju Chen, Huanhuan Chen. A Survey on Causal Feature Selection Based on Markov Boundary Discovery. Pattern Recognition and Artificial Intelligence, vol. 35 (5), pp. 422 - 438, 2022. (入选**中国科协2022年度科技期刊双语传播工程**)
59. Gangqiang Hu, Shengfei Lyu, **Xingyu Wu**, Jinlong Li, Huanhuan Chen. Contextual-Aware Information Extractor with Adaptive Objective for Chinese Medical Dialogues. ACM Transactions on Asian and Low-Resource Language Information Processing, vol. 21 (5), pp. 1 - 21, 2022.
60. Bingbing Jiang, Wenda He, **Xingyu Wu**, Junhao Xiang, Libin Hong, Weiguo Sheng. Semi-Supervised Feature Selection with Adaptive Graph Learning. ACTA Electronica Sinica, vol. 50, no. 7, pp. 1643–1652, 2022.
61. Shengfei Lyu, **Xingyu Wu**, Jinlong Li, Qiuju Chen, Huanhuan Chen. Do Models Learn the Directionality of Relations? A New Evaluation: Relation Direction Recognition. IEEE Transactions on Emerging Topics in Computational Intelligence, vol. 6 (4), pp. 883 - 892, 2022.
62. Kui Yu, Mingzhu Cai, **Xingyu Wu**, Lin Liu, Jiuyong Li. Multi-Label Feature Selection: a Local Causal Structure Learning Approach. IEEE Transactions on Neural Networks and Learning Systems, vol. 34 (6), pp. 3044 - 3057, 2023.
63. Bingbing Jiang, Junhao Xiang, **Xingyu Wu** *, Wenda He, Libin Hong, Weiguo Sheng *. Robust Adaptive-weighting Multi-view Classification. The 30th ACM International Conference on Information and Knowledge Management (CIKM'21, Oral), November 1–5, 2021, Gold Coast, Australia.
64. Yan Zhong, **Xingyu Wu**, Bingbing Jiang, Huanhuan Chen. Multi-label Local-to-Global Feature Selection. International Joint Conference on Neural Networks (IJCNN'21), July 18–22, 2021, Virtual Event, Shenzhen, China.
65. **Xingyu Wu**, Bingbing Jiang, Kui Yu, Huanhuan Chen. Separation and Recovery Markov Boundary Discovery and Its Application in EEG-based Emotion Recognition. Information Sciences, vol. 571 (9), pp. 262 - 278, 2021.
66. Shengfei Lyu, Jin Cheng, **Xingyu Wu**, Lizhen Cui, Huanhuan Chen, Chunyan Miao. Auxiliary Learning for Relation Extraction. IEEE Transactions on Emerging Topics in Computational Intelligence, vol. 6 (1), pp. 182 - 191, 2022.
67. **Xingyu Wu**, Bingbing Jiang, Yan Zhong, Huanhuan Chen. Tolerant Markov Boundary Discovery for Feature Selection. The 29th ACM International Conference on Information and Knowledge Management (CIKM'20, Oral), October 19–23, 2020, Virtual Event, Ireland.
68. **Xingyu Wu**, Bingbing Jiang, Kui Yu, Huanhuan Chen, Chunyan Miao. Multi-label Causal Feature Selection. The 34th AAAI Conference on Artificial Intelligence (AAAI'20, Poster), February 7-12, 2020, New York, USA.
69. **Xingyu Wu**, Bingbing Jiang, Kui Yu, Chunyan Miao, Huanhuan Chen. Accurate Markov Boundary Discovery for Causal Feature Selection. IEEE Transactions on Cybernetics, vol. 50 (12), pp. 4983 - 4996, 2020.
70. Bingbing Jiang, **Xingyu Wu**, Kui Yu, Huanhuan Chen. Joint Semi-supervised Feature Selection and Classification through Bayesian Approach. The 33th AAAI Conference on Artificial Intelligence (AAAI'19), January 27- February 1, 2019, Honolulu, Hawaii, USA.	

&emsp; &emsp; **Note**: * indicates the corresponding author.



# 🎖 Honors and Awards
- Best Poster Award, The 2026 International Conference on Machine Intelligence and Nature-inspired Computing, Nov 2026
- Best Paper Award, The 2025 International Conference on Machine Intelligence and Nature-inspired Computing, Nov 2025
- First Prize, IEEE CIS FLAME Technical Challenge 2024, Dec 2024 ([Link](https://www.polyu.edu.hk/dsai/news-and-events/news/2025/20250113-ieee/))
- Top Performance Award, ACM Multimedia 2022 Social Media Prediction (SMP) Challenge, Dec 2022 ([Link](https://smp-challenge.com/2022/leaderboard.html))
- CAST 2022 Annual Science and Technology Journal Bilingual Dissemination Project (中国科协2022年度科技期刊双语传播工程), China Association for Science and Technology, Dec 2022 ([Link](https://note.kxsz.net/share/30700637-16cd-403e-af2b-765752594800))
- Second Prize of The Chinese Mathematics Competitions (全国大学生数学竞赛, CMC), Chinese Mathematical Society, Oct 2015
- Second Prize of China Undergraduate Mathematical Contest in Modeling (全国大学生数学建模竞赛, CUMCM), China Society for Industrial and Applied Mathematics, Oct 2016
- Finalist of International Mathematical Contest in Modeling (MCM), Consortium for Mathematics and Its Application, Oct 2017
- Outstanding Graduate Award of Sichuan Province, Education Department of Sichuan Province, Jan 2018
- Outstanding Graduate Award of UESTC, UESTC, Jun 2018
- National Scholarship, Ministry of Education of the People’s Republic of China, Dec 2016, Dec 2019
- Intel Scholarship, Intel, Dec 2022
- Huawei Scholarship, Huawei, Dec 2020, Dec 2022
- Outstanding Graduate Award of USTC, USTC, Jun 2023


# ⏳ Professional Services

#### Organization Services
- Vice Chair of IEEE Computational Intelligence Society (CIS) Task Force on **LLMs and Computational Intelligence for General-Purpose Artificial Intelligence Systems** ([Link](https://cis.taskforce.ieee.org/gpais/))
- Co-Chair (with Prof. Isaac Triguero, Prof. Daniel Molina, Prof. Javier del Ser), IEEE Conference on Artificial Intelligence (CAI) 2026 Workshop on General-Purpose Artificial Intelligent Systems, May. 8 - 10, Granada, Spain, 2026. ([Link](https://sites.google.com/view/gpais-cai-2026))
- Co-organizer (with Prof. Yuejiao Gong, Prof. Liang Feng, Prof. Kay Chen Tan), IEEE World Congress on Computational Intelligence (WCCI) 2026 Special Session, Evolutionary Computation Meets Large Language Models: Foundations, Synergies, and Emerging Paradigms, Jun. 21-26, Netherlands, 2026. ([Link](https://wuxingyu-ai.github.io/LLM4EC/))
- Co-organizer (with Prof. Morteza Moradi, Prof. Mohammad H. Moradi, Prof. Filipe Alexandre de Sousa Pereira, Prof. Hamed Rezazadegan Tavakoli, Prof. Jérôme Mendes), IEEE World Congress on Computational Intelligence (WCCI) 2026 Workshop, Intelligent Applications for Industrial Systems (IAIS): The Role of AI-Based Methods, Jun. 21-26, Netherlands, 2026.
- Session Chair, 2025 International Conference on Machine Intelligence and Nature-inspired Computing (MIND 2025), Oct. 31 - Nov. 2, Xiamen, China, 2025
- Special Session Chair, The 2026 International Conference on Machine Intelligence and Nature-inspired Computing (MIND'26)

#### Journal Associate/Guest Editors
- Associate Editor of Pattern Recognition ([Link](https://www.sciencedirect.com/journal/pattern-recognition))
- Guest Co-Editor (with Yuejiao Gong, Jun Zhang, and Kay Chen Tan) of a Special Issue of IEEE Transactions on Evolutionary Computation entitled "Meta-Learning and Automated Design of Evolutionary Algorithms" 2026 ([Link](https://cis.ieee.org/publications/t-evolutionary-computation/tevc-special-issues))

#### Area Chair (AC)
- The 15th International Conference on Learning Representations (ICLR'27)
- The 40th Annual Conference on Neural Information Processing Systems (NeurIPS'26)
- The 14th International Conference on Learning Representations (ICLR'26)
- The 2025 International Conference on Machine Intelligence and Nature-inspired Computing (MIND'25)
- The 11th IEEE International Conference on Cybernetics and Intelligent Systems Robotics, Automation and Mechatronics (CIS-RAM'24)

#### Senior Program Committee Member (SPC)
- The 41st AAAI Conference on Artificial Intelligence (AAAI'27)
- The 35th International Joint Conference on Artificial Intelligence (IJCAI'26)
- The 34th International Joint Conference on Artificial Intelligence (IJCAI'25)

#### Program Committee Member (PC)
- The 35th AAAI Conference on Artificial Intelligence (AAAI'21)
- The 2021 Conference on Empirical Methods in Natural Language Processing (EMNLP'21)
- The 36th AAAI Conference on Artificial Intelligence (AAAI'22)
- The 2022 Conference on Empirical Methods in Natural Language Processing (EMNLP'22)
- The 2023 Future of Information and Communication Conference (FICC'23)
- The 37th AAAI Conference on Artificial Intelligence (AAAI'23)
- The 2023 International Joint Conference on Neural Networks (IJCNN'23)
- The 38th AAAI Conference on Artificial Intelligence (AAAI'24)
- The 2024 International Joint Conference on Neural Networks (IJCNN'24)
- The 33rd International Joint Conference on Artificial Intelligence (IJCAI'24)
- The 33rd ACM International Conference on Multimedia (ACM MM'24)
- The 38th Annual Conference on Neural Information Processing Systems (NeurIPS'24)
- The 13th International Conference on Learning Representations (ICLR'25)
- The 28th International Conference on Artificial Intelligence and Statistics (AISTATS'25)
- The 42nd International Conference on Machine Learning (ICML'25)
- The 34th ACM International Conference on Multimedia (ACM MM'25)
- The 2025 International Joint Conference on Neural Networks (IJCNN'25)
- The 2025 IEEE Congress on Evolutionary Computation (CEC'25)
- The 39th Annual Conference on Neural Information Processing Systems (NeurIPS'25)
- The 28th European Conference on Artificial Intelligence (ECAI'25)
- The 29th International Conference on Artificial Intelligence and Statistics (AISTATS'26)
- The 43th International Conference on Machine Learning (ICML'26)
- The 35th ACM International Conference on Multimedia (ACM MM'26)
- The 2026 Conference on Empirical Methods in Natural Language Processing (EMNLP'26)
- The 30th International Conference on Artificial Intelligence and Statistics (AISTATS'27)

#### Journal Invited Reviewer
- IEEE Transactions on Knowledge and Data Engineering (TKDE, IEEE)
- IEEE Transactions on Neural Networks and Learning Systems (TNNLS, IEEE)
- IEEE Transactions on Evolutionary Computation (TEVC, IEEE)
- IEEE Transactions on Cybernetics (TCYB, IEEE)
- IEEE Transactions on Cognitive and Developmental Systems (TCDS, IEEE)
- IEEE Transactions on Services Computing (TSC, IEEE)
- IEEE Transactions on Circuits and Systems for Video Technology (TCSVT, IEEE)
- IEEE Transactions on Multimedia (TMM, IEEE)
- IEEE Transactions on Network Science and Engineering (TNSE, IEEE)
- IEEE Transactions on Automation Science and Engineering (TASE, IEEE)
- IEEE Journal on Selected Areas in Communications (JSAC, IEEE)
- IEEE Computational Intelligence Magazine (CIM, IEEE)
- IEEE Wireless Communications Magazine (WCM, IEEE)
- IEEE/CAA Journal of Automatica Sinica (JAS, IEEE)
- IEEE Robotics and Automation Letters (RA-L, IEEE)
- IEEE Internet of Things Journal (IoT, IEEE)
- ACM Computing Surveys (CSUR, ACM)
- ACM Transactions on Knowledge Discovery from Data (TKDD, ACM)
- Transactions on Machine Learning Research (TMLR, OpenReview)
- INFORMS Journal on Computing (JOC, INFORMS, UTD-24 Journal)
- Artificial Intelligence (AIJ, Elsevier)
- Information Fusion (INFFUS, Elsevier)
- Pattern Recognition (PR, Elsevier)
- Neural Networks (NEUNET, Elsevier)
- International Journal of Approximate Reasoning (IJAR, Elsevier)
- Swarm and Evolutionary Computation (SWEVO, Elsevier)
- Information Processing and Management (IPM, Elsevier)
- Expert Systems With Applications (ESWA, Elsevier)
- Computer Methods and Programs in Biomedicine (CMPB, Elsevier)
- International Journal of Forecasting (IJF, Elsevier)
- European Journal of Operational Research (EJOR, Elsevier)
- Communications in Nonlinear Science and Numerical Simulation (CNSNS, Elsevier)
- Engineering Applications of Artificial Intelligence (EAAI, Elsevier)
- Knowledge-Based Systems (KNOSYS, Elsevier)
- Pattern Recognition Letters (PRL, Elsevier)
- Neurocomputing (NEUCOM, Elsevier)
- Applied Soft Computing (ASOC, Elsevier)
- Computer Science Review (COSREV, Elsevier)
- Electronic Commerce Research and Applications (ECRA, Elsevier)
- Reliability Engineering & System Safety (JRESS, Elsevier)
- Aerospace Science and Technology (AESCTE, Elsevier)
- Automation in Construction (AUTCON, Elsevier)
- Intelligent Systems with Applications (ISWA, Elsevier)
- Journal of Information and Intelligence (InteCom, Elsevier)
- Advanced Engineering Informatics (ADVEI, Elsevier)
- ARRAY (ARRAY, Elsevier)
- SoftwareX (SOFTX, Elsevier)
- Measurement (MEAS, Elsevier)
- Patterns (PATTERNS, Elsevier)
- Evolutionary Computation (ECJ, MIT Press Journals)
- World Wide Web (WWW, Springer)
- Data Mining and Knowledge Discovery (DMKD, Springer)
- The Journal of Supercomputing (TJSC, Springer)
- Scientific Reports (Sci. Rep., Springer)
- Soft Computing (SOCO, Springer)
- International Journal of Fuzzy Systems (IJFS, Springer)
- Journal of Ambient Intelligence and Humanized Computing (AIHC, Springer)
- Complex & Intelligent Systems (CAIS, Springer)


<a href="https://info.flagcounter.com/JP7Q"><img src="https://s05.flagcounter.com/count2/JP7Q/bg_FFFFFF/txt_000000/border_CCCCCC/columns_8/maxflags_20/viewers_0/labels_0/pageviews_1/flags_0/percent_1/" alt="Flag Counter" border="0"></a>

<!-- # 📆 Research Experience

#### Ranking-based Implicit Regularization for One-class collaborative filtering
+ Propose a ranking-based regularizer for one-class collaborative filtering by hypothesizing that users’ preference scores for uninteracted items should not deviate a lot from each other.
+ The research has been accepted by AAAI 2019, TKDE 2021.

#### Advertising Creative Optimization <font size="3">(Alibaba Innovative Research, Alimama Group) </font>
+ Lead and accomplish the research of online advertising creative optimization.
+ Deploy the algorithm in the production environment and increase CTR by 5%.
+ The research has been accepted by AAAI 2021, WWW 2021.

#### Dynamic Negative Sampling for Recommender Systems
+ Propose a dynamic sampler via inverted multi-index. The research has been accepted by WWW 2022.
+ Design an importance resampling based sampler. The research has been accepted by WWW 2022.
+ Propose a Cache-Augmented Inbatch Importance Resampling for training recommender retrievers. The research has been submitted to NeurIPS 2022.

#### Join Order Selection for Database Optimizer <font size="3"> (Huawei Cloud Database Innovation Lab) </font>
+ Lead and accomplish the research of RL-based Join Order Selection.
+ The research has been accepted by KDD 2022. -->
