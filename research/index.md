---
title: Research
nav:
  order: 1
  tooltip: Research areas, projects, and publications
---

# Research

Our research centers on how we learn from data and make decisions under uncertainty. We draw on statistical theory to understand how AI systems learn, what assumptions shape their predictions, and when those predictions are reliable. In turn, we explore how AI can help researchers examine assumptions, develop statistical arguments, and interpret evidence.

{% include section.html %}

## AI for Science

{% capture ai_text %}
We develop benchmarks, evaluation frameworks, and agentic AI systems to advance scientific reasoning and statistical discovery.
A major focus is rigorous, process-aware evaluation of large language models (LLMs) and AI agents across statistics and data science. We built [StatEval](https://statai-lab.github.io/StatEval.github.io/) to assess foundational knowledge and research-level theorem proving (Lu et al., [*arXiv* 2025](https://arxiv.org/abs/2510.09517)), and jointly developed [DataSciEval](https://huggingface.co/spaces/StatAILab/DataSciEval) with PolyU to evaluate theoretical reasoning alongside real-world data analysis.
Beyond benchmarking, our work includes [StatProver](https://huggingface.co/spaces/StatAILab/StatProver), an automated statistical proof assistant that helps clarify problems, retrieve relevant references, outline proof steps, and draft formal proofs.
{% endcapture %}

{%
  include feature.html
  text=ai_text
  image="images/research/ai-for-statistics.jpg"
  image_alt="A computer chip, a laboratory flask, and a statistical distribution illustrate AI for scientific research"
  image_fit="contain"
%}

{% include section.html %}

## Methodology and Theory of Reinforcement Learning

{% capture rl_text %}
We develop statistical theory and methodology for reinforcement learning (RL) and sequential decision-making.
A major focus is Distributional Reinforcement Learning (DRL), which models the full distribution of returns. We have developed principled techniques to address key DRL challenges, including non-crossing quantile regression (Zhou et al., [*NeurIPS* 2020](/assets/publications/NeurIPS-2020.pdf)), variance control (Kuang et al., [*ICML* 2023](/assets/publications/ICML2023a.pdf)), and adversarial distributional learning (Sui et al., [*ICML* 2023](/assets/publications/ICML2023b.pdf)).
Beyond DRL, our work advances Off-Policy Evaluation (OPE) via deep quantile process regression (Kuang et al., [*JASA* 2026](/assets/publications/JASA2026a.pdf)) and causal deconfounding in confounded MDPs and POMDPs (Yu et al., [*NeurIPS* 2024](/assets/publications/NIPS2024.pdf) and Kuang et al., [*NeurIPS* 2025](/assets/publications/NIPS2025.pdf)). We also study robust trust-region policy optimization (Shi et al., [*JASA* 2024](/assets/publications/JASA2024.pdf)) and analyze deep nonparametric regression with dependent RL data (Feng et al., [*JMLR* 2023](/assets/publications/JMLR2023.pdf)).
{% endcapture %}

{%
  include feature.html
  text=rl_text
  image="images/research/rl-methodology-theory.jpg"
  image_alt="An agent takes an action and receives a reward and a new state from its environment"
  image_fit="contain"
%}

{% include section.html %}

## Two-Sided Market and Spatio-temporal System

{% capture market_text %}
We develop statistical models, decision algorithms, and experimental methods for dynamic two-sided markets and spatio-temporal systems.
A major focus is modeling and optimizing supply–demand dynamics on ride-sourcing platforms, including graph-based equilibrium metrics (Zhou et al., [*JASA* 2021](/assets/publications/JASA2021.pdf)), fine-grained spatio-temporal prediction of origin–destination matrices (Yang et al., [*JCGS* 2026](https://doi.org/10.1080/10618600.2026.2618112)), and multi-objective distributional reinforcement learning for large-scale order dispatching (Zhou et al., [*ICDM* 2021](/assets/publications/ICDM2021.pdf)).
Beyond spatio-temporal modeling and matching, our work advances A/B testing and policy evaluation in marketplace settings through global average treatment effect estimation from aggregate data (Yu et al., [*STAI-X* 2026](/assets/publications/119_Global_Average_Treatment_E.pdf)) and optimal treatment allocation in sequential decision-making (Li et al., [*NeurIPS* 2023](/assets/publications/NeurIPS2023b.pdf)). We also study constrained multi-dimensional policy optimization for short-video recommendation with MDP2 Forest (Yu et al., [*KDD* 2022](/assets/publications/MDP2Forest.pdf)).
{% endcapture %}

{%
  include feature.html
  text=market_text
  image="images/research/two-sided-market.jpg"
  image_alt="A platform connects service providers and customers across locations"
  image_fit="contain"
%}

{% include section.html %}

## Uncertainty Quantification of AI Systems

{% capture uncertainty_text %}
We develop statistically grounded methods to quantify uncertainty, assess reliability, and diagnose sensitivity in modern AI systems.
A major focus is trustworthy large language models (LLMs), where we have developed variance-aware reward modeling with anchor guidance to account for reward uncertainty (Fang et al., [*STAI-X* 2026](/assets/publications/44_Variance_aware_Reward_Model.pdf)) and systematic frameworks for uncovering model vulnerabilities (Dai et al., [*EACL* 2026](/assets/publications/2026.eacl-long.161.pdf)).
Beyond LLMs, we use statistical influence measures to diagnose fragile states, architectural instability, and sensitive parameters in distributional reinforcement learning (Sui et al., [*ICML* 2023](/assets/publications/ICML2023b.pdf)) and to enhance predictive performance in deep learning (Yu et al., [*ICLR* 2025](/assets/publications/ICLR2025.pdf)). Our work further extends uncertainty management to sequential decision-making through variance control in distributional reinforcement learning (Kuang et al., [*ICML* 2023](/assets/publications/ICML2023a.pdf)).
{% endcapture %}

{%
  include feature.html
  text=uncertainty_text
  image="images/research/uncertainty-quantification.jpg"
  image_alt="Prediction, confidence, model behavior, and error as aspects of uncertainty"
  image_fit="contain"
%}

{% include section.html %}

## Graph Representation Learning

{% capture graph_text %}
We develop statistical methods and generative models for complex graph and network data.
A major focus is unsupervised graph representation learning via diffusion models, where we proposed Directional Diffusion Models (DDM) using data-dependent, directional forward noise to accommodate anisotropic graph structures and avoid rapid signal-to-noise decay (Yang et al., [*NeurIPS* 2023](/assets/publications/NeurIPS2023a.pdf)).
In semi-supervised graph learning, we developed a joint modeling approach for nonignorable nonresponses (GNM) to address missing-not-at-random label bias within graph neural networks (Zhou et al., [*NeurIPS* 2019](/assets/publications/NeurIPS-2019.pdf)). Beyond representation learning and missing-data inference, our work applies graph-based equilibrium metrics (GEM) to evaluate dynamic supply–demand coherence on ride-sourcing platforms (Zhou et al., [*JASA* 2021](/assets/publications/JASA2021.pdf)).
{% endcapture %}

{%
  include feature.html
  text=graph_text
  image="images/research/graph-network-analysis.jpg"
  image_alt="Colored nodes represent entities and the edges between them represent relationships"
  image_fit="contain"
%}

[View all publications →](/projects/)
