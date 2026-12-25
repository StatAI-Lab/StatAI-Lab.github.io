---
---
## About us

StatAI Lab, led by Dr. Fan Zhou at Shanghai University of Finance and Economics, focuses on the **deep integration of artificial intelligence and statistics**. Our research explores how statistical principles can enhance the interpretability and uncertainty quantification of AI systems, while also investigating how modern AI can advance statistical reasoning and data analysis.

{%
  include button.html
  type="github"
  text="On GitHub"
  link="StatAI-Lab"
%}

{% include section.html %}
## Our Research Focus

We integrate statistical principles with foundation models, deep learning, and reinforcement learning to build theoretical foundations and practical algorithms for scientific reasoning, robust decision-making, interpretability, and uncertainty quantification.

+ **AI for Science**: We build process-aware benchmarks (StatEval, DataSciEval) to evaluate large language models across statistical theory and real-world data analysis, and design agentic systems for automated scientific discovery, including the proof assistant StatProver and LLM-based data agents.

+ **Methodology and Theory of Reinforcement Learning**: We develop statistical theory and methods for sequential decision-making, spanning distributional reinforcement learning (quantile networks, variance control, and adversarial learning), distributional and deconfounded off-policy evaluation, robust trust-region optimization, and deep nonparametric theory for dependent data.

+ **Two-Sided Market and Spatio-temporal System**: We develop statistical models, decision algorithms, and A/B testing frameworks for dynamic two-sided markets and spatio-temporal systems, covering supply–demand equilibrium metrics, fine-grained spatio-temporal prediction, RL-based dispatching and recommendation, and marketplace experimentation.

+ **Uncertainty Quantification of AI Systems**: We develop statistical methods to quantify uncertainty and diagnose reliability in modern AI, including variance-aware reward modeling and vulnerability analysis for trustworthy LLMs, influence-based sensitivity diagnostics and robust prediction, and variance control in distributional reinforcement learning.

+ **Graph Representation Learning**: We develop statistical and generative methods for complex network data, including directional diffusion models for unsupervised graph representation learning, semi-supervised learning under nonignorable missing data, and graph-based equilibrium analysis for dynamic networks.

{%
  include button.html
  link="research"
  text="Learn more about our research"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% include section.html %}
## Latest News

<ul class="news-list">
  {% assign visible_posts = site.posts | where_exp: "post", "post.draft != true" %}
  {% for post in visible_posts limit: 5 %}
    <li>
      <span class="news-date">{{ post.date | date: "%Y-%m-%d" }}</span>
      <span class="news-excerpt">{{ post.excerpt | markdownify | remove: "<p>" | remove: "</p>" }}</span>
      <a href="{{ post.url | relative_url }}" class="news-more">Learn more →</a>
    </li>
  {% endfor %}
</ul>

{%
  include button.html
  link="blog"
  text="All News"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}


{% include section.html %}
## Join Our Team

We **enthusiastically welcome prospective PhD and Master's students from diverse universities** who are passionate about research at the intersection of LLMs and statistics. Whether you are from a local or international institution, we value the unique perspective you bring to our team. We are **always open to fostering collaborations and inquiries from researchers and practitioners across all universities, institutions, and companies**.

### Prospective Students

**PhD Candidates**

- Strong mathematical and statistical foundations, self-motivated, and passionate about research
- Familiar with Python and GPU computing; programming skills are a plus

**Master's Students**

- Interested in pursuing further PhD studies or working in industry roles related to algorithms and research
- Master's students will participate in systematic research training led by PhD students and may be recommended for PhD positions at top domestic or international universities, or for internships at AI research divisions

If you are interested in our projects and would like to join StatAI Lab as a **full-time** member, please send your **CV** along with a **brief statement** of your **research interests** to zhoufan@mail.shufe.edu.cn

### Collaboration & Partnerships
We are also open to collaborations with **enterprises, institutions, schools, and individuals** who share an interest in LLMs and statistical research. If you are interested in working with us, please send a **brief introduction** of yourself or your organization, along with a **statement** detailing the nature of the proposed collaboration (e.g., joint academic research, remote collaboration, data sharing, compute resource sponsorship, etc.) to zhoufan@mail.shufe.edu.cn.

{%
  include button.html
  type="email"
  text="zhoufan@mail.shufe.edu.cn"
  link="zhoufan@mail.shufe.edu.cn"
%}

