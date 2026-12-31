---
title: "About"
description: "Thomas O'Leary-Roseberry, Assistant Professor of Mathematics at Ohio State, studies derivative-informed operator learning, inverse problems, and optimization."
layout: profile
sitemap: true
permalink: /
author_profile: true
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "@id": "{{ '/' | absolute_url }}#person",
  "name": "Thomas O'Leary-Roseberry",
  "knowsAbout": ["Derivative-informed operator learning (DIOL)", "Derivative-informed neural operators (DINOs)", "Inverse problems", "Stochastic optimization"],
  "jobTitle": "Assistant Professor of Mathematics",
  "worksFor": {
    "@type": "CollegeOrUniversity",
    "name": "The Ohio State University",
    "url": "https://www.osu.edu"
  },
  "url": "https://tomoleary.github.io",
  "sameAs": [
    "https://scholar.google.com/citations?user=tEvw5mgAAAAJ",
    "https://math.osu.edu/people/oleary-roseberry.1",
    "https://www.linkedin.com/in/tomor",
    "https://github.com/tomoleary"
  ]
}
</script>

I am an <a href="https://math.osu.edu/people/oleary-roseberry.1/">Assistant Professor of Mathematics</a> at The Ohio State University.

I develop numerical methods for inference, prediction, and optimization under uncertainty in complex physical systems. My research draws on numerical analysis, stochastic optimization, and scientific machine learning to tackle problems in which the unknowns are functions and each simulation is expensive. One approach I study is <a href="/research/#derivative-informed-neural-operators">derivative-informed operator learning</a>, which uses both the values and derivatives of a map between function spaces to learn an efficient approximation of that map.

I earned my PhD in Computational Science, Engineering, and Mathematics at the <a href="https://www.oden.utexas.edu/">Oden Institute</a> at The University of Texas at Austin, advised by <a href="https://users.oden.utexas.edu/~omar/">Omar Ghattas</a> and <a href="https://heimbach.wordpress.com/">Patrick Heimbach</a>. I previously studied Engineering Mechanics and Mathematics at the University of Wisconsin&ndash;Madison.

<h2 class="highlights">Research highlights <a href="/publications/">All publications &rarr;</a></h2>

{% for item in site.data.highlights %}
<article class="featured">
  <img src="/assets/images/{{ item.image }}" alt="{{ item.alt }}" loading="lazy">
  <div>
    <h3><a href="/research/#{{ item.topic }}">{{ item.title }}</a></h3>
    <p>{{ item.description }}</p>
    <a href="{{ item.paper }}">{{ item.label }}</a>
  </div>
</article>
{% endfor %}

## News

<ul class="updates">
  <li><time>Spring 2027</time><span markdown="span">I'll be co-teaching [MATH 8610](https://math.osu.edu/courses/math-8610): Variational and Geometric Methods in Optimization with Wonjun Lee at Ohio State.</span></li>
  <li><time>December 2026</time><span markdown="span">I'm hiring a Visiting Assistant Professor in operator learning and computational mathematics at Ohio State, starting August 15, 2027. [View the ad on MathJobs](https://www.mathjobs.org/jobs/list/29761) or [apply through Ohio State](https://osu.wd1.myworkdayjobs.com/OSUCareers/job/Columbus-Campus/Visiting-Assistant-Professor_R164869).</span></li>
  <li><time>September 2026</time><span markdown="span">I received an AFOSR Young Investigator Research Program (YIP) award for *Decision-Oriented Operator Learning for the Optimization and Inference of Complex Systems Modeled by PDEs*.</span></li>
</ul>

## Current Research Funding

- Air Force Office of Scientific Research (AFOSR) YIP (2026&ndash;2029)
- [NSF RISE 2425922](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2425922) (2024&ndash;2027)
- [NSF OAC 2313033](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2313033) (2023&ndash;2027)
- [NSF DMS 2324643](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2324643) (2023&ndash;2027)


<!-- **[NSF RISE Award 2425922](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2425922)&nbsp;&nbsp;2024&ndash;2027**&nbsp;&nbsp; A Bayesian Inference Framework for Learning Earthquake Cycle Deformation Processes Across Scales via Novel Neural Operators (PI Omar Ghattas, Co-PIs Thorsten Becker and Thomas O'Leary-Roseberry) **$832,277**

**[NSF OAC Award 2313033](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2313033)&nbsp;&nbsp;2023&ndash;2026**&nbsp;&nbsp; The Best of Both Worlds: Deep Neural Operators as Preconditioners for Physics-Based Forward and Inverse Problems (PI Omar Ghattas, Co-PI Thomas O'Leary-Roseberry) **$600,000**

**[NSF DMS Award 2324643](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2324643)&nbsp;&nbsp;2023&ndash;2026**&nbsp;&nbsp; Co-Design of Neural Operators and Stochastic Optimization Algorithms for Learning Surrogates for PDE- Constrained Optimization Under Uncertainty (PI Raghu Bollapragada, Co-PIs Omar Ghattas and Thomas O'Leary-Roseberry) **$499,792** -->
