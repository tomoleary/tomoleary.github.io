---
title: "Research"
seo_title: "Derivative-Informed Operator Learning & Optimization"
description: "Research on derivative-informed operator learning (DIOL), derivative-informed neural operators (DINOs), stochastic optimization, Bayesian inversion, and digital image correlation."
layout: single
classes: research-page
sitemap: true
permalink: /research/
author_profile: true
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "CollectionPage",
  "@id": "{{ page.url | absolute_url }}#research",
  "url": "{{ page.url | absolute_url }}",
  "name": {{ page.seo_title | jsonify }},
  "description": {{ page.description | jsonify }},
  "author": {"@id": "{{ '/' | absolute_url }}#person"},
  "about": ["Derivative-informed operator learning", "Derivative-informed neural operators", "Stochastic optimization", "Bayesian inversion", "Integrated digital image correlation"],
  "citation": [
    "https://www.jmlr.org/papers/v27/25-1861.html",
    "https://www.jmlr.org/papers/v27/25-0858.html",
    "https://www.jmlr.org/papers/v26/24-0745.html",
    "https://doi.org/10.1007/s10107-026-02354-0",
    "https://doi.org/10.1016/j.jcp.2026.115468"
  ]
}
</script>

I work at the intersection of numerical analysis, optimization, and scientific machine learning. I develop methods to infer physical properties from observations, predict how systems respond to changes, and optimize designs under uncertainty.

<details class="research-topic" id="derivative-informed-neural-operators" markdown="1">
<summary>Derivative-Informed Operator Learning</summary>

{% include research/dino.md %}

</details>

<details class="research-topic" id="stochastic-optimization" markdown="1">
<summary>Stochastic Optimization</summary>

How much information do we need at each step of an optimization algorithm? I study this question for objectives defined by an expectation or a finite sum.

$$\text{(Stochastic)} \quad \min_w f(w) =  \mathbb{E}_{\zeta \sim \pi}\left[F(w,\zeta) \right]$$

$$\text{(Finite-Sum)} \quad \min_w f(w) =  \frac{1}{N}\sum_{i=1}^N F_i(w)$$

### Hessian averaging

With my collaborator [Raghu Bollapragada](https://sites.google.com/view/raghub/home), we have developed efficient subsampled methods allowing both Hessian and gradient inexactness for the solution of stochastic and finite-sum minimization problems. The iterate update is of the form

$$ w_{k+1} = w_k - \alpha_k H^{-1}_k g_k$$ 

where $$H_k$$ and $$g_k$$ are Hessian and gradient approximations, and $$\alpha_k$$ is the step size.

We keep the number of Hessian samples fixed per iteration. To reduce sampling error, we average Hessians evaluated at earlier iterates and the current one.

$$\widehat{H}_k =  \sum_{i=0}^k \gamma_i \nabla^2 F_{S_i}(w_i),$$

where $$S_i$$ is an index set used in subsampled approximations of the Hessian at each iteration, and $$\gamma_i \in(0,1)$$ with $$\sum\limits_{i=0}^k \gamma_i = 1$$.

Under the assumptions of the papers below, the local convergence is superlinear. The table compares the decay of the local convergence factors. Our stochastic result holds in expectation, while the finite-sum result uses deterministic cyclic sampling.

|           | Stochastic                                           | Finite-sum                                           |
|-----------|------------------------------------------------------|------------------------------------------------------|
| [Na et al.](https://link.springer.com/article/10.1007/s10107-022-01913-5) | $$\mathcal{O}\left(\sqrt{\frac{\log k}{k}}\right) $$ | $$\mathcal{O}\left(\sqrt{\frac{\log k}{k}}\right) $$ |
| Our work | [$$\mathcal{O}\left(\frac{1}{\sqrt{k}}\right) $$](https://arxiv.org/abs/2408.07268) | [$$\mathcal{O}\left(\frac{1}{k}\right) $$](https://link.springer.com/article/10.1007/s10107-026-02354-0) |

### Adaptive gradient sampling

A small gradient sample can suffice far from a solution. As the gradient shrinks, sampling noise can obscure the search direction. We adapt the sample size to control this error relative to the gradient norm. The cost of estimating the gradient can therefore grow even as the Hessian sampling cost stays fixed.

<img src="/assets/images/CIFAR100comp.png" width="400" align="right" loading="lazy" alt="Comparison of optimization methods for image classification on CIFAR-100" />

For large neural networks, our diagonally averaged Newton method (Dan) stores one curvature estimate per parameter. This reduces storage for the Hessian approximation from quadratic to linear in the number of parameters. See the [JAX implementation](/software/#hessianaveraging) and [related publications](/publications/#hessian-averaging).

</details>

<details class="research-topic" id="inftyidic" markdown="1">
<summary>Integrated Digital Image Correlation</summary>

<img src="/assets/images/deformation_schematic_v2.png" width="400" align="right" loading="lazy" alt="Schematic of a material specimen before and after deformation" />

Can we infer where a material is stiff or compliant from photographs of a loading test? In work led by [Joseph Kirchhoff](https://jgkirchhoff.github.io/), we developed an infinite-dimensional formulation of integrated digital image correlation ($\infty$&ndash;IDIC).

We solve an inverse problem for the spatially varying material properties. Given a candidate field, an elasticity model predicts a displacement. We use that displacement to align the deformed image with the reference image, then update the field to reduce the image mismatch.

### Regularization and mesh refinement

We formulate the inverse problem in function space before discretizing it. An $H^1$ penalty favors smoothly varying properties, while total variation regularization allows sharp interfaces. In our experiments, refining the mesh required little change in the number of inexact Newton iterations or the regularization parameters.

See our [Journal of Computational Physics paper](https://doi.org/10.1016/j.jcp.2026.115468), [full citation](/publications/#integrated-dic), and [technology overview](https://utotc.technologypublisher.com/technology/54454).

The animations show how the same Bevo-shaped elastic modulus field is reconstructed under four loading conditions.

#### Compression

<img src="/assets/images/longhorn_compression.gif" width="800" loading="lazy" alt="Reconstruction of the elastic modulus, displacement, and image residual during compression" />

#### Tension

<img src="/assets/images/longhorn_tension.gif" width="800" loading="lazy" alt="Reconstruction of the elastic modulus, displacement, and image residual during tension" />

#### Bending down

<img src="/assets/images/longhorn_bending1.gif" width="800" loading="lazy" alt="Reconstruction of the elastic modulus, displacement, and image residual during downward bending" />

#### Bending up

<img src="/assets/images/longhorn_bending2.gif" width="800" loading="lazy" alt="Reconstruction of the elastic modulus, displacement, and image residual during upward bending" />

</details>

<script>
  function openResearchTopic() {
    const target = document.getElementById(location.hash.slice(1));
    const topic = target && target.closest('.research-topic');
    if (topic) {
      topic.open = true;
      target.scrollIntoView();
    }
  }

  window.addEventListener('hashchange', openResearchTopic);
  openResearchTopic();
</script>
