
# Discussion

This chapter will discuss various asymmetries and inaccuracies found
throughout EM Ray Tracer. These include the divergence of the field
expansion, the convention in truncation, B-spline accuracy evaluation
and an comparison between the Larmor rotation fit and the direct fit for
rotation.

## Truncation divergence

for $r>a$ the Laplace expansion diverges for the Glaser magnetic field
and Schiske electro static field. This property of the Laplace expansion
can be analytically shown by evaluating for what $r$ the infinite sum
resulting from the Laplace expansion converges[@Gluck2011]. It converges
faster the lower the fraction $\frac{r}{a}$ is and thus for a low order
trace, results using high fraction values of $\frac{r}{a}$ need to take
into account that it will be much less accurate.

This convergence requirement is not limited to the Glaser and Schiske
analytical fields but to any smooth profile. It is in general found by
checking the equality: $$\begin{equation}
    \label{eq: divergence condition}
    r < R(z) = \min_k |z - z_k|
\end{equation}$$ Where $z_k$ is the complex position of the pole or
singularity. For Glaser and Schiske, $z_k=\pm ia$ which is found by
realizing that $\frac{1}{1+(\frac{z}{a})^2}$ has singularities at these
$z$ values. This evaluation can be performed on any analytical function
describing a round or multipole field component.

The same consideration should be made for sampled field components. The
condition described in
[\[eq: divergence condition\]](#eq: divergence condition){reference-type="ref+label"
reference="eq: divergence condition"} is only true for analytical
profiles. Splines however are not analytical at the knots while between
knots the field is described by a polynomial which converges fully in a
finite series. The knot positions introduces jumps in the expanded
field, these scale with $r^n$ where n is the order of the B-spline. Thus
when the sampled axial profile has very strong n-th derivatives, the
error becomes large.

There is currently no check or measure present in EM Ray Tracer that
verifies good convergence of the series.

## Truncation field vs strict

The complete tracing process requires specification of the order at
which this will be performed. It is chosen as the convention to only
truncate the field expansion at this order while the ODE solver
([\[eq:non-paraxialEOM\]](#eq:non-paraxialEOM){reference-type="ref+label"
reference="eq:non-paraxialEOM"}) is kept in its full untruncated form.
The expansion of the fields at force level are truncated up to order n
and the potentials at the energy level are truncated to order n+1, this
is applied to the terms $r^k$ .\
This convention is more accurate and efficient at higher order but does
retain non-nonlinearities at order 1. As a result non-paraxial at order
1 is not the same as the paraxial solver. This is explained by two
causes of non-linearity.

1.  Due to the presence of $w,(1+x^2)$ and $x'y'$, these are the
    untruncated geometric terms in the non-paraxial solver.

2.  Paraxial enforces strictly that only linear terms are present. In
    non-paraxial order 1 the electrostatic potential is allowed to have
    terms up to order 2 in order to preserve the potential relation.
    This asymmetry results in the paraxial being truly linear while
    non-paraxial order one keeps non-linearity only in the
    electro-static field term.

This theory was evaluated by tracing rays in various conditions. This
evaluation confirmed the theories presented in this section according to
the following observations.

- Manually patching the geometric terms in the non-paraxial solver
  removed nonlinear behavior for magnetic lenses. In contrary,
  electro-static lenses still showed nonlinear behavior.

- By also manually patching the electrostatic potential expansion to
  strict first order. The electrostatic field ended up showing strict
  linear behavior as well.

## Larmor rotation accuracy and limitations

An evaluation can be performed on how well the Larmor rotation estimate
is performed using a direct fit and a Larmor integral fit. The
comparison was performed on a Glaser magnetic lens of various strengths
and $a=1\,$mm. It was compared to the analytical rotation in case of the
infinite spanning lens.

<figure id="fig:rot_comparison" data-latex-placement="H">
<img src="./figures/rot_comparison.png" style="width:100.0%" />
<figcaption>Results of comparison between direct fit, Larmor fit and
theory. A step size of 0.01 mm was used for a Glaser lens wiht <span
class="math inline"><em>a</em> = 1 </span>mm, the Larmor integrator uses
10001 points equally spaced over the components span. The component span
starts form <span class="math inline">−100<em>a</em></span> and ends at
the gaussian reference plane.</figcaption>
</figure>

[4.1](#fig:rot_comparison){reference-type="ref+label"
reference="fig:rot_comparison"} presents the results of the rotation
comparison. The top graphs presents the curve the rotation should follow
base upon the analytically solving the rotation integral. The Larmor and
direct fit results that were found are overlaid.

The bottom figure plots the difference error for both fitting methods.
The Larmor fit seems to scale linearly with the strength of the magnetic
field while the direct fit seems to instead follow a quadratic curve
with the strength of the magnetic field. On this domain the direct seems
to provide a better estimate.

The results found from the comparison can be explained using two
different causes. The Larmor fit error increasing negatively and
proportionally to the magnetic field strength is likely the result of
the finite component length. It explains why the error increases with a
stronger magnetic field as that also increases the rotation induced by
the not evaluated region. Manually varying the position at which the
components starts verifies this as the error increases when shortening
the span.

It is believed the direct fit suffers from the same phenomena which
induces a negative error. However the direct fit likely also includes a
different error which is positive and thus gives the impression of a
higher accuracy. This other error was harder to identify precisely.

Various parameters were changed to see their effect on this non-linear
error. It was quickly established the shape is not parabolic as the
error generally approaches and takes the same slope as the Larmor fit at
low $B_0$. Likewise, the initially suspected cause thought of was the
non-linear tracing give the direct fit room to fit to some higher-order
aberrations. However the same non-linear curve showed when tracing with
paraxial.

As a result, this error contribution for the direct fit is yet to be
explained and is currently outside of the scope of this report.

## Ringing of B-spline

In this section a common cause of ray divergence is discussed. Runge's
phenomena causes polynomials fitted to sample points to oscillate
heavily if the order is too high and the number of sample points is too
low. A clear example is visualized in
[4.2](#fig:Runge){reference-type="ref+label" reference="fig:Runge"}

<figure id="fig:Runge" data-latex-placement="H">
<img src="./figures/ringing.png" style="width:80.0%" />
<figcaption>Clear example of ringing due to too few samples and to high
order. Order 7 with 2 mm spacing, originates as on-axis profile sliced
from a 3D field that did not converge</figcaption>
</figure>

To prevent this phenomena (often called ringing) from happening, a
number of countermeasures were taken within EM Ray Tracer.

- Instead of a global high-order polynomial. Splined interpolation was
  used to lower the order of the polynomials used to fit.

- Data is allowed to be fitted with fewer knots then data points.
  Consequently, unstable higher derivatives are smoothed which would
  cause ringing otherwise. Even more smoothing can be achieved by using
  the optional nth order penalty in the least-squares fit, see [appendix
  A](#sec:bspline implementation).

- If known, analytical profiles can be specified which avoids
  interpolation altogether, see
  [2.3.2](#sec: analytic input){reference-type="ref+label"
  reference="sec: analytic input"}.

However, ringing can still occur as
[4.2](#fig:Runge){reference-type="ref+label" reference="fig:Runge"} uses
many of these tricks already. In this case, the ringing can only be
removed by lowering the order or increasing the number of sample points
at positions with large gradients. The profile in
[4.2](#fig:Runge){reference-type="ref+label" reference="fig:Runge"} only
has 2 visible peaks near the end, by re spacing the points such that
they are more dense around these regions with large gradients, Runge
oscillation is minimized. For 3D fields, variable spacing is currently
not supported and as such the number of total points has to be
increased.

## Comparison of Rose's corrector results

This section evaluates the results found using Rose's corrector in
[3.5](#sec: Result Rose){reference-type="ref+label"
reference="sec: Result Rose"}.

<figure id="fig: rose eval" data-latex-placement="H">
<img src="./figures/Rose_eval.png" style="width:100.0%" />
<figcaption>Visual error evaluation of Rose’s hexapole
corrector</figcaption>
</figure>

The same setup was simulated to various hexapole strengths. Each
simulation consists of a trace, an iterative grid optimization for the
probe plane position and an aberration fit on a 5th order axial basis.
The value of $K^*$ is determined by least square solving a parabola
through the 3 points and evaluating for what $K$ the $C_{30}$ equals 0.\
This corrector setup was compared to the theory in various ways. It
evaluates the found difference in $C_{30}$ using
$\Delta C_{30}=-\frac{2}{3}K^2Lh^4$. Here $K$ is the total design
hexapole strength from which the field is setup. $L$ is the length of
the field hexapole, i.e. $40$ mm. $h$ is the ratio between the $w$
position at H1 and $\omega$ slope at the probe plane.\
The simulation found the hexapole strength at which $C_{30}$ cancels to
be at $K^*=21449$ m^−2^, the theory instead predicted $K^*=21412$ m^−2^
which results in a relative mismatch of $0.172\%$ as shown in the right
figure of [4.3](#fig: rose eval){reference-type="ref+label"
reference="fig: rose eval"}.

The simulation $C_{30}$ results are compared to the ideal theory at
various hexapole focusing strengths, precisely: $0.5K,K,1.5K$. It is
shown that strong enough hexapoles will over correct for the $C_{30}$ of
the Glaser fields. Consequently a negative spherical aberration is found
at the probe plane. Furthermore, the expected $|A_2|$ or $C_{23}$ from
the first hexapole at $K^*$ was found to differ by $-0.339\%$.

::: {#tab:pair_strength}
  Strength     $z_\mathrm{probe}$ \[mm\]   $h$ \[mm\]   $C_{30}$ \[mm\]     $|A_2|$ \[nm\]
  ----------- --------------------------- ------------ ----------------- --------------------
  $0.50\,K$            412.4990              3.8757       $+2.06962$           $0.4283$
  $1.00\,K$            412.5000              3.8757       $+0.01211$      $7.5\times10^{-7}$
  $1.50\,K$            412.5016              3.8757       $-3.38396$           $3.366$

  : Fitted probe-plane aberrations of the hexapole pair, each strength
  evaluated at its own least-RMS plane. $K$ is the design strength.
:::

The gaussian plane predicted by the theory of this setup is at exactly
$z_{probe}=412.5$ mm. The results of
[4.1](#tab:pair_strength){reference-type="ref+label"
reference="tab:pair_strength"} show that the iterative grid search used
for the least rms plane converges to the gaussian plane for $1.00 K$.
This is expected as $C_{30}$ is removed for this $K$ and thus only
defocus is minimized which characterizes the gaussian plane. For
non-zero $C_{30}$, the least rms plane generally uses $C_{10}$, defocus,
to cancel spherical aberration and minimize the spot size. This
phenomena is seen in
[4.1](#tab:pair_strength){reference-type="ref+label"
reference="tab:pair_strength"} as the plane that is found to minimize
least RMS is positioned in front of the gaussian plane for positive
$C_{30}$ and behind the gaussian plane for negative $C_{30}$.\
All of these results return a relative error below $0.6\%$. This can be
be explained as the theory uses an idealized rectangular hexapole field.
The simulation approximates this by uses a symmetric smooth off at the
edges to prevent discontinuities. This results in an increase in the
effective length $L$ compared to the theoretical model.
