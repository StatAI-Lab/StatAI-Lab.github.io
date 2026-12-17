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
A proof can reach the right conclusion even when a step relies on an unstated assumption. With [StatEval](https://statai-lab.github.io/StatEval.github.io/), we examine how **large language models (LLMs)** justify each step and how to assess different proofs of the same result. [DataSciEval](https://huggingface.co/spaces/StatAILab/DataSciEval) brings a similar question to data analysis. We look at whether the method fits the data, whether the code implements it, and whether the results support the conclusion.

We also study where researchers might guide an AI agent during an analysis (Liu et al., [*JASA* 2026](/assets/publications/JASA2026.pdf)). In [StatProver](https://huggingface.co/spaces/StatAILab/StatProver), our **AI for Science (AI4S)** project, a researcher can review assumptions and revise a proof outline before the agent develops the argument in detail.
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
Two policies may have the same average return, yet one may lead to poor outcomes more often. In **distributional reinforcement learning**, we use quantiles to describe a range of possible returns. We study how to keep these estimates in order (Zhou et al., [*NeurIPS* 2020](/assets/publications/NeurIPS-2020.pdf)), how to use them to guide exploration (Zhou et al., [*IJCAI* 2021](/assets/publications/IJCAI21.pdf)), and how estimation errors accumulate as an agent learns (Kuang et al., [*ICML* 2023](/assets/publications/ICML2023a.pdf)).

Evaluating a new policy from past decisions raises another question. What if an unrecorded factor influenced both the action and its outcome? We study this problem by modeling how hidden factors vary across individuals and over time (Yu et al., [*NeurIPS* 2024](/assets/publications/NIPS2024.pdf)) and analyzing how the length of a decision sequence affects estimation error (Kuang et al., [*NeurIPS* 2025](/assets/publications/NIPS2025.pdf)).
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
When a driver takes a passenger across town, the trip meets a request in one neighborhood and changes the supply of drivers in another. To study how these local decisions shape a **two-sided market**, we use graphs to measure gaps between supply and demand (Zhou et al., [*JASA* 2021](/assets/publications/JASA2021.pdf)) and model how requests between neighborhoods vary over time (Yang et al., [*JCGS* 2026](https://doi.org/10.1080/10618600.2026.2618112)).

These patterns inform our work on dispatch policies that account for both driver earnings and the distribution of available drivers (Zhou et al., [*ICDM* 2021](/assets/publications/ICDM2021.pdf)). To compare policies in experiments, we study how to assign treatments over time when an earlier decision can affect later outcomes (Li et al., [*NeurIPS* 2023](/assets/publications/NeurIPS2023b.pdf)).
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
A model’s prediction can change when a single observation is added to its training data. We use **influence measures** to study which observations matter most for predictions on new data (Yu et al., [*ICLR* 2025](/assets/publications/ICLR2025.pdf)). When observations are related, as they often are in a sequence of decisions, we derive bounds on prediction error that account for this dependence (Feng et al., [*JMLR* 2023](/assets/publications/JMLR2023.pdf)).

Sometimes the practical concern is how poorly a decision might turn out. We study how to estimate the lower tail of the return distribution from historical data and use it to compare policies under unfavorable conditions (Bai et al., [*IEEE TNNLS* 2024](/assets/publications/Monotonic_Quantile_Network_for_Worst-Case_Offline_Reinforcement_Learning.pdf)).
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
In a network survey, some groups may be less likely to respond than others. If we learn only from respondents, the patterns we find may say little about the rest of the network. We study how to account for this **nonresponse** by modeling the relationships between people alongside the process that determines whose labels we observe (Zhou et al., [*NeurIPS* 2019](/assets/publications/NeurIPS-2019.pdf)).

We also ask what we can learn from the connections alone. In our work on **directional diffusion**, we use the structure of a graph to guide how noise is added during training and examine which features of the network the resulting representations retain (Yang et al., [*NeurIPS* 2023](/assets/publications/NeurIPS2023a.pdf)).
{% endcapture %}

{%
  include feature.html
  text=graph_text
  image="images/research/graph-network-analysis.jpg"
  image_alt="Colored nodes represent entities and the edges between them represent relationships"
  image_fit="contain"
%}

[View all publications →](/projects/)
