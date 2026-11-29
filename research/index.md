---
title: Research
nav:
  order: 1
  tooltip: Research projects and software
---

# {% include icon.html icon="fa-solid fa-wrench" %}Research

We develop benchmarks and AI assistants to advance statistical reasoning and data science. Our work examines how well large language models understand statistical concepts, construct research-level proofs, and carry out analyses on real-world data. Through StatEval, StatProver, and DataSciEval, we connect capability assessment with tools that support statistical research, placing particular emphasis on the reasoning processes behind model outputs.

{% include section.html %}

{% capture stateval_text %}
*Evaluating Statistical Knowledge and Research-Level Reasoning*

StatEval assesses the statistical capabilities of large language models across textbook problems and research-level proofs. It brings together 22,262 foundational tasks covering probability, statistics, and machine learning, alongside 84,179 proof tasks derived from 6,953 research papers.

Its research tasks span three difficulty levels, allowing evaluation under different amounts of supporting context. For open-ended derivations, StatEval examines intermediate reasoning and accommodates valid alternative solutions, helping reveal where models succeed—and where their statistical reasoning breaks down.

**22,262 foundational tasks · 84,179 research proof tasks · 3 difficulty levels**

[Explore StatEval →](https://statai-lab.github.io/StatEval.github.io/)
{% endcapture %}

{% comment %}
Original project figure: https://statai-lab.github.io/StatEval.github.io/images/overview.png
{% endcomment %}
{%
  include feature.html
  image="images/research/stateval-overview.png"
  image_alt="StatEval benchmark overview showing foundational and research datasets, task construction, and evaluation applications"
  image_fit="contain"
  link="images/research/stateval-overview.png"
  title="StatEval"
  text=stateval_text
%}

{% include section.html %}

{% capture statprover_text %}
*An AI Assistant for Statistical Proof Development*

StatProver helps researchers develop statistical proofs through a structured workflow: clarifying assumptions, finding relevant references, planning an argument, drafting derivations, and diagnosing errors.

Drawing on research problems from StatEval, it uses retrieved proof strategies to refine the argument’s structure and historical error examples to guide targeted corrections. Researchers can review and intervene at key stages, including problem formulation, reference selection, and revision. The system supports both automated execution and interactive proof development, producing proofs in LaTeX for further review and refinement.

**Reference retrieval · Proof planning · Error diagnosis and correction**

[Explore StatProver →](https://huggingface.co/spaces/StatAILab/StatProver) · [Project Details →](https://huggingface.co/datasets/StatAILab/StatProver)
{% endcapture %}

{% comment %}
Original project figure: https://raw.githubusercontent.com/StatAI-Lab/StatProver_doc/main/figs/StatProver.png
{% endcomment %}
{%
  include feature.html
  image="images/research/statprover-pipeline.png"
  image_alt="StatProver workflow for reference retrieval, proof framework refinement, proof generation, and targeted self-correction"
  image_fit="contain"
  link="images/research/statprover-pipeline.png"
  title="StatProver"
  text=statprover_text
%}

{% include section.html %}

{% capture datascieval_text %}
*Evaluating AI Across Data Science Theory and Practice*

DataSciEval evaluates large language models and AI agents across theoretical reasoning and practical data analysis. Jointly developed by StatAI Lab at Shanghai University of Finance and Economics and CMFAI at The Hong Kong Polytechnic University, it brings together StatEval and DSAEval in two complementary tracks: Theory & Methods and Applications.

The benchmark includes 1,900 theory and methods test tasks and 641 application tasks across 285 real-world datasets. Its evaluation examines theoretical reasoning, analytical code, and final results, helping identify gaps between solving structured problems and completing end-to-end data science workflows.

**1,900 theory and methods test tasks · 641 application tasks · 285 datasets**

[Explore DataSciEval →](https://huggingface.co/spaces/StatAILab/DataSciEval) · [Benchmark Details →](https://statailab-datascieval.static.hf.space/index.html)
{% endcapture %}

{% comment %}
Original project figure: https://statailab-datascieval.static.hf.space/images/unified_evaluation.svg?v=20260720layout
{% endcomment %}
{%
  include feature.html
  image="images/research/datascieval-evaluation.svg"
  image_alt="DataSciEval evaluation framework showing evidence collection, process verification, and scoring for theory and application tracks"
  image_fit="contain"
  link="images/research/datascieval-evaluation.svg"
  title="DataSciEval"
  text=datascieval_text
%}
