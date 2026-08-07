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

# <span class='anchor' id='about-me'></span>🙋 About Me

📚 **Biography:** Gou Tan (谭苟 in Chinese) is in the third year of his Ph.D. at [Sun Yat-Sen University (SYSU)](https://www.sysu.edu.cn/sysuen/), supervised by Prof. [Pengfei Chen](https://cse.sysu.edu.cn/teacher/ChenPengfei) and Prof. [Chuanfu Zhang](https://ssse.sysu.edu.cn/teacher/311). He is also a visiting student at [Singapore Management University (SMU)](https://rise.smu.edu.sg/), supported by a CSC (China Scholarship Council) fellowship and advised by Prof. [David Lo](http://www.mysmu.edu/faculty/davidlo/) and Prof. [SHAR Lwin Khin](https://faculty.smu.edu.sg/profile/shar-lwin-khin-6796). He received a B.E. degree from Sun Yat-Sen University in 2022.

<!-- Haiyu Huang is currently a research assistant at [Sun Yat-Sen University](https://cse.sysu.edu.cn/), advised by Professor [Pengfei Chen](https://cse.sysu.edu.cn/content/3747). Previously, he received a B.E. in CSE from Sun Yat-Sen University in 2023. He has interned at [Alibaba Cloud](https://cn.aliyun.com/), [Huawei](https://www.huawei.com/), and [Ant Group](https://www.antgroup.com/) in Cloud Native Application Performance Management related departments, developing algorithms and solving real-world problems. -->

 <!-- **<font color="red">I’m looking for remote internships anytime, and full-time roles starting June 2027. </font>** -->
 <span style="color:#d32f2f; font-size:16px; font-weight:bold;">🎓 I'm looking for remote internships anytime and full time roles starting in July 2027.</span>

# <span class="anchor" id="research-overview"></span>🔬 Research Overview

My research focuses on **SE4AI (LLM/Agent Reliability, LLMOps)** and **AI4SE (AIOps, Code Vulnerability)**. I make LLM and agent systems more reliable and easier to operate. I also use AI to monitor software systems, diagnose failures, and improve code security.

<style>
.htree { display: flex; align-items: flex-start; }
.htree ul { display: flex; flex-direction: column; padding-left: 1.5em; position: relative; list-style: none; margin: 0; }
.htree > ul { padding-left: 0; }
.htree li { display: flex; align-items: center; position: relative; padding: 0.18em 0; }
.htree > ul > li { align-items: center; }
.htree ul ul > li::before { content: ''; position: absolute; left: -1em; top: 0; height: 100%; border-left: 1.5px solid #c5d5e0; }
.htree ul ul > li:first-child::before { top: 50%; height: 50%; }
.htree ul ul > li:last-child::before { height: 50%; }
.htree ul ul > li:only-child::before { display: none; }
.htree ul ul > li::after { content: ''; position: absolute; left: -1em; top: 50%; width: 1em; border-top: 1.5px solid #c5d5e0; }
.htree ul ul > li:only-child::after { display: none; }
.htree .nd { display: inline-flex; align-items: center; padding: 5px 14px; border-radius: 20px; font-size: 14px; line-height: 1.4; white-space: nowrap; flex-shrink: 0; }
.htree .nd-rq { font-weight: 600; padding: 5px 16px; box-shadow: 0 1px 4px rgba(0,0,0,0.08); border: 1px solid #d8e4ed; }
.htree .rq1 { background: #e8f4fd; color: #2c5282; transform: translateY(-5px); }
.htree .rq2 { background: #e0f2e9; color: #276749; transform: translateY(-18px); }
.htree .rq3 { background: #fef9ef; color: #744210; transform: translateY(-5px); }
.htree .nd-sub { background: #f8f9fb; border: 1px solid #e2e8f0; color: #555; font-weight: 600; font-size: 14px; padding: 3px 10px; }
.htree .leaf-wrap { display: flex; align-items: center; }
.htree .pills { display: flex; flex-wrap: wrap; gap: 4px; margin-left: 0.6em; max-width: 520px; }
.htree .pill { display: inline-block; padding: 2px 9px; border-radius: 12px; font-size: 14px; border: 1px solid #e8ecf1; background: #fff; color: #444; text-decoration: none; white-space: nowrap; }
.htree .pill:hover { background: #f0f4ff; border-color: #a4c2f4; }
.htree .pill .v { display: inline-block; padding-left: 6px; font-size: 14px; color: #888; }
@media (max-width: 768px) {
  .htree ul { padding-left: 1.2em; }
  .htree .pills { max-width: 50vw; }
  .htree .nd { padding: 3px 10px; }
  .htree .pill { padding: 4px 8px; }
}
</style>

<div class="htree">
<ul>
  <li>
    <span class="nd nd-rq rq1">Q1: How to Improve LLM and Agent Reliability (LLMOps)?</span>
    <ul><li><div class="leaf-wrap"><span class="nd nd-sub">Reliability Analysis and Testing</span>
      <div class="pills">
        <a class="pill" href="https://conf.researchr.org/profile/ase-2026/goutan">💥 AgentChaos<span class="v">ASE’26</span></a>
        <a class="pill" href="https://dl.acm.org/doi/10.1145/3806200">🔍 LLMRCA<span class="v">TOSEM</span></a>
        <a class="pill" href="https://arxiv.org/abs/2601.05539">🧩 LIDL<span class="v">arXiv’26</span></a>
        <a class="pill" href="https://dl.acm.org/doi/10.1145/3732777">📚 AI Failure Survey<span class="v">TOSEM</span></a>
      </div></div></li></ul>
  </li>
  <li>
    <span class="nd nd-rq rq2">Q2: How to Improve Software Operations (AIOps)?</span>
    <ul>
      <li><div class="leaf-wrap"><span class="nd nd-sub">Fault Diagnosis</span>
        <div class="pills">
          <a class="pill" href="https://conf.researchr.org/profile/ase-2026/goutan">🔭 OpsLens<span class="v">ASE’26</span></a>
          <a class="pill" href="https://arxiv.org/abs/2603.02032">🧠 MetaRCA<span class="v">FSE’26</span></a>
          <a class="pill" href="https://conf.researchr.org/details/saner-2026/saner-2026-papers/47/ProfRCA-LLM-Enabled-Fine-grained-Root-Cause-Analysis-with-Continuous-Profiling-Data">📊 ProfRCA<span class="v">SANER’26</span></a>
        </div></div></li>
      <li><div class="leaf-wrap"><span class="nd nd-sub">Operations Intelligence</span>
        <div class="pills">
          <a class="pill" href="https://arxiv.org/abs/2605.02906">🤖 OpsLLM<span class="v">ISSRE’26</span></a>
          <a class="pill" href="https://arxiv.org/abs/2507.08523">⚡ InferLog<span class="v">ICSE’26</span></a>
          <a class="pill" href="https://www.sciencedirect.com/science/article/abs/pii/S0164121226000506">📝 LogGen<span class="v">JSS</span></a>
          <a class="pill" href="#selected-publications">🧾 LogFun<span class="v">JSS</span></a>
          <a class="pill" href="https://link.springer.com/chapter/10.1007/978-981-95-5012-8_18">📈 MOTSAD<span class="v">ICSOC’25</span></a>
          <a class="pill" href="https://ieeexplore.ieee.org/abstract/document/10366704">🧭 Data Drift<span class="v">QRS’23</span></a>
          <a class="pill" href="#selected-publications">🌐 Transferable TSAD<span class="v">ICWS’26</span></a>
        </div></div></li>
    </ul>
  </li>
  <li>
    <span class="nd nd-rq rq3">Q3: How to Improve Code Reliability and Security?</span>
    <ul><li><div class="leaf-wrap"><span class="nd nd-sub">Secure Code Intelligence</span>
      <div class="pills">
        <a class="pill" href="https://conf.researchr.org/details/issta-2026/issta-2026-research-papers/163/Understanding-and-Improving-Model-Editing-for-Secure-Code-Generation">🔐 Model Editing<span class="v">ISSTA’26</span></a>
      </div></div></li></ul>
  </li>
</ul>
</div>

# <span class="anchor" id="news"></span>🔥 News
- <span style="color: #4f6d8c; font-weight: 600;">[2026.07]</span> Our papers **AgentChaos** and **OpsLens** were accepted by **ASE’26**!
- <span style="color: #4f6d8c; font-weight: 600;">[2026.07]</span> Our paper **OpsLLM** was accepted by **ISSRE’26**!
- <span style="color: #4f6d8c; font-weight: 600;">[2026.06]</span> Our paper **Understanding and Improving Model Editing for Secure Code Generation** was accepted by **ISSTA’26**!
- <span style="color: #4f6d8c; font-weight: 600;">[2026.05]</span> Our paper **Transferable Unsupervised Time Series Anomaly Detection** was accepted by **ICWS’26**!
- <span style="color: #4f6d8c; font-weight: 600;">[2026.03]</span> Our paper **LogFun** was accepted by **JSS**!
- <span style="color: #4f6d8c; font-weight: 600;">[2026.02]</span> Our paper **LLMRCA** was accepted by **TOSEM**!
- <span style="color: #4f6d8c; font-weight: 600;">[2026.02]</span> Our paper **LogGen** was accepted by **JSS**!
- <span style="color: #4f6d8c; font-weight: 600;">[2025.12]</span> Our paper **MetaRCA** was accepted by **FSE’26**!
- <span style="color: #4f6d8c; font-weight: 600;">[2025.12]</span> Our Agent-based C to Rust solutions won **3rd Prize** in [The 3rd vivo BlueOS Innovation Competition](https://competition.openatom.tech/competitionInfo?id=49f0205ecd5c81c96381829456fef6a5#heading-0-0).
- <span style="color: #4f6d8c; font-weight: 600;">[2025.12]</span> Our paper **ProfRCA** was accepted by **SANER’26**!
- <span style="color: #4f6d8c; font-weight: 600;">[2025.09]</span> Our paper **MOTSAD** was accepted by **ICSOC’25**!
- <span style="color: #4f6d8c; font-weight: 600;">[2025.06]</span> Our paper **InferLog** was accepted by **ICSE’26**!
- <span style="color: #4f6d8c; font-weight: 600;">[2025.04]</span> Our paper **A Survey on Failure Analysis and Fault Injection in AI Systems** was accepted by **TOSEM**!
- <span style="color: #4f6d8c; font-weight: 600;">[2023.12]</span> Our LLM-based AIOps solutions won [3rd place](https://mp.weixin.qq.com/s/KctBL78OgxSOzPXoeGfe5w) in the [2023 CCF International AIOps Challenge](https://www.aiops.cn/aiopschallenge/) (1st among student teams).
- <span style="color: #4f6d8c; font-weight: 600;">[2023.10]</span> Our paper **Online Data Drift Detection** was accepted by **QRS’23**!

<!-- <details markdown="1">
<summary>Earlier News</summary>

</details> -->

<!-- <span style="  display: inline-block;  padding: 2px 10px;  background-color: #c00000;  color: white;  border-radius: 999px;  font-weight: bold;  font-size: 14px;  font-family: sans-serif;">CCFA</span>
<span style="  display: inline-block;  padding: 2px 10px;  background-color: #f4bc42;  color: white;  border-radius: 999px;  font-weight: bold;  font-size: 14px;  font-family: sans-serif;">CCFB</span>
<span style="  display: inline-block;  padding: 2px 10px;  background-color: #8bc23f;  color: white;  border-radius: 999px;  font-weight: bold;  font-size: 14px;  font-family: sans-serif;">CCFB</span> -->
<!-- - *2024.06*: &nbsp;🎉🎉 Our paper "TraStrainer: Adaptive Sampling for Distributed Traces with System Runtime State" has won an **<font color="red">ACM SIGSOFT Distinguished Paper award</font> 🏆**. -->


# <span class="anchor" id="selected-publications"></span>📝 Selected Publications <span style="white-space:nowrap; margin-left:8px;"><span class="badge" style="font-size:14px; background-color:#c00000; color:white; border-radius:999px; font-weight:600; margin-left:4px;">CCF A</span><span class="badge" style="font-size:14px; background-color:#f4bc42; color:white; border-radius:999px; font-weight:600; margin-left:4px;">CCF B</span><span class="badge" style="font-size:14px; background-color:#8bc23f; color:white; border-radius:999px; font-weight:600; margin-left:4px;">CCF C</span></span>

- <span style="font-size:16px; font-weight:600;">AgentChaos: Chaos Engineering for Multi-Agent Systems via Programmatic Fault Injection</span>

  <span style="font-size:14px;"> **<span style="color:#d32f2f;">Gou Tan</span>**, Zhensu Sun, Jieke Shi, Ting Zhang, Zilong He, Qingfu Wu, Shuai Liang, Weifeng Sun, Junda He, Pengfei Chen, Chuanfu Zhang, Lwin Khin Shar, David Lo. </span>

  <span class="badge" style="font-size:14px; background-color:#c00000; color:white; border-radius:999px; font-weight:600;">ASE’26</span> <span style="font-size:14px;"> *International Conference on Automated Software Engineering.* </span>

  [[Paper](https://conf.researchr.org/profile/ase-2026/goutan)]
  [Code]

- <span style="font-size:16px; font-weight:600;">LLMRCA: Multilevel Root Causes Analysis for LLM Applications Using Multimodal Observability Data</span>

  <span style="font-size:14px;"> **<span style="color:#d32f2f;">Gou Tan</span>**, Zilong He, Min Li, Haiyu Huang, Yilun Wang, Pengfei Chen*, Giuliano Casale, Chuanfu Zhang. </span>

  <span class="badge" style="font-size:14px; background-color:#c00000; color:white; border-radius:999px; font-weight:600;">TOSEM</span> <span style="font-size:14px;"> *ACM Transactions on Software Engineering and Methodology.* </span>

  [[Paper](https://dl.acm.org/doi/10.1145/3806200)]
  [[Code](https://github.com/IntelligentDDS/LLMRCA)]

- <span style="font-size:16px; font-weight:600;">A Survey on Failure Analysis and Fault Injection in AI Systems</span>

  <span style="font-size:14px;"> Guangba Yu, **<span style="color:#d32f2f;">Gou Tan</span>**, Haojia Huang, Zhenyu Zhang, Pengfei Chen*, Roberto Natella, Zibin Zheng, Michael R. Lyu. </span>

  <span class="badge" style="font-size:14px; background-color:#c00000; color:white; border-radius:999px; font-weight:600;">TOSEM</span> <span style="font-size:14px;"> *ACM Transactions on Software Engineering and Methodology.* </span>

  [[Paper](https://dl.acm.org/doi/10.1145/3732777)]
  [Code]

- <span style="font-size:16px; font-weight:600;">OpsLens: Runbook-Free Root Cause Analysis with Multi-Modal Agents and Tool-Quality Control</span>

  <span style="font-size:14px;"> Haiyu Huang, Jiewei Lyu, **<span style="color:#d32f2f;">Gou Tan</span>**, Pengfei Chen*, Zhihan Jiang, Guangba Yu, Penghui Mi, Fuqiang Wang, Jian Han, Chongkang Tan, Michael R. Lyu. </span>

  <span class="badge" style="font-size:14px; background-color:#c00000; color:white; border-radius:999px; font-weight:600;">ASE’26</span> <span style="font-size:14px;"> *International Conference on Automated Software Engineering.* </span>

  [[Paper](https://conf.researchr.org/profile/ase-2026/goutan)]
  [Code]

- <span style="font-size:16px; font-weight:600;">MetaRCA: A Generalizable Root Cause Analysis Framework for Cloud-Native Systems Powered by Meta Causal Knowledge</span>

  <span style="font-size:14px;"> Shuai Liang, Pengfei Chen*, Bozhe Tian, **<span style="color:#d32f2f;">Gou Tan</span>**, Maohong Xu, Youjun Qu, Yahui Zhao, Yiduo Shang, Chongkang Tan. </span>

  <span class="badge" style="font-size:14px; background-color:#c00000; color:white; border-radius:999px; font-weight:600;">FSE’26</span> <span style="font-size:14px;"> *ACM International Conference on the Foundations of Software Engineering.* </span>

  [[Paper]](https://arxiv.org/abs/2603.02032)
  [Code]

- <span style="font-size:16px; font-weight:600;">Understanding and Improving Model Editing for Secure Code Generation</span>

  <span style="font-size:14px;"> Weifeng Sun, Quanjun Zhang, Yuchen Chen, Chengran Yang, **<span style="color:#d32f2f;">Gou Tan</span>**, David Lo. </span>

  <span class="badge" style="font-size:14px; background-color:#c00000; color:white; border-radius:999px; font-weight:600;">ISSTA’26</span> <span style="font-size:14px;"> *ACM SIGSOFT International Symposium on Software Testing and Analysis.* </span>

  [[Paper](https://conf.researchr.org/details/issta-2026/issta-2026-research-papers/163/Understanding-and-Improving-Model-Editing-for-Secure-Code-Generation)]
  [Code]

- <span style="font-size:16px; font-weight:600;">InferLog: Accelerating LLM Inference for Online Log Parsing via ICL-oriented Prefix Caching</span>

  <span style="font-size:14px;"> Yilun Wang, Pengfei Chen*, Haiyu Huang, Zilong He, **<span style="color:#d32f2f;">Gou Tan</span>**, Chuanfu Zhang, Jingkai He, Zibin Zheng. </span>

  <span class="badge" style="font-size:14px; background-color:#c00000; color:white; border-radius:999px; font-weight:600;">ICSE’26</span> <span style="font-size:14px;"> *IEEE/ACM International Conference on Software Engineering.* </span>

  [[Paper](https://arxiv.org/abs/2507.08523)]
  [[Code](https://github.com/wiluen/InferLog)]

- <span style="font-size:16px; font-weight:600;">OpsLLM: Construction of Large Language Model for Software Operations with Multi-stage Learning</span>

  <span style="font-size:14px;"> Jingkai He, Pengfei Chen*, Chenghui Wu, Shuang Liang, Ye Li, **<span style="color:#d32f2f;">Gou Tan</span>**, Xidao Wen, Chuanfu Zhang, Fang Situ, Qi Zhou. </span>

  <span class="badge" style="font-size:14px; background-color:#f4bc42; color:white; border-radius:999px; font-weight:600;">ISSRE’26</span> <span style="font-size:14px;"> *International Symposium on Software Reliability Engineering.* </span>

  [[Paper](https://arxiv.org/abs/2605.02906)]
  [Code]

- <span style="font-size:16px; font-weight:600;">Transferable Unsupervised Time Series Anomaly Detection with Mixture-of-Experts for Web Systems</span>

  <span style="font-size:14px;"> Weiwei Huang, **<span style="color:#d32f2f;">Gou Tan</span>**, Pengfei Chen*. </span>

  <span class="badge" style="font-size:14px; background-color:#f4bc42; color:white; border-radius:999px; font-weight:600;">ICWS’26</span> <span style="font-size:14px;"> *IEEE International Conference on Web Services.* </span>

  [Paper]
  [Code]

- <span style="font-size:16px; font-weight:600;">ProfRCA: LLM-Enabled Fine-grained Root Cause Analysis with Continuous Profiling Data</span>

  <span style="font-size:14px;"> Siyuan Ye, **<span style="color:#d32f2f;">Gou Tan</span>**, Wanqi Yang, and Pengfei Chen*. </span>

  <span class="badge" style="font-size:14px; background-color:#f4bc42; color:white; border-radius:999px; font-weight:600;">SANER’26</span> <span style="font-size:14px;"> *IEEE International Conference on Software Analysis, Evolution and Reengineering.* </span>

  [[Paper]](https://conf.researchr.org/details/saner-2026/saner-2026-papers/47/ProfRCA-LLM-Enabled-Fine-grained-Root-Cause-Analysis-with-Continuous-Profiling-Data)
  [Code]

- <span style="font-size:16px; font-weight:600;">MOTSAD: Multi-Objective Optimization for Time Series Anomaly Detection in Microservice</span>

  <span style="font-size:14px;"> Xitao Tang, **<span style="color:#d32f2f;">Gou Tan</span>** and Pengfei Chen*. </span>

  <span class="badge" style="font-size:14px; background-color:#f4bc42; color:white; border-radius:999px; font-weight:600;">ICSOC’25</span> <span style="font-size:14px;"> *International Conference on Service-Oriented Computing.* </span>

  [[Paper]](https://link.springer.com/chapter/10.1007/978-981-95-5012-8_18)
  [[Code](https://github.com/IntelligentDDS/MOTSAD)]

- <span style="font-size:16px; font-weight:600;">LogGen: Integrating Traditional Model and LLM with Code Analysis for Precise Log Generation</span>

  <span style="font-size:14px;"> Min Li, **<span style="color:#d32f2f;">Gou Tan</span>**,  Pengfei Chen*, Chuanfu Zhang. </span>

  <span class="badge" style="font-size:14px; background-color:#f4bc42; color:white; border-radius:999px; font-weight:600;">JSS</span> <span style="font-size:14px;"> *Journal of Systems and Software.* </span>

  [[Paper]](https://www.sciencedirect.com/science/article/abs/pii/S0164121226000506)
  [Code]

- <span style="font-size:16px; font-weight:600;">LogFun: An Efficient Function-Level Log Management Framework for Systems Implemented with Python</span>

  <span style="font-size:14px;"> Min Li, **<span style="color:#d32f2f;">Gou Tan</span>**, Mingdong He, Guangba Yu, Pengfei Chen*, Chuanfu Zhang. </span>

  <span class="badge" style="font-size:14px; background-color:#f4bc42; color:white; border-radius:999px; font-weight:600;">JSS</span> <span style="font-size:14px;"> *Journal of Systems and Software.* </span>

  [Paper]
  [Code]

- <span style="font-size:16px; font-weight:600;">Online Data Drift Detection for Anomaly Detection Services based on Deep Learning towards Multivariate Time Series</span>

  <span style="font-size:14px;"> **<span style="color:#d32f2f;">Gou Tan</span>**, Pengfei Chen*, and Min Li. </span>

  <span class="badge" style="font-size:14px; background-color:#8bc23f; color:white; border-radius:999px; font-weight:600;">QRS’23</span> <span style="font-size:14px;"> *IEEE International Conference on Software Quality, Reliability, and Security.* </span>

  [[Paper](https://ieeexplore.ieee.org/abstract/document/10366704)]
  [Code]

# <span class="anchor" id="under-review"></span>💯 Under Review
- <span style="font-size:16px; font-weight:600;">LIDL: LLM Integration Defect Localization via Knowledge Graph-Enhanced Multi-Agent Analysis</span>

  <span style="font-size:14px;"> **<span style="color:#d32f2f;">Gou Tan</span>**, Zilong He, Min Li, Pengfei Chen, Jieke Shi, Zhensu Sun, Ting Zhang, Danwen Chen, Lwin Khin Shar, Chuanfu Zhang, David Lo. </span>

  <span class="badge" style="font-size:14px; background-color:#00369f; color:white; border-radius:999px; font-weight:600;">arXiv’26</span> [[Paper](https://arxiv.org/abs/2601.05539)] [Code]


# <span class="anchor" id="honors-and-awards"></span>🎖 Awards
- <span style="color: #4f6d8c; font-weight: 600;">[2025.12]</span> 3rd Prize (7/154), [The 3rd vivo BlueOS Innovation Competition](https://competition.openatom.tech/competitionInfo?id=49f0205ecd5c81c96381829456fef6a5#heading-0-0).
- <span style="color: #4f6d8c; font-weight: 600;">[2025.09]</span> CSC (China Scholarship Council) Fellowship for Joint Ph.D. Training.
- <span style="color: #4f6d8c; font-weight: 600;">[2025.02]</span> Merit Award (14/403), [The 2nd vivo BlueOS Innovation Competition](https://competition.atomgit.com/competitionInfo?id=4d59fdd1604b17529552a14449f5d460).
- <span style="color: #4f6d8c; font-weight: 600;">[2024.12]</span> Bronze Award, "HUAWEI Cup" The 21st China Post-Graduate Mathematical Contest in Modeling.
- <span style="color: #4f6d8c; font-weight: 600;">[2023.12]</span> 3rd Place, [2023 CCF International AIOps Challenge](https://www.aiops.cn/aiopschallenge/) (1st among student teams).


# <span class="anchor" id="working-experience"></span>👩🏻‍💻 Working Experience
- <img src="./images/00_bytedance.png" alt="ByteDance" style="height: 22px; vertical-align: middle; margin-left: 4px;"> <span style="color: #4f6d8c; font-weight: 600;">[2025.08 - Present]</span> ByteDance. AgentOps Research Intern, [Data Infrastructure - Volcano Engine Platform Architecture](https://jobs.volcengine.com/fyx/2025/join?token=MjsxNzUzODY3NTA2MzEyOzY2ODgyMzIyNjAwOTQ3NzI3NTA7NzUzMjgwMjI0OTc0MDgxNDU5OTsx).
  
  <span style="font-size:14px;"> Collaborate with [Meng Wang](https://mengwangbupt.github.io/), [Yaozheng Fang](https://fangyaozheng.github.io/), and Guodong Li. Developed [Volcengine Agent Development Kit (VeADK)](https://github.com/volcengine/veadk-python) and [AgentKit](https://github.com/bytedance/agentkit-samples). Focus on "Multi-Agent system evaluation and optimization". </span>


# <span class="anchor" id="education"></span>📖 Education
- <img src="./images/01_sysu.png" alt="SYSU" style="height: 22px; vertical-align: middle; margin-left: 4px;"> <span style="color: #4f6d8c; font-weight: 600;">[2022.09 - Present]</span> Ph.D. student (Master's and Ph.D. combined program), Sun Yat-sen University (SYSU).
- <img src="./images/02_smu.png" alt="SMU" style="height: 25px; vertical-align: middle; margin-left: 4px;"> <span style="color: #4f6d8c; font-weight: 600;">[2025.12 - 2026.12]</span> Visiting Student, Singapore Management University (SMU).
- <img src="./images/01_sysu.png" alt="SYSU" style="height: 22px; vertical-align: middle; margin-left: 4px;"> <span style="color: #4f6d8c; font-weight: 600;">[2018.09 - 2022.06]</span> Bachelor's degree, Sun Yat-sen University (SYSU).

<!--
<div style="text-align: center; margin-top: 20px;">
  <a href="https://info.flagcounter.com/ruGe" title="Flag Counter">
    <img src="https://s01.flagcounter.com/count2/ruGe/bg_FFFFFF/txt_000000/border_CCCCCC/columns_2/maxflags_10/viewers_0/labels_0/pageviews_0/flags_0/percent_0/" alt="Flag Counter" style="border: 0; max-width: 100%; height: auto;">
  </a>
</div>
-->

<div style="text-align: center; margin-top: 20px;">
  <script type="text/javascript" id="mapmyvisitors" src="https://mapmyvisitors.com/map.js?cl=ffffff&w=260&t=n&d=D6FRJX66V-M-R67yuhroogjJyWaocMUWtXa6kxcjAJU"></script>
</div>

<!-- 页面最后更新时间及版权信息 -->
<div style="display: flex; justify-content: space-between; align-items: center; margin-top: 20px; color: #999; font-size: 12px;">
    <span>Last Updated: <span id="last-updated"></span></span>
    <span>Copyright © 2026 Gou Tan</span>
</div>

<script>
    function updateLastUpdated() {
        const lastModified = new Date(document.lastModified);
        const options = { 
            year: 'numeric', 
            month: 'short', 
            day: 'numeric',
            timeZone: 'Asia/Shanghai'
        };
        document.getElementById('last-updated').textContent = lastModified.toLocaleDateString('en-US', options);
    }
    
    updateLastUpdated();
</script>

  <!-- - GPA: 4.1/5.0; Rank: Top 10% -->

<!-- # 💬 Services
- *Reviewer:*  WWW 2024 -->

<!-- # 💻 Internships -->