---
title: "Software"
layout: single
sitemap: true
permalink: /software/
author_profile: true
toc: true
toc_label: "Topic"
toc_icon: "gear"
---

<p style="text-align: justify">

</p>

A large part of my work involves the creation of new software tools to continue the development of methods for inference, prediction and optimization of complex system. I delineate some of these software projects that I am involved in below.


### [hippylib](https://github.com/hippylib/hippylib)

hIPPYlib is a Python library for large-scale deterministic and Bayesian inverse problems governed by partial differential equations. It provides scalable adjoint-based algorithms, Hessian-based methods, and uncertainty quantification tools built on finite element discretizations and parallel linear algebra.


### [hippyflow](https://github.com/hippylib/hippyflow)

hIPPYflow provides tools for constructing dimension-reduced neural network surrogates for parametric PDE maps. It automates model-based input and output dimension reduction, including active subspaces, Karhunen-Loeve expansions, and proper orthogonal decomposition, for use in efficient surrogate modeling.


### [soupy](https://github.com/hippylib/soupy)

SOUPy is a Python package for stochastic PDE-constrained optimization under high-dimensional uncertainty. It supports risk measures such as mean, variance, and superquantile/CVaR, along with chance constraints, state constraints, and parallel derivative-based optimization algorithms.


### [hessianaveraging](https://github.com/tomoleary/hessianaveraging)

hessianaveraging implements Hessian-averaged Newton methods for stochastic and finite-sum optimization in JAX. The code accompanies our work on Hessian averaging and adaptive gradient sampling for efficient second-order optimization.
