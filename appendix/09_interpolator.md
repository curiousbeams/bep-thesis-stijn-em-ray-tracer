---
title: Interpolation tools
label: appendix-a
numbering:
  enumerator: A.%s
site:
  outline_maxdepth: 2
---

EM Ray Tracer provides users the ability to model arbitrary optical setups for electron microscopes. They should be able to specify the field of their components and consequently use them within a system. Generally these fields are found using FEM methods and consequently sampled with no known underlying smooth analytical solution. To trace through the component, EM Ray Tracer uses $n$th order derivatives of the field which requires smooth differentiable functions.

The solution to this contradiction is to interpolate the sample points supplied by the user using smooth basis functions. Fortunately, various methods for this have been discovered/created in the last century, choosing the most suitable method describes the main goal of this section.

The tools presented below each specializes for a different use case. The B-spline is capable of doing many things on a very broad range of data shapes. The linear interpolator is a much lighter interpolator that negates unnecessary complexity for lower computation time. The Fourier solver instead solves the Laplace equation in Fourier space in order to solve a very specific problem efficiently.

(sec-bspline)=
## B-spline

EM Ray Tracer often uses sampled functions where the underlying analytical description is unknown. These functions can be positioned on $N$ dimensional grid and output $M$ dimensional tensors at each point. But since the derivatives had to be found at arbitrary points, a smooth interpolation method was required.

### Approach

It was initially attempted to use a finite-window polynomial least-squared approach where around each spline of interest the points around (order+1) were used to fit a polynomial basis. Chebyshev polynomials were used as they provide optimized orthogonality on the domain $[-1,1]$. Due to this domain requirement, the span had to be moved and rescaled to sit within the optimal domain for each window.

After implementation, tests on the interpolator quickly showed an important flaw. This method does not enforce the continuity ($C^2$ at minimum preferably) between the polynomials of each spline and therefore was too local. At each datapoint, a discontinuity of the derivative could be seen which created unstable behavior in the solver, as illustrated below.

::::{figure}
:label: fig-windowed-polynomials

:::{figure} /figures/windowpol1.png
:label: fig-windowpol-data
:alt: Random illustrative dataset of points

Random illustrative dataset of points
:::

:::{figure} /figures/windowpol2.png
:label: fig-windowpol-windows
:alt: Windowed interpolation

Windowed interpolation performed between any two point using 3th order polynomials
:::

:::{figure} /figures/windowpol3.png
:label: fig-windowpol-splines
:alt: Resulting splines

Resulting splines with mismatching derivatives at connection points
:::

Figures depicting derivative mismatch in windowed polynomials
::::

This flaw was fundamental, therefore a different interpolation method was investigated.

(sec-bspline-implementation)=
### Implementation

An interpolation method that does naturally enforce continuity in higher derivatives is the B-spline [@deBoor1978]. It uses local basis functions of polynomial order $p$ positioned on knots. They are local in the sense that the basis function at knot $i$ will return to exactly 0 at the $(i+p-1)$'th knot. Each basis function on a knot is defined in such a way that the sum of all basis functions (without coefficients) is 1 everywhere. In addition, it enforces $C^{p-1}$ continuity everywhere for order $p$.

The 0th order basis function is simply the rectangular function:

$$
B_{i,0}(t)=
\begin{cases}
  1 & \text{if } t_i \le t < t_{i+1}, \\
  0 & \text{otherwise.}
\end{cases}
$$

Higher order basis functions are created using the Cox-de Boor recursion formula.

$$
B_{i,k}(t) =
\frac{t - t_i}{t_{i+k} - t_i}\, B_{i,k-1}(t)
+ \frac{t_{i+k+1} - t}{t_{i+k+1} - t_{i+1}}\, B_{i+1,k-1}(t),
\quad k \ge 1 .
$$

The first few orders of the basis functions are illustrated in [](#fig-bspline-basis).

```{figure} /figures/bspline_basis.png
:label: fig-bspline-basis

Figure illustrating the first few order basis function shapes positioned at different knots [@YADAV2020]
```

As these basis functions are defined by their surrounding knots, variable knot spacing can be used. The implementation of B-spline in EM Ray Tracer presents the user with two options in how the B-spline knots are setup. Either the number of knots is equal to the number of data points $+\,p+1$, which gives the same number of coefficients as data points which results in exact interpolation — the interpolation completely agrees with the data points. Since the number of coefficients and data points match, the solution is found using Gaussian elimination and no least-squares is needed.

Alternatively, a lower number of knots can be used than data points. This results in a least squares fit of the basis functions to the data. To provide additional smoothing, a penalty is added to the least-squares fit that penalizes large values in derivatives (default second order) [@Eilers1996]. This least-squares problem is presented in {eq}`eq-leastsquares-bspline`.

```{math}
:label: eq-leastsquares-bspline
0=\frac{\partial\left(\lVert y-Bc\rVert^2 + \lambda\lVert Dc\rVert^2\right)}{\partial c}
```

Where $y$ is the output tensor from the datapoints, while $B$ is the design matrix build from the basis functions and the input data points $x$. $c$ is the coefficient tensor, $\lambda$ is the dial that adjusts the strength of the smoothing. $D$ is the finite difference matrix that computes the $n$th finite difference from the coefficients.

Instead of standard least-squares methods such as QR and SVD, the B-spline uses Cholesky solve. In order to perform this type of fitting, {eq}`eq-leastsquares-bspline` has to be normalized as shown below, with $P=D^\top D$.

$$
(B^\top B + \lambda P)\,c= B^\top y
$$

Cholesky solve is used over the other more conventional solvers for 2 reasons. Cholesky solver allows fewer operations for systems with a large number of data points and relatively few coefficients. It reduces the number of operations by a factor of 2 in the final solving process [@trefethen1997numerical]. This comes at the cost of normalizing the matrices which raises the floating point error and lowers the accuracy of the least square for dense knot tensors. This is acceptable as the purpose of this implementation is to use a far lower number of knots than data points to make the fit cheaper. If a highly accurate fit is required, true interpolation should be used.

Another benefit of Cholesky solve is the automatic detection of an ill-conditioned system. It will simply indicate it failed instead of returning poor fits, its failure directly points at the Schoenberg-Whitney condition not being met.

The choice whether to use exact interpolation vs the fit depends on various considerations. It is generally recommended to use the exact interpolation with exception to two cases. When it is used to smooth the data due to non-physical values being present, this can occur for noise from a physically sampled field or a field with undesired discontinuities. Secondly, the interpolation on a dense grid will store far more coefficients than a fit would. Fitting the field instead would make computations with the field cheaper.

The implementation of the B-spline also takes into account multi-dimensional inputs and outputs. This is essential for the efficient use of the B-spline in processing 3D-fields and components containing multiple fields.

Various extrapolation options are in place as well. The default raises an error as to warn the user of any accidental usage. Another option is `"clamp"` which clamps the field outside the sampled space on the boundary values. Finally, there is the smoothof option which smooths the edges off smoothly to 0 at the same order as the B-spline. These tails are called Hermite polynomial tails and go to exactly 0 within the default 10% of the total range on that axis.

## Linear interpolator

Certain sections in the software sufficed with much simpler interpolation methods. As a result the Linear interpolator was implemented to prevent the unnecessary large computation that would occur with first order interpolating B-spline. B-spline sets up a matrix to solve in order to find the coefficient of all basis functions, this setup is relatively large and scales with $\mathcal{O}(N)$, with $N$ the number of data points. Linear interpolator instead retains the original data points and simply interpolates on call. The interpolation consists of finding the neighboring data points of the requested point and then performing a linear interpolation on them. This search request uses `torch.searchsorted` which implements binary search, which scales with $\mathcal{O}(\log N)$ [@knuth1998taocp3_621].