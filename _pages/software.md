---
title: "Software"
layout: profile
sitemap: true
permalink: /software/
author_profile: true
classes: software-page
---

I develop software for inference, prediction, and optimization in complex physical systems. I also build software to explore whatever catches my interest, including computational art, academic genealogy, and music history.

<details class="page-topic" id="tutorials" markdown="1">
<summary>Tutorials</summary>

### [operator_learning_intro](https://github.com/dinoSciML/operator_learning_intro)
{: #operator_learning_intro }

This tutorial introduces neural operators through examples of learning maps between function spaces. For the mathematical formulation, see [derivative-informed operator learning](/research/#derivative-informed-neural-operators).

*This tutorial is a bit of a stub now, I hope to expand it substantially soon*

</details>

<details class="page-topic" id="research-software" markdown="1">
<summary>Research Software</summary>

### [hippylib](https://github.com/hippylib/hippylib)

hIPPYlib is a Python library for large-scale deterministic and Bayesian inverse problems governed by partial differential equations. It provides scalable adjoint-based algorithms, Hessian-based methods, and uncertainty quantification tools built on finite element discretizations and parallel linear algebra.


### [hippyflow](https://github.com/hippylib/hippyflow)

hIPPYflow provides tools for constructing dimension-reduced neural network surrogates for parametric PDE maps. It automates model-based input and output dimension reduction, including active subspaces, Karhunen-Loeve expansions, and proper orthogonal decomposition, for use in efficient surrogate modeling.


### [soupy](https://github.com/hippylib/soupy)

SOUPy is a Python package for stochastic PDE-constrained optimization under high-dimensional uncertainty. It supports risk measures such as mean, variance, and superquantile/CVaR, along with chance constraints, state constraints, and parallel derivative-based optimization algorithms.


### [hessianaveraging](https://github.com/tomoleary/hessianaveraging)

hessianaveraging implements Hessian-averaged Newton methods for stochastic and finite-sum optimization in JAX. The code accompanies our work on [Hessian averaging and adaptive gradient sampling](/research/#hessian-averaging) for efficient second-order optimization.

</details>

<details class="page-topic" id="hobby-projects" markdown="1">
<summary>Hobby Projects</summary>

### [alphaflow](https://github.com/tomoleary/alphaflow)

AlphaFlow is a computational art and PDE visualization project for word-shaped cutout domains. It builds letter-void meshes with Gmsh, solves flow, elasticity, and Helmholtz examples with FEniCSx, and renders high-resolution geometry-aware visualizations with PyVista.

<div class="software-gallery">
  <img src="/assets/images/alphaflow_flow.png" alt="AlphaFlow flow visualization" />
  <img src="/assets/images/alphaflow_elasticity.png" alt="AlphaFlow elasticity visualization" />
  <img src="/assets/images/alphaflow_helmholtz.png" alt="AlphaFlow Helmholtz visualization" />
</div>

### [MGPAncestry](https://github.com/tomoleary/MGPAncestry)

MGPAncestry builds advisor-ancestry graphs from the Mathematics Genealogy Project. It scrapes and caches advisor lineages, exports reusable graph data, and renders DOT, PNG, PDF, or SVG ancestry diagrams with highlighted paths and shared ancestors.

### [Ohio State Math Faculty Genealogy](https://osucompmath.github.io/math-genealogy/)

This interactive graph lets you trace Ohio State mathematics faculty members' academic lineages and discover which advisors they share across research areas.

### [Dead Shows Archive](https://deadshows.github.io/)

Dead Shows Archive is an independent project that brings together concert recordings, song histories, and musician lineups to explore how the Grateful Dead's live performances evolved over three decades.

</details>

{% include topic-links.html %}
