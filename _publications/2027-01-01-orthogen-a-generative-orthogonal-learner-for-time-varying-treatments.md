---
title: "OrthoGen: A Generative Orthogonal Learner for Time-Varying Treatments"
collection: projects
authors: 'T. Garriga, <b>V. Melnychuk</b>, K. Hess, E. Serrahima de Cambra, A. Brando, G. Sanz, S. Feuerriegel'
date: 2027-01-01
excerpt: "![orthogen](/images/orthogen.png){: style='float: left; height: 100px'}"
arxiv: 'https://arxiv.org/abs/2610.10210'
venue: ICLR
---

Estimating conditional distributional potential outcomes (CDPOs) over time is important in medicine (e.g., to estimate patient-specific risks under different treatment sequences). However, this task is challenging because of time-varying confounding, yet existing adjustment strategies for this task are limited. In this paper, we aim to learn CDPOs under time-varying treatments using flexible generative models. Our contributions are two-fold. (1) We introduce a tailored adjustment strategy for our setting, namely, generative recursive g-computation. Our adjustment strategy recursively propagates full conditional outcome distributions rather than conditional means, modeling the variables of interest directly rather than full trajectories. Building on our adjustment strategy, we formulate simple generative learners for CDPO estimation. However, these learners can be sensitive to nuisance estimation errors, which motivates an orthogonal learner. (2) We thus introduce OrthoGen, a Neyman-orthogonal and doubly robust generative learner. Importantly, we show that OrthoGen further achieves rate double robustness and quasi-oracle efficiency under suitable conditions. Our learners are flexible and can be instantiated with different generative backbones (e.g., normalizing flows and diffusion models). Across experiments with synthetic, semi-synthetic and real-world datasets, we find that OrthoGen is highly effective. To the best of our knowledge, we are the first to propose a generative orthogonal learner for estimating CDPOs under time-varying treatments.

Recommended citation: 
```bibtex
@article{garriga2027orthogen,
  title={Ortho{G}en: A Generative Orthogonal Learner for Time-Varying Treatments},
  author={Garriga, Tom{\`a}s and Melnychuk, Valentyn and Hess, Konstantin and Serrahima de Cambra, Eduard and Brando, Axel and Sanz, Gerard and Feuerriegel, Stefan},
  booktitle={International Conference on Learning Representations},
  year={2027}
}
```
