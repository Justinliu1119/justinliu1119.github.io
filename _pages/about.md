---
permalink: /
title: ""
excerpt: ""
description: "EECS Ph.D. student at UC Berkeley, AI and robotics researcher"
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

<div class="intro" markdown="1">

I am a first-year Ph.D. student in [Electrical Engineering and Computer Sciences at UC Berkeley](https://eecs.berkeley.edu/), where I work with Prof. [Ken Goldberg](https://goldberg.berkeley.edu/) and Prof. [Pierluigi Nuzzo](https://www2.eecs.berkeley.edu/Faculty/Homepages/pnuzzo.html). Before Berkeley, I received B.S. degrees from the [University of Southern California](https://www.usc.edu/) in Electrical and Computer Engineering (Honors) and Applied & Computational Mathematics. At USC, I worked with Prof. [Bhaskar Krishnamachari](https://viterbi.usc.edu/directory/faculty/Krishnamachari/Bhaskar) in the [Autonomous Networks Research Group](https://anrg.usc.edu/www/) and with Prof. [Peter Beerel](https://sites.usc.edu/eessc/people/). I have also worked with Prof. [Yinyu Ye](https://stanford.edu/~yyye/) at Stanford, Prof. [Qi Zhu](http://users.eecs.northwestern.edu/~qzhu/) as a visiting scholar in the [Design Automation of Intelligent Systems Lab](http://zhulab.eecs.northwestern.edu/index.html) at Northwestern, and Prof. Dionysis Kalogerias at Yale.

</div>

## Research Vision

<div class="intro" markdown="1">

My research aims to advance physical intelligence by combining deep learning with control theory and optimization to develop robots that learn models of the physical world, reason about the consequences of their actions, and adapt to unfamiliar environments. I am particularly interested in the mathematical foundations of sequential decision-making under uncertainty and partial observability.

I study **world action models** for predictive reasoning and control, with a particular interest in how learned representations of physical dynamics can support efficient planning and decision-making under uncertainty. In **agentic robotics**, I focus on integrating deep learning with analytical methods, including geometric and statistical modeling and motion planning, to enable robots to reason, plan, and act autonomously in complex environments. I also investigate how formal methods can improve the safety and reliability of learned policies.

</div>

## Education

<div class="edu">
  <div class="edu-row">
    <img class="edu-logo" src="{{ '/images/seal_berkeley.svg' | relative_url }}" alt="UC Berkeley">
    <div class="edu-text"><strong>Ph.D. in Electrical Engineering and Computer Sciences</strong><br><span><a href="https://www.berkeley.edu/">UC Berkeley</a></span></div>
    <span class="date">2026 – present</span>
  </div>
  <div class="edu-row">
    <img class="edu-logo" src="{{ '/images/seal_usc_cardinal.svg' | relative_url }}" alt="University of Southern California">
    <div class="edu-text"><strong>B.S. in Electrical and Computer Engineering (Honors)</strong><br><strong>B.S. in Applied &amp; Computational Mathematics</strong><br><span><a href="https://www.usc.edu/">University of Southern California</a></span></div>
    <span class="date">2021 – 2025</span>
  </div>
</div>

## News

<div class="news-box" tabindex="0" aria-label="News (scrollable)">
<ul class="dated-list news-list">
  <li><span class="date">Dec 2026</span><span class="item"><em>Quiet Multi-Agent Systems (QMAS)</em> released on <a href="https://arxiv.org/abs/2612.35942">arXiv</a>.</span></li>
  <li class="news-hot"><span class="date">Sep 2026</span><span class="item"><strong>SENTINEL</strong> is accepted to <a href="https://neurips.cc/">NeurIPS 2026</a>! 🎉</span></li>
  <li><span class="date">Aug 2026</span><span class="item">Started my Ph.D. in EECS at UC Berkeley.</span></li>
  <li><span class="date">Dec 2025</span><span class="item"><em>DISPATCH</em> released on <a href="https://arxiv.org/abs/2511.17915">arXiv</a>.</span></li>
  <li><span class="date">Nov 2025</span><span class="item"><em>Predictive Modeling in AUV Navigation</em> submitted to IEEE IV 2026 (<a href="https://arxiv.org/abs/2603.27422">arXiv</a>).</span></li>
  <li><span class="date">Sep 2025</span><span class="item"><em>SENTINEL</em> released, with a <a href="https://nu-ideas-lab.github.io/SENTINEL/">project page</a>.</span></li>
  <li><span class="date">Jun 2025</span><span class="item">Distributed ML inference paper published at <a href="https://dl.acm.org/doi/10.1145/3716368.3735230">GLSVLSI 2025</a>.</span></li>
  <li><span class="date">Jun 2025</span><span class="item">Started as a visiting scholar at the <a href="http://zhulab.eecs.northwestern.edu/index.html">Design Automation of Intelligent Systems Lab</a>, Northwestern.</span></li>
  <li><span class="date">May 2025</span><span class="item">Undergraduate thesis on online dynamic resource allocation accepted by USC.</span></li>
  <li><span class="date">Nov 2024</span><span class="item">Pedestrian detection paper published at <a href="https://ieeexplore.ieee.org/xpl/conhome/10768211/proceeding">IEEE SiPS 2024</a>.</span></li>
  <li><span class="date">May 2024</span><span class="item">Honorable Mention, <a href="https://www.contest.comap.com/undergraduate/contests/mcm/contests/2024/results/#b">MCM 2024</a>, for Kalman-filter-based submarine trajectory prediction.</span></li>
  <li><span class="date">Jun 2023</span><span class="item">Started as an ML intern at <a href="https://www.metacam.tech/">Tsinghua MetaCam Lab</a>.</span></li>
</ul>
</div>

## Selected Publications

<p class="pub-note">* Equal contribution &nbsp;·&nbsp; <a href="{{ '/publications/' | relative_url }}">Full list</a></p>

<div class="pub" data-href="https://arxiv.org/abs/2606.21148">
  <div class="pub-media has-caption">
    <span class="media-caption">Grasping across varied mug poses</span>
    <video autoplay loop muted playsinline preload="metadata" poster="{{ '/images/anymug_grasp_poster.jpg' | relative_url }}" aria-label="AnyMug grasping demo">
      <source src="{{ '/assets/videos/anymug_grasp.mp4' | relative_url }}" type="video/mp4">
    </video>
  </div>
  <div class="pub-body">
    <p class="pub-title"><a href="https://arxiv.org/abs/2606.21148">Pose-Agnostic Robotic Functional Grasping via Observation–Action Canonicalization</a></p>
    <p class="pub-authors">Le Qiu, Cole Harrison, Jiankai Sun, <strong>Yao Liu</strong>, Suning Huang, Qianzhong Chen, Yang You, Marco Pavone</p>
    <p class="pub-meta"><span class="pub-venue status">arXiv preprint, 2026</span><span class="sep">|</span><a href="https://arxiv.org/abs/2606.21148">Paper</a><span class="sep">|</span><a href="#qiu2026anymug" class="bib-toggle" aria-expanded="false" aria-controls="qiu2026anymug">BibTeX</a></p>
    <pre class="bibtex" id="qiu2026anymug" hidden>@misc{qiu2026anymug,
  title         = {Pose-Agnostic Robotic Functional Grasping via Observation-Action Canonicalization},
  author        = {Le Qiu and Cole Harrison and Jiankai Sun and Yao Liu and Suning Huang and Qianzhong Chen and Yang You and Marco Pavone},
  year          = {2026},
  eprint        = {2606.21148},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
  url           = {https://arxiv.org/abs/2606.21148}
}</pre>
    <p class="pub-summary">AnyMug learns a pose-agnostic PPO policy by canonicalizing depth observations and 7D end-effector actions in a mug-centric frame. It achieves 93–94% grasping success in simulation and 80% zero-shot success (16/20) on a real Franka Panda across five unseen mugs, versus 65% for motion planning and 15% for diffusion policy.</p>
  </div>
</div>

<div class="pub" data-href="https://arxiv.org/abs/2510.12985">
  <div class="pub-media fill-frame"><img src="{{ '/images/sentinel_pipeline.png' | relative_url }}" alt="SENTINEL framework overview" loading="lazy"></div>
  <div class="pub-body">
    <p class="pub-title"><a href="https://arxiv.org/abs/2510.12985">SENTINEL: A Multi-Level Formal Framework for Safety Evaluation of Foundation Model-based Embodied Agents</a></p>
    <p class="pub-authors">Simon Sinong Zhan*, Philip Wang*, <strong>Yao Liu*</strong>, Yiyan Peng*, Yiqi Lyu, Zinan Wang, Qineng Wang, Zhian Ruan, Xiangyu Shi, Xinyu Cao, Frank Yang, Zhenyang Ni, Kangrui Wang, Ruohan Zhang, Huajie Shao, Manling Li, Qi Zhu</p>
    <p class="pub-meta"><span class="pub-venue">NeurIPS 2026</span><span class="sep">|</span><a href="https://arxiv.org/abs/2510.12985">Paper</a><span class="sep">|</span><a href="https://nu-ideas-lab.github.io/SENTINEL/">Website</a><span class="sep">|</span><a href="https://github.com/NU-IDEAS-Lab/SENTINEL">Code</a><span class="sep">|</span><a href="#zhan2026sentinel" class="bib-toggle" aria-expanded="false" aria-controls="zhan2026sentinel">BibTeX</a></p>
    <pre class="bibtex" id="zhan2026sentinel" hidden>@misc{zhan2026sentinel,
  title         = {SENTINEL: A Multi-Level Formal Framework for Safety Evaluation of Foundation Model-based Embodied Agents},
  author        = {Simon Sinong Zhan and Philip Wang and Yao Liu and Yiyan Peng and Yiqi Lyu and Zinan Wang and Qineng Wang and Zhian Ruan and Xiangyu Shi and Xinyu Cao and Frank Yang and Zhenyang Ni and Kangrui Wang and Ruohan Zhang and Huajie Shao and Manling Li and Qi Zhu},
  year          = {2026},
  eprint        = {2510.12985},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  url           = {https://arxiv.org/abs/2510.12985}
}</pre>
    <p class="pub-summary">A temporal-logic framework verifies embodied LLM agents at the semantic, plan, and trajectory levels, and VLM agents at the trajectory level, in VirtualHome and AI2-THOR. Computation-tree checking reduces verification time by 95% over per-trajectory LTL at 100 trajectories; verifier feedback improves safe task completion by 14.6 percentage points versus 8.5 for an LLM judge.</p>
  </div>
</div>

<div class="pub" style="grid-template-columns: minmax(0, 1fr);">
  <div class="pub-body">
    <p class="pub-title">RoboSimStudio: An Open Multi-Physics Framework for Agentic Real2Sim</p>
    <p class="pub-authors">Kaiyuan Chen, Shuangyu Xie, Uksang Yoo, Y. X. Zhu, M. Shen, J. A. Jeyasingh, <strong>Yao Liu</strong>, K. Hari, A. Zhu, S. Gowda, A. Kourakin, C. Magner, S. Adebola, D. Kim, Eric Heiden, Erwin Coumans, Miles Macklin, Spencer Huang, Ken Goldberg</p>
    <p class="pub-meta"><span class="pub-venue status">Submitted to RSS 2027</span></p>
    <p class="pub-summary">An agentic simulation and evaluation pipeline integrates LLM-based coding agents with the Newton multi-physics engine for contact-rich robotic manipulation. Comparative benchmarks assess visual and geometric fidelity, physical parameter accuracy, and held-out interaction consistency.</p>
  </div>
</div>

<div class="pub" data-href="https://arxiv.org/abs/2511.17915">
  <div class="pub-media"><img src="{{ '/images/dispatch_setting.png' | relative_url }}" alt="DISPATCH problem setting: robots, task stations, and skill compatibility" loading="lazy"></div>
  <div class="pub-body">
    <p class="pub-title"><a href="https://arxiv.org/abs/2511.17915">DISPATCH – Decentralized Informed Spatial Planning and Assignment of Tasks for Cooperative Heterogeneous Agents</a></p>
    <p class="pub-authors"><strong>Yao Liu</strong>, Sampad Mohanty, Elizabeth Ondula, Bhaskar Krishnamachari</p>
    <p class="pub-meta"><span class="pub-venue status">arXiv preprint, 2025</span><span class="sep">|</span><a href="https://arxiv.org/abs/2511.17915">Paper</a><span class="sep">|</span><a href="https://justinliu1119.github.io/DISPATCH/">Website</a><span class="sep">|</span><a href="#liu2026dispatch" class="bib-toggle" aria-expanded="false" aria-controls="liu2026dispatch">BibTeX</a></p>
    <pre class="bibtex" id="liu2026dispatch" hidden>@misc{liu2026dispatch,
  title         = {DISPATCH -- Decentralized Informed Spatial Planning and Assignment of Tasks for Cooperative Heterogeneous Agents},
  author        = {Yao Liu and Sampad Mohanty and Elizabeth Ondula and Bhaskar Krishnamachari},
  year          = {2026},
  eprint        = {2511.17915},
  archivePrefix = {arXiv},
  primaryClass  = {cs.MA},
  url           = {https://arxiv.org/abs/2511.17915}
}</pre>
    <p class="pub-summary">An Eisenberg–Gale-guided MARL framework uses attention-based GNN message passing for heterogeneous agents under partial observability, including sequentially discovered tasks. It matches a centralized EG oracle’s Jain fairness within 0.02 for teams of 3–15 and reduces completion time by 24% versus a spread-reward ablation with seven agents.</p>
  </div>
</div>

<div class="pub" data-href="https://arxiv.org/abs/2612.35942">
  <div class="pub-media fill-frame"><img src="{{ '/images/qma_fig2_patrol.png' | relative_url }}" alt="Figure 2 from the paper: visibility in the multi-robot patrolling scenario, with one agent seeing its own surroundings directly and a teammate's area through communication" loading="lazy"></div>
  <div class="pub-body">
    <p class="pub-title"><a href="https://arxiv.org/abs/2612.35942">Quiet Multi-Agent Systems via Predictive World Modeling and Selective Communications</a></p>
    <p class="pub-authors">Anthony Goeckner, <strong>Yao Liu</strong>, Zhian Ruan, Alessandro Pinto, Qi Zhu</p>
    <p class="pub-meta"><span class="pub-venue status">arXiv preprint, 2026</span><span class="sep">|</span><a href="https://arxiv.org/abs/2612.35942">Paper</a><span class="sep">|</span><a href="#goeckner2026qmas" class="bib-toggle" aria-expanded="false" aria-controls="goeckner2026qmas">BibTeX</a></p>
    <pre class="bibtex" id="goeckner2026qmas" hidden>@misc{goeckner2026qmas,
  title         = {Quiet Multi-Agent Systems via Predictive World Modeling and Selective Communications},
  author        = {Anthony Goeckner and Yao Liu and Zhian Ruan and Alessandro Pinto and Qi Zhu},
  year          = {2026},
  eprint        = {2612.35942},
  archivePrefix = {arXiv},
  primaryClass  = {cs.MA},
  url           = {https://arxiv.org/abs/2612.35942}
}</pre>
    <p class="pub-summary">A conditional diffusion world model infers global state from sparse local observations and received messages; ensemble uncertainty guides decentralized communication requests. In multi-robot patrolling, QMAS matches or outperforms MAGEC in average patrolling idleness with fewer than 50 requests per episode versus about 600.</p>
  </div>
</div>

<div class="pub" data-href="https://ssrn.com/abstract=7724299">
  <div class="pub-media fill-frame"><img src="{{ '/images/online_ad_market.png' | relative_url }}" alt="Online Arrow–Debreu model: users arrive one by one and trade goods at posted prices; Per-Arrival Tâtonnement raises prices of over-demanded goods, and in a small simulated 3-good market the prices settle at their equilibrium values" loading="lazy"></div>
  <div class="pub-body">
    <p class="pub-title"><a href="https://ssrn.com/abstract=7724299">The Online Arrow–Debreu Model: Minimax-Optimal Price Learning via Per-Arrival Tâtonnement—and Beyond</a></p>
    <p class="pub-authors">Guangyuan Yuan, Jiawen Yang, <strong>Yao Liu</strong>, Caihua Chen, Yang Zhan, Yinyu Ye</p>
    <p class="pub-meta"><span class="pub-venue status">Submitted to Operations Research · SSRN</span><span class="sep">|</span><a href="https://ssrn.com/abstract=7724299">Paper</a><span class="sep">|</span><a href="#yuan2026onlinead" class="bib-toggle" aria-expanded="false" aria-controls="yuan2026onlinead">BibTeX</a></p>
    <pre class="bibtex" id="yuan2026onlinead" hidden>@misc{yuan2026onlinead,
  title         = {The Online Arrow--Debreu Model: Minimax-Optimal Price Learning via Per-Arrival T{\^a}tonnement---and Beyond},
  author        = {Guangyuan Yuan and Jiawen Yang and Yao Liu and Caihua Chen and Yang Zhan and Yinyu Ye},
  year          = {2026},
  howpublished  = {SSRN preprint},
  url           = {https://ssrn.com/abstract=7724299}
}</pre>
    <p class="pub-summary">Per-Arrival Tâtonnement attains minimax-optimal Θ(1/√<i>T</i>) expected price error in the online Arrow–Debreu model. For finite-support user distributions under complete observation and a known horizon, an inventory-feedback variant achieves <i>O</i>(log <i>T</i>) regret and constraint violation.</p>
  </div>
</div>

<div class="pub" data-href="https://dl.acm.org/doi/10.1145/3716368.3735230">
  <div class="pub-media"><img src="{{ '/images/distributed_paper_figs.png' | relative_url }}" alt="Figures 1 and 2 from the paper: secure distributed inference and dual redundancy" loading="lazy"></div>
  <div class="pub-body">
    <p class="pub-title"><a href="https://dl.acm.org/doi/10.1145/3716368.3735230">An Efficient Distributed Machine Learning Inference Framework with Byzantine Fault Detection</a></p>
    <p class="pub-authors">Xuan Zhou, Utkarsh Mohan, <strong>Yao Liu</strong>, Peter Beerel</p>
    <p class="pub-meta"><span class="pub-venue">GLSVLSI 2025</span><span class="sep">|</span><a href="https://dl.acm.org/doi/10.1145/3716368.3735230">Paper</a><span class="sep">|</span><a href="#zhou2025distributed" class="bib-toggle" aria-expanded="false" aria-controls="zhou2025distributed">BibTeX</a></p>
    <pre class="bibtex" id="zhou2025distributed" hidden>@inproceedings{zhou2025distributed,
  title     = {An Efficient Distributed Machine Learning Inference Framework with Byzantine Fault Detection},
  author    = {Zhou, Xuan and Mohan, Utkarsh and Liu, Yao and Beerel, Peter},
  booktitle = {Proceedings of the Great Lakes Symposium on VLSI 2025},
  series    = {GLSVLSI '25},
  pages     = {56--63},
  publisher = {ACM},
  year      = {2025},
  doi       = {10.1145/3716368.3735230}
}</pre>
    <p class="pub-summary">A partial-redundancy framework detects Byzantine faults in secure distributed ML inference using random scheduling. At 5% redundancy with four of eight devices compromised, it detects attacks in 34.5 inferences on average across 1,000 simulation trials.</p>
  </div>
</div>

<div class="pub" data-href="https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10768224">
  <div class="pub-media fill-frame"><img src="{{ '/images/letsroll_figs45_tight.png' | relative_url }}" alt="Figures 4 and 5 from the paper: detection experiment pipeline and example predictions on real scenes" loading="lazy"></div>
  <div class="pub-body">
    <p class="pub-title"><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10768224">Let's Roll: A Synthetic and Real Dataset for Pedestrian Detection Across Different Shutter Types</a></p>
    <p class="pub-authors">Yue Hu, Gourav Datta, Kira Beerel, <strong>Yao Liu</strong>, Peter Beerel</p>
    <p class="pub-meta"><span class="pub-venue">IEEE SiPS 2024</span><span class="sep">|</span><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10768224">Paper</a><span class="sep">|</span><a href="#hu2024letsroll" class="bib-toggle" aria-expanded="false" aria-controls="hu2024letsroll">BibTeX</a></p>
    <pre class="bibtex" id="hu2024letsroll" hidden>@inproceedings{hu2024letsroll,
  title     = {Let's Roll: A Synthetic and Real Dataset for Pedestrian Detection Across Different Shutter Types},
  author    = {Hu, Yue and Datta, Gourav and Beerel, Kira and Liu, Yao and Beerel, Peter},
  booktitle = {2024 IEEE Workshop on Signal Processing Systems (SiPS)},
  pages     = {113--118},
  publisher = {IEEE},
  year      = {2024},
  doi       = {10.1109/SiPS62058.2024.00028}
}</pre>
    <p class="pub-summary">A 21,258-frame dataset for pedestrian detection across global and rolling shutters. YOLOv8 fine-tuned on rolling-shutter images nearly matches global-shutter performance at IoU 0.5; adding synthetic data to real training data improves real rolling-shutter recall by 53.1% and mAP@0.5 by 30.3%.</p>
  </div>
</div>

<div class="pub" data-href="https://arxiv.org/abs/2603.27422">
  <div class="pub-media"><img src="{{ '/images/auv_tdoa.svg' | relative_url }}" alt="TDOA localization: an AUV emits acoustic signals received by reference receiver s0 and receivers s1 to s4" loading="lazy"></div>
  <div class="pub-body">
    <p class="pub-title"><a href="https://arxiv.org/abs/2603.27422">Predictive Modeling in AUV Navigation: A Perspective from Kalman Filtering</a></p>
    <p class="pub-authors">Zizhan Tang*, <strong>Yao Liu*</strong>, Jessica Liu</p>
    <p class="pub-meta"><span class="pub-venue status">arXiv preprint, 2026</span><span class="sep">|</span><a href="https://arxiv.org/abs/2603.27422">Paper</a><span class="sep">|</span><a href="#tang2026auv" class="bib-toggle" aria-expanded="false" aria-controls="tang2026auv">BibTeX</a></p>
    <pre class="bibtex" id="tang2026auv" hidden>@misc{tang2026auv,
  title         = {Predictive Modeling in AUV Navigation: A Perspective from Kalman Filtering},
  author        = {Zizhan Tang and Yao Liu and Jessica Liu},
  year          = {2026},
  eprint        = {2603.27422},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
  url           = {https://arxiv.org/abs/2603.27422}
}</pre>
    <p class="pub-summary">Multi-buoy TDOA multilateration and Kalman filtering enable noise-robust AUV localization and trajectory prediction. Scenario-specific uncertainty propagation for normal navigation and propulsion failure generates time-varying search regions for recovery operations.</p>
  </div>
</div>

## Selected Honors

<ul class="plain-list">
  <li>UC Berkeley EECS Ph.D. Fellowship<span class="yr">, 2026</span></li>
  <li>Gold Medal, Kaggle LMSYS Chatbot Arena Human Preference Predictions<span class="yr">, 2024</span></li>
  <li>Ming Hsieh Institute Undergraduate Scholar, USC (top 5 research scholars in EE)<span class="yr">, 2024</span></li>
  <li>Discover Scholar Distinction, USC<span class="yr">, 2025</span></li>
  <li>Honorable Mention, Mathematical Contest in Modeling (COMAP)<span class="yr">, 2024</span></li>
  <li>Provost Research Scholarship, USC<span class="yr">, 2024</span></li>
  <li>W.V.T. Rusch Engineering Honors Degree, USC<span class="yr">, 2023</span></li>
  <li>Richardson CURVE Award, USC<span class="yr">, 2022–2024</span></li>
  <li>Academic Achievement Award, USC<span class="yr">, 2024–2025</span></li>
  <li>Dean's List, USC<span class="yr">, 2022–2025</span></li>
</ul>

## Service &amp; Teaching

<ul class="plain-list labeled">
  <li><strong>Conference Reviewer:</strong> AAMAS 2027, CoRL 2026, IEEE IV 2026</li>
  <li><strong>Course Producer:</strong> <a href="https://catalogue.usc.edu/preview_course_nopop.php?catoid=18&amp;coid=283518">EE 202 Linear Circuits</a>, USC<span class="yr">, Fall 2023 – Spring 2025</span></li>
  <li><strong>Grader:</strong> <a href="https://catalogue.usc.edu/preview_course_nopop.php?catoid=21&amp;coid=330673">EE 301 Linear Systems</a> and MATH 245, USC<span class="yr">, Fall 2024</span></li>
</ul>

## Experience

<div class="entry">
  <div class="entry-head"><span><strong>Machine Learning Intern</strong>, <a href="https://www.metacam.tech/">Tsinghua University MetaCam Lab</a></span><span class="date">Jun – Aug 2023</span></div>
  <p>Built a spatially adaptive CNN that removes spatially varying optical blur by learning point spread functions across the image field, trained on a ray-traced synthetic pipeline with PSF-based augmentation; improved restoration quality by 1.7% over prior baselines.</p>
</div>

<script>
document.addEventListener('click', function (e) {
  var card = e.target.closest('.pub[data-href]');
  if (card && !e.target.closest('a, button, pre, video, details, summary') && !window.getSelection().toString()) {
    window.open(card.getAttribute('data-href'), '_self');
    return;
  }
  var t = e.target.closest('.bib-toggle');
  if (!t) return;
  e.preventDefault();
  var pre = document.getElementById(t.getAttribute('aria-controls'));
  if (!pre) return;
  pre.hidden = !pre.hidden;
  t.setAttribute('aria-expanded', String(!pre.hidden));
});
</script>

<div class="visitor-map" aria-label="Visitor map">
  <script type="text/javascript" id="mapmyvisitors" src="//mapmyvisitors.com/map.js?d=3D8lyhL3bZ3auAAiAne3xmPpj9IsSSmznFS235dg7Ac&cl=ffffff&w=a"></script>
</div>
