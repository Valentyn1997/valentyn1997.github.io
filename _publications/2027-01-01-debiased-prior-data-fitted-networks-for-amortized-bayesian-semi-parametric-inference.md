---
title: "Debiased Prior-Data Fitted Networks for Amortized Bayesian Semi-Parametric Inference"
collection: projects
authors: '<b>V. Melnychuk*</b>, E. Javurek*, S. Feuerriegel'
date: 2027-01-01
excerpt: "![debiased-pfn](/images/debiased-pfn.png){: style='float: left; height: 100px'}"
arxiv: 'https://arxiv.org/abs/2610.28314'
venue: ICLR
---

Prior-data fitted networks (PFNs) have recently gained popularity as an end-to-end approach to amortized Bayesian inference. Yet, their statistical behavior for semi-parametric targets, such as means under missingness or causal effects, remains poorly understood. In this work, we develop theoretical foundations for debiased PFNs to perform inference on finite-dimensional targets in general semi-parametric settings. First, we show that, despite being Bayes-optimal with respect to the target, an idealized PFN can exhibit a posterior concentration rate that implicitly depends on the concentration rates of (latent) nuisance functions and can become slower as the prior becomes more diverse. Then, to speed up the target posterior concentration rates, we introduce two generic debiasing strategies based on efficient influence functions: (i) a label correction and (ii) a prior correction. Finally, we show that the debiased PFNs (i) & (ii) possess concentration rates that asymptotically match a convergence rate given by traditional frequentist bias-corrected estimators. In this way, we establish a novel connection between amortized Bayesian inference with PFNs and frequentist semi-parametric efficiency theory. Under additional assumptions, this allows us to guarantee local and global optimality of PFN-based estimators (namely, the Bernstein-von Mises property and minimax optimality, respectively). Therefore, our work provides guidelines for designing debiased PFNs for semi-parametric inference with principled and provable asymptotic guarantees.

Recommended citation: 
```bibtex
@inproceedings{melnychuk2027debiased,
  title={Debiased Prior-Data Fitted Networks for Amortized {B}ayesian Semi-Parametric Inference},
  author={Melnychuk, Valentyn and Javurek, Emil and Feuerriegel, Stefan},
  booktitle={International Conference on Learning Representations},
  year={2027}
}
```
