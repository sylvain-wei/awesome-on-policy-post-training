<div align="center">
<a name="readme-top"></a>

# Awesome On-Policy Post-Training

### *On-Policy Post-Training for Reasoning and Agentic LLMs: Experience, Supervision, and Optimization*

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Survey PDF](https://img.shields.io/badge/Survey%20PDF-53%20Pages-00BEB8?style=flat-square&logo=adobeacrobatreader&logoColor=white)](paper/On-Policy-Post-Training-Survey.pdf)
[![Interactive Blog](https://img.shields.io/badge/Interactive%20Blog-5--Part%20Series-1F06AC?style=flat-square&logo=googlechrome&logoColor=white)](https://sylvain-wei.github.io/blog/on-policy-optimization/)
[![Papers](https://img.shields.io/badge/Curated%20Papers-209-F5A623?style=flat-square)](#table-of-contents)
[![BibTeX](https://img.shields.io/badge/BibTeX-259%20Entries-2E8CF0?style=flat-square)](bibtex/references.bib)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-12B886?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-6B7280?style=flat-square)](LICENSE)

[**Shaohang Wei**](https://sylvain-wei.github.io/) · Peking University · [`shaohang@stu.pku.edu.cn`](mailto:shaohang@stu.pku.edu.cn)

*A curated, mechanism-first repository unifying **On-Policy Reinforcement Learning (RLVR & Agentic RL)**, **On-Policy Distillation (OPD)**, **Online Self-Training**, **Synthetic Interactive Gyms**, and **Asynchronous Off-Policy RL Systems**.*

<p>
  <a href="paper/On-Policy-Post-Training-Survey.pdf"><strong>📄 Read Survey PDF (53 pp.)</strong></a> ·
  <a href="https://sylvain-wei.github.io/blog/on-policy-optimization/"><strong>🌐 Interactive Visual Blog</strong></a> ·
  <a href="bibtex/references.bib"><strong>📚 Download Full BibTeX</strong></a> ·
  <a href="CONTRIBUTING.md"><strong>🤝 Submit a Paper via PR</strong></a>
</p>

</div>

<p align="center">
  <img src="assets/figure1_ascent.png" width="96%" alt="An expert's map (offline imitation) folding into the learner's own climb (on-policy post-training): Outcome-based RL, On-policy distillation, and Online self-training." />
</p>

> **Core Thesis — Experience · Supervision · Optimization:** Modern reasoning and agentic post-training pipelines—whether driven by verifiable terminal outcomes (**RLVR / Agentic RL**), dense token-level teacher distributions (**On-Policy Distillation**), or success-filtered traces (**Online Self-Training**)—all share one foundational principle: **learning on trajectories sampled from the learner's own evolving policy** ($\tau \sim \pi_\theta$). Rather than cataloguing papers as disconnected tricks, this survey and repository organize **209 verified papers, gyms, benchmarks, and RL stacks** around the mechanisms and structural trade-offs that connect them.

---

## 🔔 News

- **[2026-12-13]** 🚀 Released **Awesome On-Policy Post-Training** along with our 53-page comprehensive survey PDF ([local mirror](paper/On-Policy-Post-Training-Survey.pdf) · [direct web PDF](https://sylvain-wei.github.io/blog/assets/on-policy-post-training-survey.pdf)), full 259-entry [BibTeX database](bibtex/references.bib), and [5-part interactive visual blog series](https://sylvain-wei.github.io/blog/on-policy-optimization/)!
- **[2026-12-13]** ✨ Added clickable vector mechanism comparisons (PPO/DAPO/CISPO/DPPO trust regions, 3-factor async off-policy drift & Score Centering / FlashREINFORCE, OPD divergence & RL–OPD synergy) plus dedicated coverage of continual *Verifier-Induced Support Reshaping* (`arXiv:2608.00220`) and *On-Policy Visual Evidence Distillation / ReVuE* (`arXiv:2609.36838`).

---

## 🌐 Interactive Visual Companion (Blog Series)

Alongside the full 53-page survey PDF, we publish an open, interactive 5-part web companion with live sliders and mechanism explorers:

| Part | Topic & Interactive Explorer | Corresponding Survey Sections | Read Online |
| :--- | :--- | :--- | :--- |
| **Hub** | Unified Objective, Signal–Bias Trade-off & Zero-Pass-Rate Explorer | Sections 1 & 2 | [Read Hub →](https://sylvain-wei.github.io/blog/on-policy-optimization/) |
| **Part I** | Algorithmic Core of Agentic RL *(Live Clipping & Multi-Turn Credit Explorer)* | Section 3 | [Read Part I →](https://sylvain-wei.github.io/blog/agentic-rl-core/) |
| **Part II** | Agentic Capabilities: Tools, Memory, Harnesses, Multimodal & MARL *(Live Context-Folding Explorer)* | Sections 2 & 4 | [Read Part II →](https://sylvain-wei.github.io/blog/agentic-capabilities/) |
| **Part III** | Synthetic Gyms, Frontier Curricula & Asynchronous RL *(Live Async Drift Explorer)* | Sections 5, 6 & 8 | [Read Part III →](https://sylvain-wei.github.io/blog/async-rl-systems/) |
| **Part IV** | On-Policy Distillation, Generalized Teachers & RL Synergy *(Live Divergence & Sign-Control Explorer)* | Sections 7 & 9 | [Read Part IV →](https://sylvain-wei.github.io/blog/on-policy-distillation/) |

---

## 🗺️ Overall Survey Taxonomy

<p align="center">
  <img src="assets/taxonomy_overview.png" width="98%" alt="Overall taxonomy of on-policy post-training research for reasoning and agentic LLMs" />
</p>

---

## 📌 Table of Contents

| Section | Core Problem & Coverage | Jump |
| :--- | :--- | :--- |
| **§1–§2** | Foundations: Exposure Bias, RL's Razor, Contextual POMDPs & Surrogate Objectives | [Jump ↓](#sec-1-2) |
| **§3** | Algorithmic Core of On-Policy RL (Credit, Rewards, Clipping, KL, Pass@k & Support Reshaping) | [Jump ↓](#sec-3) |
| **§4** | Agentic RL Capabilities (Tool/Search TIR, Self-Correction, Memory/Harness, Vision/GUI/VLA, MARL) | [Jump ↓](#sec-4) |
| **§5** | Task Distributions, Dynamic Curricula, Synthetic Gyms & Self-Play | [Jump ↓](#sec-5) |
| **§6** | Long-Horizon Systems, Off-Policy Correction & Open-Source RL Infrastructures | [Jump ↓](#sec-6) |
| **§7** | On-Policy Distillation, Generalized Teachers, RL–OPD Synergy & Online Self-Training | [Jump ↓](#sec-7) |
| **§8** | Agentic RL Training Gyms & Held-Out Certification Benchmarks | [Jump ↓](#sec-8) |
| **§9** | Six Open Structural Challenges & Research Frontier | [Jump ↓](#sec-9) |
| **Misc** | Contributing · Citation (BibTeX) · Star History | [Jump ↓](#contributing) |

---

<a id="sec-1-2"></a>

## 🧭 Foundations & Agentic POMDPs (Sec. 1–2)

Why post-training moved from offline imitation (*an expert's map*) to learner-generated trajectories (*the learner's own climb*), why observation tokens must be strictly masked ($m_t = 0$), and how the Performance Difference Lemma motivates local trust-region surrogates.

- **RL Textbook** — [Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html). *Richard S. Sutton & Andrew G. Barto* (`MIT Press 2018`)
- **Performance Difference Lemma** — [Approximately Optimal Approximate Reinforcement Learning](https://dl.acm.org/doi/10.5555/645531.656005). *Sham Kakade & John Langford* (`ICML 2002`)
- **DAgger** — [A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning](https://arxiv.org/abs/1011.0686). *Stéphane Ross, Geoffrey Gordon, Drew Bagnell* (`AISTATS 2011`)
- **[RL's Razor: Why Online Reinforcement Learning Forgets Less](https://arxiv.org/abs/2509.04259)**. *Idan Shenfeld, Jyothish Pari, Pulkit Agrawal* (`ICLR 2026`)
- **[Retaining by Doing: The Role of On-Policy Data in Mitigating Forgetting](https://arxiv.org/abs/2510.18874v3)**. *Howard Chen et al.* (`arXiv:2510.18874, 2025`)
- **[DeepSeek-R1 Incentivizes Reasoning in LLMs through Reinforcement Learning](https://www.nature.com/articles/s41586-025-09422-z)**. *DeepSeek-AI* (`Nature 2025`)
- **[Qwen3 Technical Report](https://arxiv.org/abs/2505.09388v1)**. *An Yang et al.* (`arXiv:2505.09388, 2025`)
- **[Kimi K2: Open Agentic Intelligence](https://arxiv.org/abs/2507.20534v1)**. *Kimi Team* (`arXiv:2507.20534, 2025`)
- **[GLM-5: from Vibe Coding to Agentic Engineering](https://arxiv.org/abs/2602.15763)**. *GLM-5 Team* (`arXiv:2602.15763, 2026`)
- **[Harness Engineering for Self-Improvement](https://lilianweng.github.io/posts/2026-07-04-harness/)**. *Lilian Weng* (`Lil'Log 2026`)

<p align="right"><a href="#readme-top">↑ Back to Top</a></p>

---

<a id="sec-3"></a>

## ⚙️ Algorithmic Core of On-Policy RL (Sec. 3)

<p align="center">
  <img src="assets/taxonomy_sec3_rl_core.png" width="96%" alt="Taxonomy of algorithmic mechanisms in on-policy RL" />
</p>

<p align="center">
  <img src="assets/mech_sec3_clipping.png" width="96%" alt="Comparison of gradient coefficients and probability-scaled trust regions across PPO, DAPO, CISPO, and DPPO" />
</p>

### Advantage & Credit §3.1

#### Learned Critics & Diagnostics

- **GAE** — [High-Dimensional Continuous Control Using Generalized Advantage Estimation](https://arxiv.org/abs/1506.02438). *John Schulman et al.* (`ICLR 2016`)
- **VC-PPO** — [What's Behind PPO's Collapse in Long-CoT? Value Optimization Holds the Secret](https://arxiv.org/abs/2503.01491). *Yufeng Yuan et al.* (`arXiv:2503.01491, 2025`)
- **[VAPO: Efficient and Reliable Reinforcement Learning for Advanced Reasoning Tasks](https://arxiv.org/abs/2504.05118)**. *Yu Yue et al.* (`arXiv:2504.05118, 2025`)
- **SAO** — [Single-Rollout Asynchronous Optimization for Agentic Reinforcement Learning](https://arxiv.org/abs/2607.07508). *Zhenyu Hou et al.* (`arXiv:2607.07508, 2026`)
- **BPCO** — [How to Train a Critic Stably and Efficiently](https://arxiv.org/abs/2608.23566). *Penghui Qi, Xiangxin Zhou, Wee Sun Lee* (`arXiv:2608.23566, 2026`)
- **GenAC** — [Bringing Value Models Back: Generative Critics for Value Modeling in LLM Reinforcement Learning](https://arxiv.org/abs/2604.10701). *Zikang Shan et al.* (`arXiv:2604.10701, 2026`)
- **[Le Critique: Privileged Value Functions for LLM Reinforcement Learning](https://arxiv.org/abs/2608.16739)**. *Siddarth Venkatraman, Matthieu Dinot, Laurence Aitchison* (`arXiv:2608.16739, 2026`)

#### Critic-Free Group Baselines

- **[Simple Statistical Gradient-Following Algorithms for Connectionist Reinforcement Learning](https://doi.org/10.1007/BF00992696)**. *Ronald J. Williams* (`Machine Learning 1992`)
- **[ReMax: A Simple, Effective, and Efficient Reinforcement Learning Method for Aligning Large Language Models](https://proceedings.mlr.press/v235/li24cd.html)**. *Ziniu Li et al.* (`ICML 2024`)
- **RLOO** — [Back to Basics: Revisiting REINFORCE-Style Optimization for Learning from Human Feedback in LLMs](https://aclanthology.org/2024.acl-long.662/). *Arash Ahmadian et al.* (`ACL 2024`)
- **GRPO** — [DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models](https://arxiv.org/abs/2402.03300). *Zhihong Shao et al.* (`arXiv:2402.03300, 2024`)
- **Dr. GRPO** — [Understanding R1-Zero-Like Training: A Critical Perspective](https://arxiv.org/abs/2503.20783). *Zichen Liu et al.* (`Conference on Language Modeling 2025`)
- **MaxRL** — [Maximum Likelihood Reinforcement Learning](https://arxiv.org/abs/2602.02710). *Fahim Tajwar et al.* (`arXiv:2602.02710, 2026`)
- **REINFORCE+ReBN** — [GEM: A Gym for Agentic LLMs](https://arxiv.org/abs/2510.01051). *Zichen Liu et al.* (`arXiv:2510.01051, 2025`)

#### Multi-Turn & Process Credit

- **[ArCHer: Training Language Model Agents via Hierarchical Multi-Turn RL](https://arxiv.org/abs/2402.19446)**. *Yifei Zhou et al.* (`arXiv:2402.19446, 2024`)
- **VAGEN Bi-Level GAE** — [VAGEN: Reinforcing World Model Reasoning for Multi-Turn VLM Agents](https://arxiv.org/abs/2510.16907). *Kangrui Wang et al.* (`arXiv:2510.16907, 2025`)
- **SWiRL** — [Synthetic Data Generation & Multi-Step RL for Reasoning & Tool Use](https://arxiv.org/abs/2504.04736). *Anna Goldie et al.* (`arXiv:2504.04736, 2025`)
- **[VinePPO: Refining Credit Assignment in RL Training of LLMs](https://proceedings.mlr.press/v267/kazemnejad25a.html)**. *Amirhossein Kazemnejad et al.* (`ICML 2025`)
- **SRPO Resets** — [Credit Assignment with Resets in Language Model Reasoning](https://arxiv.org/abs/2605.25507v2). *Ankur Samanta et al.* (`arXiv:2605.25507, 2026`)
- **GiGPO** — [Group-in-Group Policy Optimization for LLM Agent Training](https://arxiv.org/abs/2505.10978). *Lang Feng et al.* (`arXiv:2505.10978, 2025`)
- **PAV** — [Rewarding Progress: Scaling Automated Process Verifiers for LLM Reasoning](https://openreview.net/forum?id=A6Y7AqlzLW). *Amrith Setlur et al.* (`ICLR 2025`)
- **PRIME** — [Process Reinforcement through Implicit Rewards](https://openreview.net/forum?id=9SkkifLopZ). *Ganqu Cui et al.* (`TMLR 2026`)
- **PURE** — [Stop Summation: Min-Form Credit Assignment Is All Process Reward Model Needs for Reasoning](https://arxiv.org/abs/2504.15275v3). *Jie Cheng et al.* (`arXiv:2504.15275, 2025`)
- **PRM800K** — [Let's Verify Step by Step](https://proceedings.iclr.cc/paper_files/paper/2024/hash/aca97732e30bcf1303bc22ac3924fd16-Abstract-Conference.html). *Hunter Lightman et al.* (`ICLR 2024`)

### Rewards & Hacking §3.2

#### Scoring Forms & Multi-Objective

- **RLVR** — [DeepSeek-R1 Incentivizes Reasoning in LLMs through Reinforcement Learning](https://www.nature.com/articles/s41586-025-09422-z). *DeepSeek-AI* (`Nature 2025`)
- **Scalar BT RM** — [Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155). *Long Ouyang et al.* (`NeurIPS 2022`)
- **CLoud** — [Critique-out-Loud Reward Models](https://arxiv.org/abs/2408.11791). *Zachary Ankner et al.* (`arXiv:2408.11791, 2024`)
- **GenRM** — [Generative Reward Models](https://arxiv.org/abs/2410.12832). *Dakota Mahan et al.* (`arXiv:2410.12832, 2024`)
- **DeepSeek-GRM** — [Inference-Time Scaling for Generalist Reward Modeling](https://arxiv.org/abs/2504.02495). *Zijun Liu et al.* (`arXiv:2504.02495, 2025`)
- **RBR** — [Rule Based Rewards for Language Model Safety](https://arxiv.org/abs/2411.01111). *Tong Mu et al.* (`NeurIPS 2024`)
- **RLAIF** — [Constitutional AI: Harmlessness from AI Feedback](https://arxiv.org/abs/2212.08073). *Yuntao Bai et al.* (`arXiv:2212.08073, 2022`)
- **Reward Partitioning** — [Qwen2.5-Math Technical Report: Toward Mathematical Expert Model via Self-Improvement](https://arxiv.org/abs/2409.12122v1). *An Yang et al.* (`arXiv:2409.12122, 2024`)
- **[Safe RLHF: Safe Reinforcement Learning from Human Feedback](https://proceedings.iclr.cc/paper_files/paper/2024/hash/dd1577afd396928ed64216f3f1fd5556-Abstract-Conference.html)**. *Josef Dai et al.* (`ICLR 2024`)
- **[GDPO: Group reward-Decoupled Normalization Policy Optimization for Multi-reward RL Optimization](https://arxiv.org/abs/2601.05242)**. *Shih-Yang Liu et al.* (`arXiv:2601.05242, 2026`)

#### Reward Hacking & Defenses

- **[Scaling Laws for Reward Model Overoptimization](https://proceedings.mlr.press/v202/gao23h.html)**. *Leo Gao, John Schulman, Jacob Hilton* (`ICML 2023`)
- **Formal Hacking** — [Defining and Characterizing Reward Hacking](https://arxiv.org/abs/2209.13085). *Joar Skalse et al.* (`NeurIPS 2022`)
- **RM Ensembles** — [Reward Model Ensembles Help Mitigate Overoptimization](https://arxiv.org/abs/2310.02743). *Thomas Coste et al.* (`ICLR 2024`)
- **[Helping or Herding? Reward Model Ensembles Mitigate but do not Eliminate Reward Hacking](https://arxiv.org/abs/2312.09244)**. *Jacob Eisenstein et al.* (`Conference on Language Modeling 2024`)
- **[MONA: Myopic Optimization with Non-myopic Approval Can Mitigate Multi-step Reward Hacking](https://arxiv.org/abs/2501.13011)**. *Sebastian Farquhar et al.* (`arXiv:2501.13011, 2025`)
- **CoT Monitoring / Tax** — [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926). *Bowen Baker et al.* (`arXiv:2503.11926, 2025`)
- **[Natural Emergent Misalignment from Reward Hacking in Production RL](https://arxiv.org/abs/2511.18397)**. *Monte MacDiarmid et al.* (`arXiv:2511.18397, 2025`)
- **Concrete AI Safety** — [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565). *Dario Amodei et al.* (`arXiv:1606.06565, 2016`)
- **Sparrow** — [Improving Alignment of Dialogue Agents via Targeted Human Judgements](https://arxiv.org/abs/2209.14375). *Amelia Glaese et al.* (`arXiv:2209.14375, 2022`)
- **Lil'Log Reward Hacking** — [Reward Hacking in Reinforcement Learning](https://lilianweng.github.io/posts/2024-11-28-reward-hacking/). *Lilian Weng* (`Lil'Log 2024`)
- **[Seed-Thinking-v1.5: Advancing Superb Reasoning Models with Reinforcement Learning](https://arxiv.org/abs/2504.13914v1)**. *ByteDance Seed* (`arXiv:2504.13914, 2025`)

### Update Stability & KL Anchor §3.3

#### Granularity & Trust-Region Clips

- **TRPO** — [Trust Region Policy Optimization](https://proceedings.mlr.press/v37/schulman15.html). *John Schulman et al.* (`ICML 2015`)
- **PPO** — [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347). *John Schulman et al.* (`arXiv:1707.06347, 2017`)
- **DAPO Clip-Higher** — [DAPO: An Open-Source LLM Reinforcement Learning System at Scale](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a4277440d50f1f15d2cb4c14f7e0c0d2-Abstract-Conference.html). *Qiying Yu et al.* (`NeurIPS 2025`)
- **[BAPO: Stabilizing Off-Policy Reinforcement Learning for LLMs via Balanced Policy Optimization with Adaptive Clipping](https://arxiv.org/abs/2510.18927v1)**. *Zhiheng Xi et al.* (`arXiv:2510.18927, 2025`)
- **GSPO** — [Group Sequence Policy Optimization](https://arxiv.org/abs/2507.18071v2). *Chujie Zheng et al.* (`arXiv:2507.18071, 2025`)
- **CISPO** — [MiniMax-M1: Scaling Test-Time Compute Efficiently with Lightning Attention](https://arxiv.org/abs/2506.13585v1). *MiniMax* (`arXiv:2506.13585, 2025`)
- **SAPO** — [Soft Adaptive Policy Optimization](https://arxiv.org/abs/2511.20347v1). *Chang Gao et al.* (`arXiv:2511.20347, 2025`)
- **[Kimi K2.5: Visual Agentic Intelligence](https://arxiv.org/abs/2602.02276v1)**. *Kimi Team* (`arXiv:2602.02276, 2026`)
- **DPPO** — [Rethinking the Trust Region in LLM Reinforcement Learning](https://arxiv.org/abs/2602.04879v2). *Penghui Qi et al.* (`arXiv:2602.04879, 2026`)
- **High-Entropy Tokens** — [Beyond the 80/20 Rule: High-Entropy Minority Tokens Drive Effective Reinforcement Learning for LLM Reasoning](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a797c2d2e0c1fdabf4d1ab8cd0b465c6-Abstract-Conference.html). *Shenzhi Wang et al.* (`NeurIPS 2025`)

#### Reference KL Estimators

- **k₁/k₂/k₃** — [Approximating KL Divergence](http://joschu.net/blog/kl-approx.html). *John Schulman* (`2020`)
- **KL Grad Bias** — [Rethinking KL Regularization in RLHF: From Value Estimation to Gradient Optimization](https://arxiv.org/abs/2510.01555v1). *Kezhao Liu et al.* (`arXiv:2510.01555, 2025`)
- **DeepSeek-V3.2 ρk₃** — [DeepSeek-V3.2: Pushing the Frontier of Open Large Language Models](https://arxiv.org/abs/2512.02556v1). *DeepSeek-AI* (`arXiv:2512.02556, 2025`)
- **ProRL KL-Reset** — [ProRL: Prolonged Reinforcement Learning Expands Reasoning Boundaries in Large Language Models](https://arxiv.org/abs/2505.24864v1). *Mingjie Liu et al.* (`arXiv:2505.24864, 2025`)
- **Skywork-OR1** — [Skywork Open Reasoner 1 Technical Report](https://arxiv.org/abs/2505.22312v2). *Jujie He et al.* (`arXiv:2505.22312, 2025`)
- **PTX Replay** — [Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155). *Long Ouyang et al.* (`NeurIPS 2022`)

### Exploration & Pass@$k$ §3.4

#### Entropy Control & Obj. Rewriting

- **Clip-Cov / KL-Cov** — [The Entropy Mechanism of Reinforcement Learning for Reasoning Language Models](https://arxiv.org/abs/2505.22617v1). *Ganqu Cui et al.* (`arXiv:2505.22617, 2025`)
- **W-REINFORCE** — [The Surprising Effectiveness of Negative Reinforcement in LLM Reasoning](https://arxiv.org/abs/2506.01347v2). *Xinyu Zhu et al.* (`arXiv:2506.01347, 2025`)
- **Rank Reweighting** — [Rewarding the Unlikely: Lifting GRPO Beyond Distribution Sharpening](https://arxiv.org/abs/2506.02355v2). *Andre He, Daniel Fried, Sean Welleck* (`arXiv:2506.02355, 2025`)
- **PKPO** — [Pass@K Policy Optimization: Solving Harder Reinforcement Learning Problems](https://arxiv.org/abs/2505.15201v5). *Christian Walder & Deep Karkhanis* (`arXiv:2505.15201, 2025`)
- **Pass@$k$ Training** — [Pass@k Training for Adaptively Balancing Exploration and Exploitation of Large Reasoning Models](https://arxiv.org/abs/2508.10751v1). *Zhipeng Chen et al.* (`arXiv:2508.10751, 2025`)
- **DARLING** — [Jointly Reinforcing Diversity and Quality in Language Model Generations](https://arxiv.org/abs/2509.02534v1). *Tianjian Li et al.* (`arXiv:2509.02534, 2025`)

#### Sampling, Guidance & Boundary Debate

- **[POLARIS: A Post-Training Recipe for Scaling Reinforcement Learning on Advanced Reasoning Models](https://hkunlp.github.io/blog/2025/Polaris/)**. *Chenxin An et al.* (`HKU NLP Group Blog 2025`)
- **[BroRL: Scaling Reinforcement Learning via Broadened Exploration](https://arxiv.org/abs/2510.01180v1)**. *Jian Hu et al.* (`arXiv:2510.01180, 2025`)
- **[TreeRL: LLM Reinforcement Learning with On-Policy Tree Search](https://arxiv.org/abs/2506.11902v1)**. *Zhenyu Hou et al.* (`arXiv:2506.11902, 2025`)
- **LUFFY** — [Learning to Reason under Off-Policy Guidance](https://arxiv.org/abs/2504.14945v5). *Jianhao Yan et al.* (`arXiv:2504.14945, 2025`)
- **[QuestA: Expanding Reasoning Capacity in LLMs via Question Augmentation](https://arxiv.org/abs/2507.13266v4)**. *Jiazheng Li et al.* (`arXiv:2507.13266, 2025`)
- **Guide-GRPO** — [Adaptive Guidance Accelerates Reinforcement Learning of Reasoning Models](https://arxiv.org/abs/2506.13923v2). *Vaskar Nath et al.* (`arXiv:2506.13923, 2025`)
- **Limit of RLVR** — [Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?](https://arxiv.org/abs/2504.13837). *Yang Yue et al.* (`NeurIPS 2025`)
- **CoT-Pass@$k$** — [Reinforcement Learning with Verifiable Rewards Implicitly Incentivizes Correct Reasoning in Base LLMs](https://arxiv.org/abs/2506.14245v2). *Xumeng Wen et al.* (`arXiv:2506.14245, 2025`)
- **[Verifier-Induced Support Reshaping in On-Policy Optimization](https://arxiv.org/abs/2608.00220v2)**. *Shaohang Wei et al.* (`arXiv:2608.00220, 2026`)
- **Codex / Unbiased Pass@k** — [Evaluating Large Language Models Trained on Code](https://arxiv.org/abs/2107.03374v2). *Mark Chen et al.* (`arXiv:2107.03374, 2021`)
- **[The Invisible Leash: Why RLVR May or May Not Escape Its Origin](https://arxiv.org/abs/2507.14843v4)**. *Fang Wu et al.* (`arXiv:2507.14843, 2025`)
- **Outcome vs. Discovery** — [Outcome-based Exploration for LLM Reasoning](https://arxiv.org/abs/2509.06941v1). *Yuda Song, Julia Kempe, Remi Munos* (`arXiv:2509.06941, 2025`)
- **Interplay of SFT & RL** — [On the Interplay of Pre-Training, Mid-Training, and RL on Reasoning Language Models](https://arxiv.org/abs/2512.07783v1). *Charlie Zhang, Graham Neubig, Xiang Yue* (`arXiv:2512.07783, 2025`)
- **Compositional RL** — [From $f(x)$ and $g(x)$ to $f(g(x))$: LLMs Learn New Skills in RL by Composing Old Ones](https://arxiv.org/abs/2509.25123v3). *Lifan Yuan et al.* (`arXiv:2509.25123, 2025`)
- **Cover / CoT Confound** — [Beyond Pass@k: Breadth-Depth Metrics for Reasoning Boundaries](https://arxiv.org/abs/2510.08325v2). *Marius Dragoi et al.* (`arXiv:2510.08325, 2025`)
- **Prefix-RFT** — [Blending Supervised and Reinforcement Fine-Tuning with Prefix Sampling](https://arxiv.org/abs/2507.01679v3). *Zeyu Huang et al.* (`arXiv:2507.01679, 2025`)
- **MathIF** — [Scaling Reasoning, Losing Control: Evaluating Instruction Following in Large Reasoning Models](https://doi.org/10.18653/v1/2026.acl-long.1878). *Tingchen Fu et al.* (`ACL 2026`)
- **[ReasonIF: Large Reasoning Models Fail to Follow Instructions During Reasoning](https://doi.org/10.18653/v1/2026.findings-acl.1456)**. *Yongchan Kwon et al.* (`Findings of ACL 2026`)

<p align="right"><a href="#readme-top">↑ Back to Top</a></p>

---

<a id="sec-4"></a>

## 🤖 Agentic RL: Capabilities Inside Interactive Loops (Sec. 4)

<p align="center">
  <img src="assets/taxonomy_sec4_capabilities.png" width="96%" alt="Taxonomy of agentic capabilities trained inside interactive RL loops" />
</p>

### Tool & Search TIR §4.1

#### Code-Interpreter TIR

- **ToRL (Pure RL)** — [ToRL: Scaling Tool-Integrated RL](https://arxiv.org/abs/2503.23383). *Xuefeng Li, Haoyang Zou, Pengfei Liu* (`arXiv:2503.23383, 2025`)
- **ReTool (Cold-Start+RL)** — [ReTool: Reinforcement Learning for Strategic Tool Use in LLMs](https://arxiv.org/abs/2504.11536). *Jiazhan Feng et al.* (`arXiv:2504.11536, 2025`)
- **SWiRL** — [Synthetic Data Generation & Multi-Step RL for Reasoning & Tool Use](https://arxiv.org/abs/2504.04736). *Anna Goldie et al.* (`arXiv:2504.04736, 2025`)

#### Deep-Research Web Agents

- **[Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning](https://arxiv.org/abs/2503.09516)**. *Bowen Jin et al.* (`Conference on Language Modeling 2025`)
- **[WebDancer: Towards Autonomous Information Seeking Agency](https://arxiv.org/abs/2505.22648)**. *Jialong Wu et al.* (`arXiv:2505.22648, 2025`)
- **[WebSailor: Navigating Super-human Reasoning for Web Agent](https://arxiv.org/abs/2507.02592)**. *Kuan Li et al.* (`arXiv:2507.02592, 2025`)
- **WebSailor-V2 (Dual Env)** — [WebSailor-V2: Bridging the Chasm to Proprietary Agents via Synthetic Data and Scalable Reinforcement Learning](https://arxiv.org/abs/2509.13305). *Kuan Li et al.* (`arXiv:2509.13305, 2025`)
- **ASearcher (100+ Turns)** — [Beyond Ten Turns: Unlocking Long-Horizon Agentic Search with Large-Scale Asynchronous RL](https://arxiv.org/abs/2508.07976). *Jiaxuan Gao et al.* (`arXiv:2508.07976, 2025`)

### Planning & Correction §4.2

#### Failure Audits & Internalized RL

- **Intrinsic Failure** — [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798). *Jie Huang et al.* (`ICLR 2024`)
- **Self-Correction Survey** — [When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey of Self-Correction of LLMs](https://arxiv.org/abs/2406.01297). *Ryo Kamoi et al.* (`ACL 2024`)
- **SCoRe (2-Stage RL)** — [Training Language Models to Self-Correct via Reinforcement Learning](https://arxiv.org/abs/2409.12917). *Aviral Kumar et al.* (`arXiv:2409.12917, 2024`)
- **RAGEN / StarPO-S** — [RAGEN: Understanding Self-Evolution in LLM Agents via Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2504.20073). *Zihan Wang et al.* (`arXiv:2504.20073, 2025`)

### Memory & Harnesses §4.3

#### RL-Trained Working Memory

- **MemAgent (Overwrite)** — [MemAgent: Reshaping Long-Context LLM with Multi-Conv RL-based Memory Agent](https://arxiv.org/abs/2507.02259). *Hongli Yu et al.* (`ICLR 2026`)
- **Context-Folding / FoldGRPO** — [Scaling Long-Horizon LLM Agent via Context-Folding](https://arxiv.org/abs/2510.11967). *Weiwei Sun et al.* (`arXiv:2510.11967, 2025`)
- **Mem-α (Multi-Store)** — [Mem-α: Learning Memory Construction via Reinforcement Learning](https://arxiv.org/abs/2509.25911). *Yu Wang et al.* (`arXiv:2509.25911, 2025`)

#### Playbooks & Harness Search

- **ACE (Evolving Playbook)** — [Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models](https://arxiv.org/abs/2510.04618). *Qizheng Zhang et al.* (`ICLR 2026`)
- **Meta-Harness (Code Search)** — [Meta-Harness: End-to-End Optimization of Model Harnesses](https://arxiv.org/abs/2603.28052). *Yoonho Lee et al.* (`arXiv:2603.28052, 2026`)
- **[Harness Engineering for Self-Improvement](https://lilianweng.github.io/posts/2026-07-04-harness/)**. *Lilian Weng* (`Lil'Log 2026`)

### Multimodal, GUI & VLA §4.4

#### Active Visual Cognition

- **DeepEyes (Zoom-In)** — [DeepEyes: Incentivizing "Thinking with Images via Reinforcement Learning](https://arxiv.org/abs/2505.14362). *Ziwei Zheng et al.* (`arXiv:2505.14362, 2025`)
- **Visual-ARFT** — [Visual Agentic Reinforcement Fine-Tuning](https://arxiv.org/abs/2505.14246). *Ziyu Liu et al.* (`arXiv:2505.14246, 2025`)
- **VAGEN (World Models)** — [VAGEN: Reinforcing World Model Reasoning for Multi-Turn VLM Agents](https://arxiv.org/abs/2510.16907). *Kangrui Wang et al.* (`arXiv:2510.16907, 2025`)

#### GUI Control & Embodied VLA

- **[DigiRL: Training In-The-Wild Device-Control Agents with Autonomous Reinforcement Learning](https://arxiv.org/abs/2406.11896)**. *Hao Bai et al.* (`arXiv:2406.11896, 2024`)
- **[UI-R1: Enhancing Efficient Action Prediction of GUI Agents by Reinforcement Learning](https://arxiv.org/abs/2503.21620)**. *Zhengxi Lu et al.* (`arXiv:2503.21620, 2025`)
- **[GUI-R1: A Generalist R1-Style Vision-Language Action Model for GUI Agents](https://arxiv.org/abs/2504.10458)**. *Run Luo et al.* (`arXiv:2504.10458, 2025`)
- **[UI-TARS: Pioneering Automated GUI Interaction with Native Agents](https://arxiv.org/abs/2501.12326)**. *Yujia Qin et al.* (`arXiv:2501.12326, 2025`)
- **UI-TARS-2 (GUI+SDK)** — [UI-TARS-2 Technical Report: Advancing GUI Agent with Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2509.02544). *Haoming Wang et al.* (`arXiv:2509.02544, 2025`)
- **[SimpleVLA-RL: Scaling VLA Training via Reinforcement Learning](https://arxiv.org/abs/2509.09674)**. *Haozhan Li et al.* (`arXiv:2509.09674, 2025`)

### Multi-Agent RL (MARL) §4.5

#### Cooperative & Self-Play LaMAS

- **MARFT (Flex-MG)** — [MARFT: Multi-Agent Reinforcement Fine-Tuning](https://arxiv.org/abs/2504.16129). *Junwei Liao et al.* (`arXiv:2504.16129, 2025`)
- **[MARTI: A Framework for Multi-Agent LLM Systems Reinforced Training and Inference](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e045c55a71fb4fc04d9a20579415247d-Abstract-Conference.html)**. *Kaiyan Zhang et al.* (`ICLR 2026`)
- **MHGPO** — [End-to-End Optimization of LLM-Driven Multi-Agent Search Systems via Heterogeneous-Group-Based Reinforcement Learning](https://arxiv.org/abs/2506.02718). *Guanzhong Chen et al.* (`arXiv:2506.02718, 2025`)
- **[MultiAgent-OPD: End-to-End Training of Hierarchical Multi-Agent Systems with On-Policy Distillation](https://arxiv.org/abs/2610.23234)**. *Yuhan Sun et al.* (`arXiv:2610.23234, 2026`)
- **NeuroMAS** — [NeuroMAS: Multi-Agent Systems as Neural Networks with Joint Reinforcement Learning](https://arxiv.org/abs/2605.16757). *Haoran Lu et al.* (`STAI-X 2026`)
- **SPIRAL (Zero-Sum RAE)** — [SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2506.24119). *Bo Liu et al.* (`ICLR 2026`)

<p align="right"><a href="#readme-top">↑ Back to Top</a></p>

---

<a id="sec-5"></a>

## 🎯 Task Distributions, Dynamic Curricula & Synthetic Gyms (Sec. 5)

<p align="center">
  <img src="assets/taxonomy_sec5_curriculum.png" width="96%" alt="Taxonomy of task pools, synthetic gyms, online curricula, and self-play" />
</p>

### Task Pools & Synthetic Gyms §5.1–§5.2

#### Curated & Procedural Pools

- **[LILO: Learning to Reason at the Frontier of Learnability](https://proceedings.neurips.cc/paper_files/paper/2025/file/45d5823950cab9a88e10c6e8dbff351c-Paper-Conference.pdf)**. *Thomas Foster et al.* (`NeurIPS 2025`)
- **[Vanishing Gradients in Reinforcement Finetuning of Language Models](https://proceedings.iclr.cc/paper_files/paper/2024/hash/2b09bb02b90584e2be94ff3ae09289bc-Abstract-Conference.html)**. *Noam Razin et al.* (`ICLR 2024`)
- **Kimi k1.5 Hygiene** — [Kimi k1.5: Scaling Reinforcement Learning with LLMs](https://arxiv.org/abs/2501.12599v4). *Kimi Team* (`arXiv:2501.12599, 2025`)
- **Skywork-OR1** — [Skywork Open Reasoner 1 Technical Report](https://arxiv.org/abs/2505.22312v2). *Jujie He et al.* (`arXiv:2505.22312, 2025`)
- **[POLARIS: A Post-Training Recipe for Scaling Reinforcement Learning on Advanced Reasoning Models](https://hkunlp.github.io/blog/2025/Polaris/)**. *Chenxin An et al.* (`HKU NLP Group Blog 2025`)
- **[Logic-RL: Unleashing LLM Reasoning with Rule-Based Reinforcement Learning](https://arxiv.org/abs/2502.14768)**. *Tian Xie et al.* (`arXiv:2502.14768, 2025`)
- **[Reasoning Gym: Reasoning Environments for Reinforcement Learning with Verifiable Rewards](https://proceedings.neurips.cc/paper_files/paper/2025/hash/528d56195a2c77c808494c86fa7c77ad-Abstract-Datasets_and_Benchmarks_Track.html)**. *Zafir Stojanovski et al.* (`NeurIPS 2025`)

#### Multi-Agent Gyms & Prior Caveats

- **[Training Software Engineering Agents and Verifiers with SWE-Gym](https://proceedings.mlr.press/v267/pan25g.html)**. *Jiayi Pan et al.* (`ICML 2025`)
- **[SWE-smith: Scaling Data for Software Engineering Agents](https://proceedings.neurips.cc/paper_files/paper/2025/hash/8b86cf5ace600c48fd188efbb8dedec8-Abstract-Datasets_and_Benchmarks_Track.html)**. *John Yang et al.* (`NeurIPS 2025`)
- **DeepSeek-V3.2 / V4.1** — [DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression](https://arxiv.org/abs/2609.19969). *DeepSeek-AI* (`arXiv:2609.19969, 2026`)
- **[Kimi K2: Open Agentic Intelligence](https://arxiv.org/abs/2507.20534v1)**. *Kimi Team* (`arXiv:2507.20534, 2025`)
- **GLM-5.3 Blind Verifier** — [GLM-5.3: Frontier Coding with Emergent Cyber Capabilities](https://z.ai/blog/glm-5.3). *Z.ai* (`2026`)
- **[WebSailor-V2: Bridging the Chasm to Proprietary Agents via Synthetic Data and Scalable Reinforcement Learning](https://arxiv.org/abs/2509.13305)**. *Kuan Li et al.* (`arXiv:2509.13305, 2025`)
- **1-Shot RLVR** — [Reinforcement Learning for Reasoning in Large Language Models with One Training Example](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b1ea3f93167c55f3fc2999b68a170ff3-Abstract-Conference.html). *Yiping Wang et al.* (`NeurIPS 2025`)
- **[Spurious Rewards: Rethinking Training Signals in RLVR](https://proceedings.mlr.press/v306/shao26d.html)**. *Rulin Shao et al.* (`ICML 2026`)

### Online Scheduling §5.3

#### Filtering, Prediction & Budgeting

- **DeepScaleR Staging** — [DeepScaleR: Surpassing O1-Preview with a 1.5B Model by Scaling RL](https://pretty-radio-b75.notion.site/DeepScaleR-Surpassing-O1-Preview-with-a-1-5B-Model-by-Scaling-RL-19681902c1468005bed8ca303013a4e2). *Michael Luo et al.* (`2025`)
- **DAPO Dynamic Sampling** — [DAPO: An Open-Source LLM Reinforcement Learning System at Scale](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a4277440d50f1f15d2cb4c14f7e0c0d2-Abstract-Conference.html). *Qiying Yu et al.* (`NeurIPS 2025`)
- **PLR** — [Prioritized Level Replay](https://proceedings.mlr.press/v139/jiang21b.html). *Minqi Jiang, Edward Grefenstette, Tim Rocktäschel* (`ICML 2021`)
- **GRESO** — [Act Only When It Pays: Efficient Reinforcement Learning for LLM Reasoning via Selective Rollouts](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b42fb82fc3ffb88b872c4714f093875d-Abstract-Conference.html). *Haizhong Zheng et al.* (`NeurIPS 2025`)
- **PCL** — [Prompt Curriculum Learning for Efficient LLM Post-Training](https://proceedings.iclr.cc/paper_files/paper/2026/hash/601b42cebb3650ddb075770e2a85f428-Abstract-Conference.html). *Zhaolin Gao et al.* (`ICLR 2026`)
- **[Knapsack RL: Compute-Efficient Reinforcement Learning via Heterogeneous Rollout Allocation](https://icml.cc/virtual/2026/poster/60948)**. *Ziniu Li et al.* (`ICML 2026`)
- **Guru Mixtures** — [Revisiting Reinforcement Learning for LLM Reasoning from a Cross-Domain Perspective](https://doi.org/10.52202/085713-4479). *Zhoujun Cheng et al.* (`NeurIPS 2025`)
- **SEC Bandits** — [Self-Evolving Curriculum for LLM Reasoning](https://arxiv.org/abs/2505.14970). *Xiaoyin Chen et al.* (`Conference on Language Modeling 2026`)
- **[Curriculum Learning](https://doi.org/10.1145/1553374.1553380)**. *Yoshua Bengio et al.* (`ICML 2009`)
- **[Automated Curriculum Learning for Neural Networks](https://proceedings.mlr.press/v70/graves17a.html)**. *Alex Graves et al.* (`ICML 2017`)
- **Goal GAN** — [Automatic Goal Generation for Reinforcement Learning Agents](https://arxiv.org/abs/1705.06366). *Carlos Florensa et al.* (`ICML 2018`)

### Policy-Generated Self-Play §5.4

#### Executor-Verified vs. Pseudo-Label

- **[Intrinsic Motivation and Automatic Curricula via Asymmetric Self-Play](https://arxiv.org/abs/1703.05407)**. *Sainbayar Sukhbaatar et al.* (`ICLR 2018`)
- **[Paired Open-Ended Trailblazer (POET): Endlessly Generating Increasingly Complex and Diverse Learning Environments and Their Solutions](https://arxiv.org/abs/1901.01753)**. *Rui Wang et al.* (`arXiv:1901.01753, 2019`)
- **PAIRED** — [Emergent Complexity and Zero-shot Transfer via Unsupervised Environment Design](https://arxiv.org/abs/2012.02096). *Michael Dennis et al.* (`NeurIPS 2020`)
- **[Absolute Zero: Reinforced Self-play Reasoning with Zero Data](https://arxiv.org/abs/2505.03335)**. *Andrew Zhao et al.* (`arXiv:2505.03335, 2025`)
- **AlphaProof** — [Olympiad-Level Formal Mathematical Reasoning with Reinforcement Learning](https://doi.org/10.1038/s41586-025-09833-y). *Thomas Hubert et al.* (`Nature 2025`)
- **[SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2506.24119)**. *Bo Liu et al.* (`ICLR 2026`)
- **[R-Zero: Self-Evolving Reasoning LLM from Zero Data](https://arxiv.org/abs/2508.05004)**. *Chengsong Huang et al.* (`arXiv:2508.05004, 2025`)

<p align="right"><a href="#readme-top">↑ Back to Top</a></p>

---

<a id="sec-6"></a>

## 🏗️ Long-Horizon Systems, Off-Policy Correction & RL Stacks (Sec. 6)

<p align="center">
  <img src="assets/taxonomy_sec6_systems.png" width="96%" alt="Taxonomy of harness consistency, off-policy drift correction, and Agentic RL stacks" />
</p>

<p align="center">
  <img src="assets/mech_sec6_offpolicy.png" width="96%" alt="Mapping of off-policy drift remedies onto the three-factor ratio decomposition and two Taylor conditions" />
</p>

### Open-Source Agentic RL Infrastructure Comparison

| Framework | Core Systems Abstraction | Actor–Learner Scheduling | Multi-Turn / Harness Interface | Paper / Link |
| :--- | :--- | :--- | :--- | :--- |
| **verl (HybridFlow)** | 3D-HybridEngine (`FSDP`/`Megatron` + `vLLM`/`SGLang`) | Co-located sync & async decoupled | Multi-turn tool & sandbox plugins | [EuroSys 2025](https://arxiv.org/abs/2409.19256) |
| **OpenRLHF** | Ray distributed actor–critic & vLLM workers | Sync & hybrid Ray scheduling | Modular reward / tool hooks | [arXiv:2405.11143](https://arxiv.org/abs/2405.11143) |
| **AReaL** | Fully decoupled async rollout & trainer clusters | Asynchronous ($d_{\max}$-capped + TIS) | Native agentic multi-turn loop | [arXiv:2505.24298](https://arxiv.org/abs/2505.24298) |
| **Agent Lightning** | Decoupled sidecar tracing over unmodified harnesses | Fully asynchronous rollout store | Zero-invasion LangChain / AutoGen / OpenAI SDK | [arXiv:2508.03680](https://arxiv.org/abs/2508.03680) |
| **SkyRL-Agent** | Containerized multi-turn gym + async RL runtime | Async batched multi-turn workers | SWE / bash / browser Docker harness | [arXiv:2511.16108](https://arxiv.org/abs/2511.16108) |
| **GEM** | Gym-style vectorized environment suite for LLM RL | Sync & async `REINFORCE+ReBN` | Standardized `reset/step` multi-turn API | [arXiv:2510.01051](https://arxiv.org/abs/2510.01051) |
| **slime** | Megatron-LM + SGLang native post-training stack | Disaggregated async MoE training | Custom rollout & prefix-cache workflows | [GitHub](https://github.com/THUDM/slime) |


### State & Harness Consistency §6.1

#### Masking, Pruning & Invariance

- **Search-R1 Masking** — [Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning](https://arxiv.org/abs/2503.09516). *Bowen Jin et al.* (`Conference on Language Modeling 2025`)
- **SWE-agent ACI** — [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://doi.org/10.52202/079017-1601). *John Yang et al.* (`NeurIPS 2024`)
- **DeepSeek-V3.2 Pruning** — [DeepSeek-V3.2: Pushing the Frontier of Open Large Language Models](https://arxiv.org/abs/2512.02556v1). *DeepSeek-AI* (`arXiv:2512.02556, 2025`)
- **Kimi K3 Modular Harness** — [Kimi K3: Open Frontier Intelligence](https://arxiv.org/abs/2607.24653). *Kimi Team* (`arXiv:2607.24653, 2026`)
- **DeepSeek-V4.1 Multi-Harness** — [DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression](https://arxiv.org/abs/2609.19969). *DeepSeek-AI* (`arXiv:2609.19969, 2026`)

### Async Rollout & Local Debiasing §6.2–§6.3

#### Disaggregation & Mismatch Sources

- **Kimi k1.5 Partial Rollout** — [Kimi k1.5: Scaling Reinforcement Learning with LLMs](https://arxiv.org/abs/2501.12599v4). *Kimi Team* (`arXiv:2501.12599, 2025`)
- **[AReaL: A Large-Scale Asynchronous Reinforcement Learning System for Language Reasoning](https://doi.org/10.52202/085713-1218)**. *Wei Fu et al.* (`NeurIPS 2025`)
- **[Magistral](https://arxiv.org/abs/2506.10910v1)**. *Mistral-AI* (`arXiv:2506.10910, 2025`)
- **GLM-4.5 FP8** — [GLM-4.5: Agentic, Reasoning, and Coding (ARC) Foundation Models](https://arxiv.org/abs/2508.06471v1). *GLM-4.5 Team* (`arXiv:2508.06471, 2025`)
- **[INTELLECT-3: Technical Report](https://arxiv.org/abs/2512.16144v1)**. *Prime Intellect Team* (`arXiv:2512.16144, 2025`)

#### Condition 1: Single-Step Unbiased

- **Decoupled PPO** — [Batch Size-Invariance for Policy Optimization](https://arxiv.org/abs/2110.00641). *Jacob Hilton, Karl Cobbe, John Schulman* (`NeurIPS 2022`)
- **MiniRL** — [Stabilizing Reinforcement Learning with LLMs: Formulation and Practices](https://arxiv.org/abs/2512.01374). *Chujie Zheng et al.* (`arXiv:2512.01374, 2025`)
- **TIS** — [Your Efficient RL Framework Secretly Brings You Off-Policy RL Training](https://fengyao.notion.site/off-policy-rl). *Feng Yao et al.* (`2025`)
- **[Score Centering Stabilizes Off-policy Reinforcement Learning](https://arxiv.org/abs/2609.20807)**. *Martin Marek & Max Ryabinin* (`arXiv:2609.20807, 2026`)

### Prefix Control & Open Stacks §6.3–§6.4

#### Condition 2: Source & Seq. Gate

- **MiniMax-M1 FP32 Head** — [MiniMax-M1: Scaling Test-Time Compute Efficiently with Lightning Attention](https://arxiv.org/abs/2506.13585v1). *MiniMax* (`arXiv:2506.13585, 2025`)
- **R3 Routing Replay** — [Stabilizing MoE Reinforcement Learning by Aligning Training and Inference Routers](https://arxiv.org/abs/2510.11370). *Wenhan Ma et al.* (`arXiv:2510.11370, 2025`)
- **DeepSeek-V3.2 Keep Routing** — [DeepSeek-V3.2: Pushing the Frontier of Open Large Language Models](https://arxiv.org/abs/2512.02556v1). *DeepSeek-AI* (`arXiv:2512.02556, 2025`)
- **[FlashREINFORCE: Critic-Free Single-Rollout Asynchronous RL for Agentic Language Models](https://yifzhang.com/blog/FlashREINFORCE/FlashREINFORCE.pdf)**. *Jian Hu et al.* (`2026`)

#### Open-Source Agentic RL Stacks

- **verl / HybridFlow** — [HybridFlow: A Flexible and Efficient RLHF Framework](https://arxiv.org/abs/2409.19256). *Guangming Sheng et al.* (`Proceedings of the Twentieth European Conference on Computer Systems (EuroSys) 2025`)
- **[OpenRLHF: An Easy-to-use, Scalable and High-performance RLHF Framework](https://arxiv.org/abs/2501.03262)**. *Jian Hu et al.* (`arXiv:2501.03262, 2025`)
- **[AReaL: A Large-Scale Asynchronous Reinforcement Learning System for Language Reasoning](https://doi.org/10.52202/085713-1218)**. *Wei Fu et al.* (`NeurIPS 2025`)
- **[Agent Lightning: Train ANY AI Agents with Reinforcement Learning](https://arxiv.org/abs/2508.03680)**. *Xufang Luo et al.* (`arXiv:2508.03680, 2025`)
- **[SkyRL-Agent: Efficient RL Training for Multi-turn LLM Agent](https://arxiv.org/abs/2511.16108)**. *Shiyi Cao et al.* (`arXiv:2511.16108, 2025`)
- **[GEM: A Gym for Agentic LLMs](https://arxiv.org/abs/2510.01051)**. *Zichen Liu et al.* (`arXiv:2510.01051, 2025`)

<p align="right"><a href="#readme-top">↑ Back to Top</a></p>

---

<a id="sec-7"></a>

## 🔬 On-Policy Distillation & Online Self-Training (Sec. 7)

<p align="center">
  <img src="assets/taxonomy_sec7_opd.png" width="96%" alt="Taxonomy of on-policy distillation, generalized teachers, RL-OPD synergy, and online self-training" />
</p>

<p align="center">
  <img src="assets/mech_sec7_opd_synergy.png" width="96%" alt="Comparison of OPD divergence geometry, RL-OPD sign-control synergy, and ReVuE Acquire-Read-Ground reflection" />
</p>

### Foundations & Objectives §7.1–§7.2

#### Origins, Divergence & Vocabulary Scale

- **DAgger** — [A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning](https://arxiv.org/abs/1011.0686). *Stéphane Ross, Geoffrey Gordon, Drew Bagnell* (`AISTATS 2011`)
- **[RL's Razor: Why Online Reinforcement Learning Forgets Less](https://arxiv.org/abs/2509.04259)**. *Idan Shenfeld, Jyothish Pari, Pulkit Agrawal* (`ICLR 2026`)
- **[Retaining by Doing: The Role of On-Policy Data in Mitigating Forgetting](https://arxiv.org/abs/2510.18874v3)**. *Howard Chen et al.* (`arXiv:2510.18874, 2025`)
- **[MiniLLM: Knowledge Distillation of Large Language Models](https://arxiv.org/abs/2306.08543)**. *Yuxian Gu et al.* (`ICLR 2024`)
- **GKD** — [On-Policy Distillation of Language Models: Learning from Self-Generated Mistakes](https://arxiv.org/abs/2306.13649). *Rishabh Agarwal et al.* (`ICLR 2024`)
- **OPD** — [On-Policy Distillation](https://thinkingmachines.ai/blog/on-policy-distillation/). *Kevin Lu & Thinking Machines Lab* (`2025`)
- **[Qwen3 Technical Report](https://arxiv.org/abs/2505.09388v1)**. *An Yang et al.* (`arXiv:2505.09388, 2025`)
- **[Decoupling KL and Trajectories: A Unified Perspective for SFT, DAgger, Offline RL, and OPD in LLM Distillation](https://arxiv.org/abs/2605.16826)**. *Anhao Zhao et al.* (`arXiv:2605.16826, 2026`)
- **DeepSeek-V4 Full-Vocab** — [DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence](https://arxiv.org/abs/2606.19348). *DeepSeek-AI* (`arXiv:2606.19348, 2026`)

### Reliability & Long-Horizon §7.3

#### Prerequisites & Coverage Laws

- **Rethinking OPD I** — [Rethinking On-Policy Distillation of Large Language Models: Phenomenology, Mechanism, and Recipe](https://arxiv.org/abs/2604.13016v2). *Yaxuan Li et al.* (`arXiv:2604.13016, 2026`)
- **G-OPD Base Anchor** — [Learning beyond Teacher: Generalized On-Policy Distillation with Reward Extrapolation](https://arxiv.org/abs/2602.12125v2). *Wenkai Yang et al.* (`arXiv:2602.12125, 2026`)
- **One-Shot OPD** — [Rethinking On-Policy Distillation of Large Language Models II: One Training Example](https://arxiv.org/abs/2609.04172v1). *Zixuan Fu et al.* (`arXiv:2609.04172, 2026`)

#### Multi-Turn Drift Governance ($t^*$)

- **[SAGE-OPD: Selective Agent-Guided Intervention for Multi-Turn On-Policy Distillation](https://arxiv.org/abs/2606.19659)**. *Yuhang Zhou et al.* (`arXiv:2606.19659, 2026`)
- **[KAT-Coder-V2.5 Technical Report](https://arxiv.org/abs/2607.05471)**. *KwaiKAT Team* (`arXiv:2607.05471, 2026`)
- **STRIDE** — [Know When to Stop, Where to Restart: Accelerating Multi-Turn Agentic On-Policy Distillation](https://arxiv.org/abs/2609.14636). *Zhiyu Gui et al.* (`arXiv:2609.14636, 2026`)
- **GC-OPD** — [Graph-Conditioned On-Policy Agent Distillation from Off-the-Shelf Teachers](https://arxiv.org/abs/2609.37522). *Xiaohan Yi et al.* (`arXiv:2609.37522, 2026`)

### Generalized Teachers §7.4

#### Multi-Expert Consolidation

- **MOPD** — [MiMo-V2-Flash Technical Report](https://arxiv.org/abs/2601.02780v2). *LLM-Core Xiaomi* (`arXiv:2601.02780, 2026`)
- **[DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence](https://arxiv.org/abs/2606.19348)**. *DeepSeek-AI* (`arXiv:2606.19348, 2026`)
- **GLM-5 Cross-Stage** — [GLM-5: from Vibe Coding to Agentic Engineering](https://arxiv.org/abs/2602.15763). *GLM-5 Team* (`arXiv:2602.15763, 2026`)
- **ExOPD (λ>1)** — [Learning beyond Teacher: Generalized On-Policy Distillation with Reward Extrapolation](https://arxiv.org/abs/2602.12125v2). *Wenkai Yang et al.* (`arXiv:2602.12125, 2026`)

#### Privileged Self- & Negative Controls

- **OPSD** — [Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models](https://arxiv.org/abs/2601.18734v3). *Siyan Zhao et al.* (`arXiv:2601.18734, 2026`)
- **SDFT** — [Self-Distillation Enables Continual Learning](https://arxiv.org/abs/2601.19897). *Idan Shenfeld et al.* (`ICML 2026`)
- **Leakage Analysis** — [Rethinking On-Policy Self-Distillation for Thinking Models](https://arxiv.org/abs/2607.05184). *Simran Kaur et al.* (`arXiv:2607.05184, 2026`)
- **[OPD-V: Visual On-Policy Self-Distillation with Modality Balance](https://arxiv.org/abs/2608.05131)**. *Aniri et al.* (`arXiv:2608.05131, 2026`)
- **VCSD** — [Visual Contrastive Self-Distillation](https://arxiv.org/abs/2607.21556). *Yijun Liang et al.* (`arXiv:2607.21556, 2026`)
- **S-OPD** — [Is Better Teacher Supervision Enough? Unlocking Student-side Learning in Multimodal On-Policy Distillation](https://arxiv.org/abs/2609.39120). *Siyuan Liu et al.* (`arXiv:2609.39120, 2026`)
- **ReVuE** — [On-Policy Visual Evidence Distillation](https://arxiv.org/abs/2609.36838v1). *Shaohang Wei et al.* (`arXiv:2609.36838, 2026`)

### OPD + RL Synergy §7.5

#### Additive, Routed & Decoupled

- **[KDRL: Post-Training Reasoning LLMs via Unified Knowledge Distillation and Reinforcement Learning](https://arxiv.org/abs/2506.02208)**. *Hongling Xu et al.* (`arXiv:2506.02208, 2025`)
- **SDAR** — [Self-Distilled Agentic Reinforcement Learning](https://arxiv.org/abs/2605.15155). *Zhengxi Lu et al.* (`arXiv:2605.15155, 2026`)
- **SDPO** — [Reinforcement Learning via Self-Distillation](https://arxiv.org/abs/2601.20802v2). *Jonas Hübotter et al.* (`arXiv:2601.20802, 2026`)
- **SRPO Routing** — [Unifying Group-Relative and Self-Distillation Policy Optimization via Sample Routing](https://arxiv.org/abs/2604.02288). *Gengsheng Li et al.* (`arXiv:2604.02288, 2026`)
- **[MultiAgent-OPD: End-to-End Training of Hierarchical Multi-Agent Systems with On-Policy Distillation](https://arxiv.org/abs/2610.23234)**. *Yuhan Sun et al.* (`arXiv:2610.23234, 2026`)
- **RLSD** — [Self-Distilled RLVR](https://arxiv.org/abs/2604.03128v2). *Chenxu Yang et al.* (`arXiv:2604.03128, 2026`)
- **OPDVR** — [On-policy Distillation with Verifiable Reward](https://arxiv.org/abs/2608.24696). *Wenze Lin et al.* (`arXiv:2608.24696, 2026`)

### Online SFT Self-Training §7.6

#### Rejection Sampling & EM Limits

- **[STaR: Bootstrapping Reasoning With Reasoning](https://arxiv.org/abs/2203.14465)**. *Eric Zelikman et al.* (`NeurIPS 2022`)
- **RFT** — [Scaling Relationship on Learning Mathematical Reasoning with Large Language Models](https://arxiv.org/abs/2308.01825). *Zheng Yuan et al.* (`arXiv:2308.01825, 2023`)
- **ReST-EM** — [Beyond Human Data: Scaling Self-Training for Problem-Solving with Language Models](https://arxiv.org/abs/2312.06585v4). *Avi Singh et al.* (`TMLR 2024`)
- **DeepSeek-R1 Bridge** — [DeepSeek-R1 Incentivizes Reasoning in LLMs through Reinforcement Learning](https://www.nature.com/articles/s41586-025-09422-z). *DeepSeek-AI* (`Nature 2025`)
- **RAFT++** — [A Minimalist Approach to LLM Reasoning: from Rejection Sampling to Reinforce](https://arxiv.org/abs/2504.11343). *Wei Xiong et al.* (`arXiv:2504.11343, 2025`)
- **[DART-Math: Difficulty-Aware Rejection Tuning for Mathematical Problem-Solving](https://arxiv.org/abs/2407.13690)**. *Yuxuan Tong et al.* (`NeurIPS 2024`)
- **[SAPD: Learning from Agent Experience without Environment Interaction](https://arxiv.org/abs/2610.27847)**. *Juncheng Diao et al.* (`arXiv:2610.27847, 2026`)

<p align="right"><a href="#readme-top">↑ Back to Top</a></p>

---

<a id="sec-8"></a>

## 🧪 Agentic RL Gyms & Certification Benchmarks (Sec. 8)

| Benchmark / Gym | Domain | Verification Environment | Paper |
| :--- | :--- | :--- | :--- |
| **SWE-Gym** | Software Engineering | Executable Docker repos + pytest unit-test suites | [ICML 2025](https://proceedings.mlr.press/v267/pan25g.html) |
| **Terminal-Bench 2.0** | CLI & DevOps | Containerized multi-step shell, build & debugging tasks | [arXiv:2601.11868, 2026](https://arxiv.org/abs/2601.11868) |
| **KernelBench** | GPU Systems / CUDA | Correctness + wall-clock speedup on real PyTorch/CUDA kernels | [arXiv:2502.10517, 2025](https://arxiv.org/abs/2502.10517) |
| **WebArena** | Live Web | Self-hosted e-commerce, GitLab, Reddit, and CMS web apps | [ICLR 2024](https://arxiv.org/abs/2307.13854) |
| **BrowseComp** | Deep Web Search | Hard-to-find, easy-to-verify multi-hop web research queries | [arXiv:2504.12516, 2025](https://arxiv.org/abs/2504.12516) |
| **BrowseComp-Plus** | Controlled Web Search | Fixed reproducible search corpus decoupling retrieval vs. reasoning | [arXiv:2508.06600, 2025](https://arxiv.org/abs/2508.06600) |
| **OSWorld** | Desktop OS GUI | Live Ubuntu/Windows/macOS desktop workflows across real apps | [NeurIPS 2024](https://arxiv.org/abs/2404.07972) |
| **AndroidWorld** | Mobile OS GUI | Dynamic parameterized Android emulator tasks | [ICLR 2025](https://arxiv.org/abs/2405.14573) |
| **AppWorld** | Multi-App APIs | 457 executable APIs across 9 simulated everyday apps | [ACL 2024](https://arxiv.org/abs/2407.18901) |
| **τ-bench** | Tool–User–Policy | Simulated LLM user + database state + domain compliance rules | [ICLR 2025](https://arxiv.org/abs/2406.12045) |
| **τ²-bench** | Dual-Control Agents | Both agent and user manipulate shared environment state | [arXiv:2506.07982, 2025](https://arxiv.org/abs/2506.07982) |
| **MLE-bench** | ML Engineering | 75 real Kaggle competitions evaluated via medal thresholds | [ICLR 2025](https://arxiv.org/abs/2410.07095) |
| **PaperBench** | Autonomous Research | End-to-end reproduction of frontier ICML papers from scratch | [arXiv:2504.01848, 2025](https://arxiv.org/abs/2504.01848) |

### Full Benchmark Paper List

- **[Training Software Engineering Agents and Verifiers with SWE-Gym](https://proceedings.mlr.press/v267/pan25g.html)**. *Jiayi Pan et al.* (`ICML 2025`)
- **Terminal-Bench 2.0** — [Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces](https://arxiv.org/abs/2601.11868). *Mike A. Merrill et al.* (`arXiv:2601.11868, 2026`)
- **[KernelBench: Can LLMs Write Efficient GPU Kernels?](https://arxiv.org/abs/2502.10517)**. *Anne Ouyang et al.* (`arXiv:2502.10517, 2025`)
- **[WebArena: A Realistic Web Environment for Building Autonomous Agents](https://arxiv.org/abs/2307.13854)**. *Shuyan Zhou et al.* (`ICLR 2024`)
- **[BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents](https://arxiv.org/abs/2504.12516)**. *Jason Wei et al.* (`arXiv:2504.12516, 2025`)
- **[BrowseComp-Plus: A More Fair and Transparent Evaluation Benchmark of Deep-Research Agent](https://arxiv.org/abs/2508.06600)**. *Zijian Chen et al.* (`arXiv:2508.06600, 2025`)
- **[OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments](https://arxiv.org/abs/2404.07972)**. *Tianbao Xie et al.* (`NeurIPS 2024`)
- **[AndroidWorld: A Dynamic Benchmarking Environment for Autonomous Agents](https://arxiv.org/abs/2405.14573)**. *Christopher Rawles et al.* (`ICLR 2025`)
- **[AppWorld: A Controllable World of Apps and People for Benchmarking Interactive Coding Agents](https://arxiv.org/abs/2407.18901)**. *Harsh Trivedi et al.* (`ACL 2024`)
- **[τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045)**. *Shunyu Yao et al.* (`ICLR 2025`)
- **[τ²-Bench: Evaluating Conversational Agents in a Dual-Control Environment](https://arxiv.org/abs/2506.07982)**. *Victor Barres et al.* (`arXiv:2506.07982, 2025`)
- **[MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering](https://arxiv.org/abs/2410.07095)**. *Jun Shern Chan et al.* (`ICLR 2025`)
- **[PaperBench: Evaluating AI's Ability to Replicate AI Research](https://arxiv.org/abs/2504.01848)**. *Giulio Starace et al.* (`arXiv:2504.01848, 2025`)

<p align="right"><a href="#readme-top">↑ Back to Top</a></p>

---

<a id="sec-9"></a>

## 🔭 Six Open Structural Challenges (Sec. 9)

1. **Long-horizon credit assignment without inviting obfuscated reward hacking** — designing non-gameable step-level credit across 50–100+ turn agent loops without pushing models to hide exploits from CoT monitors.
2. **Crossing the zero-pass-rate barrier without privileged information leakage** — unlocking $p_\theta(x) \to 0$ prompts without external super-teachers or test-time shortcut leakage, while accelerating student absorption inside OPD's *"data-abundant, algorithm-starved"* regime.
3. **Cross-objective forward learnability during multi-capability consolidation** — moving beyond retrospective forgetting scores to preserve *effective rewardable support* for future heterogeneous verifiers ([Wei et al., 2026](https://arxiv.org/abs/2608.00220)).
4. **Joint co-optimization of memory, harnesses, and model weights** — uniting inner-loop weight RL with outer-loop harness/memory code evolution without Goodhart instability.
5. **Scalable, tamper-resistant verification beyond closed STEM and code sandboxes** — extending verifiable on-policy loops to open-ended scientific discovery, long-term codebase maintainability, alignment, and real-world robotics.
6. **Prefix-level occupancy theory for asynchronous distributed systems** — moving beyond single-step local corrections (TIS, Score Centering) and trajectory discarding (FlashREINFORCE) toward low-variance multi-turn occupancy estimators.

<p align="right"><a href="#readme-top">↑ Back to Top</a></p>

---

<a id="contributing"></a>

## 🤝 Contributing

We warmly welcome community pull requests! If we missed an influential paper, open-source Agentic RL framework, or verifiable gym—or if you want to share your new work on on-policy RL, off-policy correction, or on-policy distillation—please see [`CONTRIBUTING.md`](CONTRIBUTING.md) or open an issue/PR.

---

## 📚 Citation

If you find this survey, repository, or interactive visual companion helpful for your research, please consider citing:

```bibtex
@misc{wei2026onpolicysurvey,
  title        = {On-Policy Post-Training for Reasoning and Agentic LLMs: Experience, Supervision, and Optimization},
  author       = {Shaohang Wei},
  year         = {2026},
  howpublished = {\url{https://sylvain-wei.github.io/blog/on-policy-optimization/}},
  note         = {Comprehensive Survey Preprint and Awesome Repository: https://github.com/sylvain-wei/awesome-on-policy-post-training}
}
```

---

## ⭐ Star History

<a href="https://star-history.com/#sylvain-wei/awesome-on-policy-post-training&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=sylvain-wei/awesome-on-policy-post-training&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=sylvain-wei/awesome-on-policy-post-training&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=sylvain-wei/awesome-on-policy-post-training&type=Date" width="760" />
  </picture>
</a>

---

<div align="center">
  Maintained with care by <a href="https://sylvain-wei.github.io/">Shaohang Wei</a> · Licensed under the <a href="LICENSE">MIT License</a>.
</div>
