Derivative-informed operator learning (DIOL) uses examples of an operator's outputs and how they change under perturbations of its inputs. Learning these sensitivities can improve accuracy with fewer training examples. The approach applies to maps between function spaces, including those defined by dynamical systems, optimization problems, and parametric PDEs.

Derivative-informed neural operators (DINOs) implement this idea with neural networks. For example, a DINO can learn both the flow around an obstacle and how the flow changes as we vary the obstacle's shape.

<nav class="diol-links" aria-label="Derivative-informed operator learning topics">
  <a href="#training-neural-operators">Training</a>
  <a href="#improved-generalization-per-unit-compute">Computational cost</a>
  <a href="#dinos-for-bayesian-inference">Bayesian inference</a>
  <a href="#dinos-for-pde-constrained-optimization-under-uncertainty">PDE optimization</a>
  <a href="#dimension-reduction-and-approximation-analysis">Approximation theory</a>
</nav>

For a hands-on introduction, see our [operator learning tutorial](https://github.com/dinoSciML/operator_learning_intro). [hIPPYflow](/software/#hippyflow) constructs reduced bases for neural surrogates, [hIPPYlib](/software/#hippylib) solves inverse problems, and [SOUPy](/software/#soupy) supports optimization under uncertainty. See also the [original DINO paper](/publications/#dino).

## Training neural operators

### Conventional neural operator training
Neural operators are neural network surrogates for maps on function spaces, where the neural network parametrization is *independent* of a specific numerical discretization of the target map. They are useful whenever the object being learned is an operator rather than a finite-dimensional vector-to-vector map; parametric PDE solution maps are a central example. Neural operators are typically trained in the $$L^2_\mu$$ parametric Bochner space.

$$\min_w \mathbb{E}_{m \sim \mu}\left[\|u(m) - u_w(m)\|^2_{\mathcal{U}} \right]$$


### DINO training
Derivative-informed neural operators ([DINOs](https://www.sciencedirect.com/science/article/pii/S0021999123006502)) are neural operators that are trained to learn both an operator and its (Fréchet) derivatives, that is the training is formulated in the  $$H^1_\mu$$ Bochner space (or $$H^k_\mu$$ with $$k\in \mathbb{N}$$).


$$\min_w \mathbb{E}_{m \sim \mu}\left[\|u(m) - u_w(m)\|^2_{\mathcal{U}} + \|\mathcal{D}u(m) - \mathcal{D}u_w(m)\|^2_{HS(\mathcal{M},\mathcal{U})} \right]$$

## Advantages of DINO


### Improved generalization per unit compute

Derivatives (e.g., Jacobians) of operator maps can often be computed, approximated, or compressed at a significantly lower cost when compared to the function output itself. This happens in many settings, including implicit models, adjoint-enabled simulators, and time-stepping methods. As a concrete example, consider an implicitly defined parametric PDE map in a strong residual form.

$$ m \mapsto u(m) \quad \text{such that} \quad R(u,m) = 0 $$

By the implicit function theorem, differentiating the residual equation gives a linearized PDE solve for the derivative. In this setting, the derivative can be computed efficiently as follows.

$$\mathcal{D}u(m) = - \left[\frac{\partial R (u,m)}{\partial u}\right]^{-1}\frac{\partial R(u,m)}{\partial m} $$

With a sparse direct solver, we can factor the linearized operator once at each input and reuse the factors for many derivative directions. This makes it possible to compress the Jacobian without forming the full matrix. Reusing preconditioners or implicit time-stepping solvers can offer similar savings. In our experiments, these extra derivative data improved $L^2_\mu$ accuracy for a fixed budget of training data generation.

### Improved accuracy in optimization and inference tasks

Many tasks regarding the decision support of complex physical systems can
1. be formulated as optimization problems, or 
2. require derivative information for their efficient solution. 

Such tasks include Bayesian inference, stochastic optimization (including optimal design and optimal control), and optimal experimental design. DINOs are uniquely suitable to these tasks as they control not only the operator approximation error but also its derivative(s). These lead to more accurate approximations of optimization gradients and stationary points.

For PDE-constrained optimization, this connection is direct: the objective depends on the PDE solution through a composition, so the chain rule makes optimization errors depend on both the surrogate state error and surrogate derivative error. By training in the DINO loss, one controls the operator and Jacobian errors needed to control gradients, stationary points, and, in appropriate settings, optimal values and optimizers.

For example, consider a reduced PDE-constrained optimization problem

$$ \min_m f(m) = F(u(m)) \quad \text{such that} \quad R(u,m)=0, $$

and let $$m^\star$$ be the true minimizer and $$m^\dagger$$ the minimizer obtained with a surrogate $$u_w$$. Schematically, the chain rule gives

$$
\begin{aligned}
\|\nabla f(m^\dagger) - \nabla f(m^\star)\|^2
&\lesssim \|u(m) - u_w(m)\|^2 \\
&\quad + \|\mathcal{D}u(m) - \mathcal{D}u_w(m)\|^2.
\end{aligned}
$$

Assuming local strong convexity near $$m^\star$$, this further controls the optimizer and optimality gap:

$$
\begin{aligned}
\|m^\dagger - m^\star\|^2
&\lesssim f(m^\dagger) - f(m^\star) \\
&\lesssim \|\nabla f(m^\dagger) - \nabla f(m^\star)\|^2 \\
&\lesssim \|u(m) - u_w(m)\|^2 \\
&\quad + \|\mathcal{D}u(m) - \mathcal{D}u_w(m)\|^2.
\end{aligned}
$$

<img src="/assets/images/optgap.png" width="800" loading="lazy" alt="Difference in the true objective at the surrogate and true minimizers" />

These bounds illustrate the need to control operator errors for surrogate derivatives as well as for their outputs.

Versions of this argument are made precise in the following results:

- Theorem 5 and Corollary 6 of our [LazyDINO paper](https://www.jmlr.org/papers/volume27/25-0858/25-0858.pdf) for inverse problems.
- Proposition 3.1 of our [SISC paper](https://epubs.siam.org/doi/abs/10.1137/23M157956X?journalCode=sjoce3) for PDE-constrained optimization under uncertainty.
- Theorem 2.1, Proposition 2.2, and Theorems 3.1 and 3.2 of our [shape DINO preprint](https://arxiv.org/pdf/2603.03211) for shape optimization.
- Propositions 2.1 and 2.2 of our [DIFNO preprint](https://arxiv.org/pdf/2512.14086) for generic neural-operator-approximated deterministic optimization problems.


### DINOs for Bayesian Inference

In two JMLR papers led by [Lianghao Cao](https://www.lianghaocao.com/home), we use derivatives of the parameter-to-observable map to accelerate Bayesian inversion.

In [geometric MCMC](https://www.jmlr.org/papers/v26/24-0745.html), a DINO approximates the local geometry of the posterior to propose samples. A second acceptance step uses the original model to correct for surrogate error. In our experiments, this approach generated effective samples 3 to 9 times faster than geometric MCMC using the original model.

[LazyDINO](https://www.jmlr.org/papers/v27/25-0858.html) addresses repeated inference as new observations arrive. We train the surrogate once, then use it to fit a transport map for each dataset. The map concentrates its nonlinear transformations in a low-dimensional subspace. We show how derivative information guides the choice of this subspace and controls the error introduced by using the surrogate in variational inference.


### DINOs for PDE-constrained Optimization Under Uncertainty

Please see our [SISC paper](https://epubs.siam.org/doi/abs/10.1137/23M157956X) on efficient PDE-constrained optimization under uncertainty, led by my collaborator [Dingcheng Luo](https://dc-luo.github.io/), and our [shape DINO preprint](https://arxiv.org/abs/2603.03211). We compare DINOs against conventional $$L^2_\mu$$ neural operators (NO) and reference PDE solver based benchmark. Generally our results demonstrate that DINOs are $$10\times$$ more accurate than NO and $$10 \times$$ more sample efficient than reference PDE solver-based implementations when only amortized over one risk-averse optimization problem. When amortizing over many the benefits of DINO increase substantially. 


DINOs are able to control viscous flow fields with expensive-to-estimate risk measures ([CVaR](https://en.wikipedia.org/wiki/Expected_shortfall)) at $$\mathcal{O}(10^7)$$ online speedup, with little loss of accuracy. 

#### Uncontrolled flow field
<img src="/assets/images/v_uncontrolled_2.png" width="800" loading="lazy" alt="Uncontrolled flow past an obstacle showing recirculation in its wake" />

#### Optimally controlled flow field
<img src="/assets/images/v_controlled_2.png" width="800" loading="lazy" alt="Flow past the obstacle after optimal control reduces recirculation" />



### Application to 2011 Tōhoku earthquake

Through our NSF RISE grant, with collaborators Thorsten Becker, Simone Puel and Umberto Villa we are solving Bayesian inverse problems surrounding the 2011 M9 earthquake. Specifically we seek to infer the subsurface elastic properties as well as the fault slip, both under uncertainty.


<img src="/assets/images/3D_mesh_Japan_1.png" width="800" loading="lazy" alt="Three-dimensional computational mesh for the 2011 Tohoku earthquake model" />

*Image courtesy of my collaborator Simone Puel.*

## Dimension reduction and approximation analysis

For high-dimensional problems, storing a full Jacobian at every training point can be prohibitively expensive. Which input and output directions should we retain?

In [Dimension Reduction for Derivative-Informed Operator Learning](https://www.jmlr.org/papers/v27/25-1861.html) (JMLR, 2026), led by [Dingcheng Luo](https://dc-luo.github.io/), we study how accurately a reduced basis neural operator can learn a map and its derivatives.

Input principal component analysis (PCA) selects directions of greatest input variance. A derivative-informed subspace captures directions to which the output is most sensitive. In our experiments, derivative-informed subspaces and output PCA generally gave smaller Sobolev errors. Input PCA could require more basis vectors and training samples to achieve comparable accuracy.

[Theorem 12](https://www.jmlr.org/papers/volume27/25-1861/25-1861.pdf#page=17) establishes universal approximation in Gaussian Sobolev norms. [Theorem 13](https://www.jmlr.org/papers/volume27/25-1861/25-1861.pdf#page=18) quantifies how the choice of basis, the number of samples, and the network size affect the approximation.

### Approximation rates

Under the assumptions of Theorem 13, the bounds for the mean squared errors in the operator and its derivative have three main contributions.

- **Basis truncation.** For rank $$r$$, the projection terms are bounded by weighted sums of the discarded input and output eigenvalues. If both spectra decay as $$\mathcal{O}(i^{-p})$$ with $$p>1$$, the resulting bound is $$\mathcal{O}(r^{1-p})$$.
- **Sampling.** With $$N$$ independent samples, the expected contribution from estimating each basis is $$\mathcal{O}(\sqrt{r/N})$$. A positive eigengap $$\delta_r$$ between the retained and discarded modes gives the additional bound $$\mathcal{O}(1/(N\delta_r))$$, which scales as $$N^{-1}$$ at fixed rank.
- **Network approximation.** For a target in $$H^m_\gamma$$ with $$m\geq 2$$ and fixed rank $$r$$, a $$\mathrm{ReLU}^k$$ network ($$k\geq 2$$) of size $$\mathcal{O}(\varepsilon^{-r/(m-1)})$$ and depth $$\mathcal{O}(\log(1/\varepsilon))$$ suffices to make both squared network approximation errors smaller than $$\varepsilon$$.

These bounds illustrate the tradeoff in choosing the rank. Retaining more directions reduces the projection error, but increases the dimension of the map the network must learn.
