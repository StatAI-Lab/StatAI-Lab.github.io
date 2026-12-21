---
title: Research
nav:
  order: 1
  tooltip: Research areas, projects, and publications
---

# Research

Our research centers on how we learn from data and make decisions under uncertainty. We draw on statistical theory to understand how AI systems learn, what assumptions shape their predictions, and when those predictions are reliable. In turn, we explore how AI can help researchers examine assumptions, develop statistical arguments, and interpret evidence.

{% include section.html %}

## LLM Benchmark and AI4S Agent

{% capture ai_text %}
We study how **large language models (LLMs)** reason about statistics and how researchers can guide AI agents through a proof or a data analysis.

With [StatEval](https://statai-lab.github.io/StatEval.github.io/), we examine whether each step of a proof follows from the stated assumptions, allowing for different ways to establish the same result. [DataSciEval](https://huggingface.co/spaces/StatAILab/DataSciEval) extends this approach to data analysis. We assess whether the chosen method fits the data, whether the code implements that method, and whether the results support the conclusions.

In [StatProver](https://huggingface.co/spaces/StatAILab/StatProver), our **AI for Science (AI4S)** project, researchers can clarify assumptions and revise a proposed proof outline before the agent develops the argument in detail.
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
We study how agents estimate future returns and evaluate new policies from past decisions.

We analyze how errors propagate in fitted Q-iteration with dependent data (Feng et al., [*JMLR* 2023](/assets/publications/JMLR2023.pdf)). In **distributional reinforcement learning**, we study how to prevent quantile crossing (Zhou et al., [*NeurIPS* 2020](/assets/publications/NeurIPS-2020.pdf)), guide exploration using quantiles (Zhou et al., [*IJCAI* 2021](/assets/publications/IJCAI21.pdf)), and control estimation variance (Kuang et al., [*ICML* 2023](/assets/publications/ICML2023a.pdf)).

For **off-policy evaluation**, we estimate return distributions using deep quantile process regression (Kuang et al., [*JASA* 2026](/assets/publications/JASA2026a.pdf)). We also model unobserved confounding across individuals and time (Yu et al., [*NeurIPS* 2024](/assets/publications/NIPS2024.pdf)) and examine how the decision horizon affects estimation error (Kuang et al., [*NeurIPS* 2025](/assets/publications/NIPS2025.pdf)).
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
In **two-sided markets**, we study how matching decisions affect the balance between supply and demand across locations and over time.

On a ride-hailing platform, a trip meets demand in one neighborhood and changes where a driver will be available for the next request. We use graphs to measure local gaps between supply and demand (Zhou et al., [*JASA* 2021](/assets/publications/JASA2021.pdf)) and forecast trips between neighborhoods (Yang et al., [*JCGS* 2026](https://doi.org/10.1080/10618600.2026.2618112)).

We use these patterns to design dispatch policies that account for driver earnings and future driver availability (Zhou et al., [*ICDM* 2021](/assets/publications/ICDM2021.pdf)). To compare policies in online experiments, we study how to assign treatments when earlier decisions can affect later outcomes (Li et al., [*NeurIPS* 2023](/assets/publications/NeurIPS2023b.pdf)).
{% endcapture %}

{%
  include feature.html
  text=market_text
  image="images/research/two-sided-market.jpg"
  image_alt="A platform connects service providers and customers across locations"
  image_fit="contain"
%}

{% include section.html %}

## Uncertainty Quantification

{% capture uncertainty_text %}
We study how the composition of a dataset affects the reliability of a model’s predictions and how to account for uncertainty when comparing decisions.

We use **influence measures** to estimate how adding or removing a training example might change a model’s performance on new data. This helps us identify which observations to retain and which additional examples might improve prediction (Yu et al., [*ICLR* 2025](/assets/publications/ICLR2025.pdf)). In distributional reinforcement learning, we use these measures to examine how sensitive a policy is to changes in state observations or policy parameters (Sui et al., [*ICML* 2023](/assets/publications/ICML2023b.pdf)). We also use first-order local influence to assess how sensitive large language models and vision-language models are to small changes in their inputs or parameters (Dai et al., [*EACL* 2026](/assets/publications/2026.eacl-long.161.pdf)).

In sequential decision problems, we also estimate the lower tail of the return distribution to compare how policies might perform under unfavorable conditions (Bai et al., [*IEEE TNNLS* 2024](/assets/publications/Monotonic_Quantile_Network_for_Worst-Case_Offline_Reinforcement_Learning.pdf)).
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
We study how to learn representations of nodes from their connections in a network, particularly when labels are scarce or the labeled nodes are unrepresentative.

In a network survey, for example, some groups may be less likely to respond than others. To account for this **nonresponse**, we jointly model the connections between people and the process that determines whose labels we observe (Zhou et al., [*NeurIPS* 2019](/assets/publications/NeurIPS-2019.pdf)).

We also explore what the network structure alone can tell us. Our **directional diffusion** models use that structure to guide how noise is added during training. We examine which features of the network the resulting representations retain (Yang et al., [*NeurIPS* 2023](/assets/publications/NeurIPS2023a.pdf)).
{% endcapture %}

{%
  include feature.html
  text=graph_text
  image="images/research/graph-network-analysis.jpg"
  image_alt="Colored nodes represent entities and the edges between them represent relationships"
  image_fit="contain"
%}

[View all publications →](/projects/)
