# Results

In this chapter, numerous examples of the software in use will be
presented. It is the intention to show what the software can do, how
efficient it is as well as the limitations currently present in EM Ray
Tracer.

## Linear SEM two condenser setup {#sec:linearsem}

This section provides an example of a conventional scanning electron
microscope(SEM) setup, specifically the two condenser. It is modeled
using linear thin optical components.
[3.1](#fig:SEM two condenser){reference-type="ref+label"
reference="fig:SEM two condenser"} depicts the trace or rays from a fan
entering the system.

<figure id="fig:SEM two condenser" data-latex-placement="H">
<img src="./figures/SEM.png" style="width:80.0%" />
<figcaption>Figure depicting visualization of SEM two condenser system
built from linear thin components</figcaption>
</figure>

The system is initialized by specifying each component and then
combining them into a optical system class. The trace is consequently
traced and visualized using the single plot method from standard plots.
Finally the least rms plane was found using the default gradient
optimizer, LBFGS.

## Glaser spherical aberration

This section present the result of a standalone Glaser magnetic lens. It
investigates how well the coefficient Cs or C30 is estimated using
different non-paraxial solvers and the found coefficient value is
compared to the Glaser aberration theory.

<figure id="fig:Cs Glaser" data-latex-placement="H">
<img src="./figures/glaser_spherical.png" style="width:100.0%" />
<figcaption>Evaluation of C30 or Cs aberration accuracy when compared to
the aberration theory of the Glaser magnetic field</figcaption>
</figure>

[3.2](#fig:Cs Glaser){reference-type="ref+label"
reference="fig:Cs Glaser"} presents the achieved accuracy from fitting
C30 to a Glaser magnetic lens of various strengths.\
This was performed by first direct fitting the rotation and consequently
removing the rotation from the output rays. Afterwards an aberration fit
was performed using the axial basis up to 5th order. The plane at which
the fit is performed was analytically determined by the Glaser lens
theory.\
The figure in top left corner presents the analytical results from the
aberration integral on the Glaser lens. Overlaid are the numerically
found results of a Glaser lens with various field strengths defined by
parameter $k^2$. The results are created using a 3th order non-paraxial
solver.\
The figure in the bottem left corner provides the relative difference
between between the exact and numerical solution. The error appears to
be on the order of $10^{-7}$.\
The figure on the right shows the relative result between the
theoretical value and the numerically found value for C30, it is
evaluated for the non-paraxial order 1,3,5,7. The first order solver
appears to be inaccurate with an error around $4\%$, while the higher
orders only have error at the order of $10^{-7}$ as presented for order
3 in the left bottom result.

## Analytic field optimization with soft edge aperture {#sec: optim analyt}

This section provides an example that demonstrates the optimization of a
user specified analytic field. The user specified the following around
the (arbitrary) analytical field in order to make internal parameters
learnable.

    p0 = torch.as_tensor(0,dtype=DTYPE)
    def profile(z: torch.Tensor, shape_p=p0, A=A) -> torch.Tensor:
        #Arbitrary parameter dependant profile:
        core = (1 + (z / A) ** 2) ** (-shape_p)
        z_s = 0.8 * A * shape_p
        shoulder = (1 + ((z - z_s) / (2 * A)) ** 2) ** (-(1 + shape_p))
        lobe = torch.exp(-(((z - 3.5 * A) / (1.2 * A)) ** 2))
        return B0 * (core + 0.35 * shoulder - 0.08 * lobe)
    #setup the lens:
    lens = RoundFieldLens.from_axial_analytical(axial=profile, fieldkind="magnetic", 
            half_extent=8 * A, z=50e-3, name="lens")
    #choose which parameters to optimize:
    lens.learn("field.params.shape_p")

Additionally, a soft edge aperture was added to the system. The smooth
edge allows for gradient information to pass with useful information and
optimization to happen smoothly. Consequently the optimization process
converged mostly in one step using LBFGS with strong wolfe. It
demonstrates that all the gradients were able to pass through the
Runge-Kutta 4 as well as the analytical input. The field parameter
optimum was found for which the transmission fraction equals $0.3$. The
optimization results are depicted in
[3.3](#fig:analyt_opt){reference-type="ref+label"
reference="fig:analyt_opt"}.

<figure id="fig:analyt_opt" data-latex-placement="H">
<img src="./figures/analyt_opt.png" style="width:100.0%" />
<figcaption>Illustration of optimization process of a system containing
an analytic round magnetic field lens that was specified by the user.
The objective is a transmission fraction through a soft aperture of
precisely <span class="math inline">0.3</span>.</figcaption>
</figure>

## Multipole thin to field comparison

This example illustrates the application of thin multipoles and thin
field multipoles.

<figure id="fig: thinfield multipole" data-latex-placement="H">
<img src="./figures/multipole_fieldvsthin.png" style="width:100.0%" />
<figcaption>Figure that depicts quadrupole and hexapole variants of a
field lens and a thin element</figcaption>
</figure>

The top left figure from
[3.4](#fig: thinfield multipole){reference-type="ref+label"
reference="fig: thinfield multipole"} depicts traces through two
different components. The field quadrupole is indicated with the line
while the thin quadrupole is indicated with a dashed line. the shaded
region is the region at which the gaussian shaped quadrupole field is
defined. The gaussian profile is only 3 mm thick and sized such that it
equals the strength of the thin quadrupole. The profile can be seen in
the bottom left corner.

In a similar manner, both a hexapole thin component and hexapole field
lens are traced. The input and output rays are depicted in the figure on
the right. The lines are representative of the thin hexapole while the
blue dots represent the output rays of the hexapole field.

## Rose's hexapole corrector {#sec: Result Rose}

This section will present a more complex example that uses Rose's
hexapole corrector named after Harald
Rose[@Rose1990][@Haider1998Nature]. This corrector makes it possible to
correct for spherical aberration caused in this case by the Glaser
magnetic lens. It was shown by Scherzer with Scherzer's theorem that any
static, space-charge-free, rotationally-symmetric electromagnetic field
creates spherical aberrations which is why this corrector is
useful[@Scherzer1936].

<figure id="fig:field rose" data-latex-placement="H">
<img src="./figures/field_rose.png" style="width:100.0%" />
<figcaption>Rose field hexapole traced with 0.02 mm step size, the
objective plane is found using the iterative grid search
method</figcaption>
</figure>

This example depicted in
[3.5](#fig:field rose){reference-type="ref+label"
reference="fig:field rose"} traces a 200 kV bundle of rays through a
hexapole spherical-aberration corrector. The system consists of a
collimator referred to as **C**, a first hexapole **H1**, a transfer
doublet **TL1** and **TL2** which simply consists of two equal but
opposite Glaser lenses. A second hexapole **H2** and the finally
objective lens **OL**. Since **TL1** and **TL2** are equal and opposite,
their Larmor rotations cancel.

The round lenses are magnetic Glaser fields while each hexapole is a
field lens with their 3th angular-order profile specified. This profile
is rectangular magnetic profile that is smoothed at the edges. This
makes the system a combination of axial field lenses and multipole field
lenses.

The aberration coefficients are obtained by fitting a fifth-order axial
basis to non-paraxial traces of expansion order 3 with the image
rotation removed beforehand using direct rotation fit.

The five configurations visible in
[3.5](#fig:field rose){reference-type="ref+label"
reference="fig:field rose"} are compared:\
no corrector, H1 field hexapole alone, and H1+H2 with thin hexapole and
H1+H2 with 20 mm and 40 mm field hexapoles.\
The figure above shows the summed round axial field on the left, then
the ray paths to the right, and the spot diagram at the probe is
depicted below. The probe position is determined for each of the setups
using the iterative grid search method to minimize least RMS. $A_2$ or
$C_{23}$ cancels exactly for the double thin hexapole setup while it
nearly cancels for the field hexapoles with varying lengths. The thin
pair leaves $C_{30}$ unchanged, while the 40 mm pair greatly lowers it.

## Current loop

This section present a trace through a 3D sampled field, specifically a
current loop producing a field which is computed using the Biot-Savart
law and sampled.

<figure id="fig:current loops" data-latex-placement="H">
<img src="./figures/current_loop.png" style="width:100.0%" />
<figcaption>Visualization of trace of a single component system carrying
a current loop that is tilted by 20 degree and shifted by 1 mm in x and
-0.8 mm in y</figcaption>
</figure>

The top left and top right images in
[3.6](#fig:current loops){reference-type="ref+label"
reference="fig:current loops"} show traces of rays from a point source
in the xz-plane and yz-plane respectively. The left bottom field
presents the xy-plane view of the field as well as trace of the rays
projected onto it. The right bottom graph shows the interpolated
profiles of the on-axis field.

This current loop is tilted and off-centered in order to illustrate how
EM Ray Trace can trace through asymmetric 3D fields. Currently, there is
no evaluation against theory in place on wether the results from this 3D
field are correct. There are only internal consistency checks performed.

## B-spline interpolation of Glaser and Schiske profiles

In this example, the accuracy of the B-spline is evaluated for the
smooth Glaser and Schiske fields.

<figure id="fig:true_spline_accuracy" data-latex-placement="H">
<img src="./figures/bspline_res.png" />
<figcaption>Evaluation of the accuracy of a B-spline with 10 000 sampled
points on a Glaser and Schiske round lens</figcaption>
</figure>

The top row of the figures in
[3.7](#fig:true_spline_accuracy){reference-type="ref+label"
reference="fig:true_spline_accuracy"} visualize the splined profile from
the sampled field lenses. The order used of the spline is 7 and the
interpolation is set to True, thus the window size can be ignored.

The second layer of figures presents the absolute error between the true
field and the splined field. Both Glaser and Schiske result with a max
error of approximately $10^6$ below the peak of the field.

The third layer of figures present the relative error of various
derivatives of the profile. Both profiles have relative errors of max
$10^{-6}$ similar to the second layer. However the higher derivatives
such as 3 and 4th order appear to introduce additional error when
compared to the exact profiles. 4th order peaks with a relative error of
approximately $10^{-4}$.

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
<img src="./image.png" style="width:80.0%" />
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

# Conclusion {#conclusion .unnumbered}

This thesis presented the design and implementation of EM Ray Tracer, a
differentiable framework for simulation, aberration analysis and
optimization of electron-optical systems. The package set three
objectives: Aberration analysis, Optimization and Education. It will be
shown how each is met and why.\
The first objective was to support aberration fitting of a given
electron-optical system up to arbitrary order. This was achieved by
implementing various component types ranging from soft-edge apertures to
3D field components. Overlapping axial components are supported, which
provides the user more freedom in modeling systems. The resulting system
is then prepared and traced by a numerical algorithm such as
fourth-order Runge-Kutta. From the trajectory, the Gaussian plane or
least RMS plane can be found. On this plane an aberration fit can be
performed. This fit initially removes the rotation using either a direct
or integral method. Finally, the aberration coefficients are then fitted
on an arbitrary polar or monomial (full) basis. Examples are given in
[3.1](#sec:linearsem){reference-type="ref+label"
reference="sec:linearsem"} and
[3.5](#sec: Result Rose){reference-type="ref+label"
reference="sec: Result Rose"} to demonstrate this.\
The second objective was that all user-supplied parameters remain
differentiable with respect to the outputs, so that any output can be
optimized. This was a requirement for every subsystem, which is why many
standard dependencies such as SciPy are not used. Demonstrations include
the user-specified analytic field optimization in
[3.3](#sec: optim analyt){reference-type="ref+label"
reference="sec: optim analyt"}.\
Finally, the package was required to be usable as an educational tool.
It therefore includes ideal or linear components, as in the simple SEM
setup of [3.1](#sec:linearsem){reference-type="ref+label"
reference="sec:linearsem"}, this setup demonstrates the idealized
behavior of electron-optical components. It provides standard analytical
fields that have well-known aberration properties such as Glaser and
Schiske round lenses. Aberration analysis and spot diagrams make it easy
to visualize the fitted coefficients.\
EM Ray Tracer has so far been tested and validated against theory and by
internal consistency checks. However, there are many other electron
tracers such as General Particle Tracer (GPT)[@vanderGeer2001GPT],
TEMGYM Advanced[@LANDERS2023113738] and Electron Optical Design
(EOD)[@EODdevelop2007] which are well validated. Comparing against their
results would give useful insight into the accuracy of EM Ray Tracer and
is reserved for future work.\
Although EM Ray Tracer meets these objectives, several directions for
further development remain. The field components could be extended by
adding overlap support for multipole and 3D field lenses, sampled
support for multipole fields, and variably spaced grids in 3D. The
numerical methods could be made more robust by adding convergence checks
for the Laplace and multipole field expansions and by implementing more
sophisticated step methods such as Dormand-Prince 45. Finally, chromatic
components would extend the package to chromatic aberrations.

## Appendix A : Interpolation tools {#appendix-a-interpolation-tools .unnumbered}

[]{#Appendix A label="Appendix A"} EM Ray Tracer provides users the
ability to model arbitrary optical setups for electron microscopes. They
should be able to specify the field of their components and consequently
use them within a system. Generally these fields are found using FEM
methods and consequently sampled with no known underlying smooth
analytical solution. To trace through the component, EM Ray Tracer uses
nth order derivatives of the field which requires smooth differentiable
functions.

The solution to this contradiction is to interpolate the sample points
supplied by the user using smooth basis functions. Fortunately, various
methods for this have been discovered/created in the last century,
choosing the most suitable method describes the main goal of this
section.

The tools presented below each specializes for a different use case. The
B-spline is capable of doing many things on a very broad range of data
shapes. The linear interpolator is a much lighter interpolator that
negates unnecessary complexity for lower computation time. The Fourier
solver instead solves the Laplace equation in Fourier space in order to
solve a very specific problem efficiently.

## B-spline {#sec: bspline}

EM Ray Tracer often uses sampled functions where the underlying
analytical description is unknown. These functions can be positioned on
N dimensional grid and output M dimensional tensors at each point. But
since the derivatives had to be found at arbitrary points, a smooth
interpolation method was required.

### Approach

It was initially attempted to use a finite-window polynomial
least-squared approach where around each spline of interest the points
around (order+1) were used to fit a polynomial basis. Chebysev
polynomials were used as they provide optimized ortogonality on the
domain \[-1,1\]. Due to this domain requirement, the span had to be
moved and rescaled to sit within the optimal domain for each window.\
After implementation, tests on the interpolator quickly showed an
important flaw. This method does not enforce the continuity (C2 at
minimum preferably) between the polynomials of each spline and therefore
was too local. At each datapoint, a discontinuity of the derivative
could be seen which created unstable behavior in the solver, as
illustrated in [4.4](#fig:window pol fail){reference-type="ref+label"
reference="fig:window pol fail"}.

<figure id="fig:window pol fail" data-latex-placement="htbp">
<figure>
<img src="./figures/windowpol1.png" />
<figcaption>Random illustrative dataset of points</figcaption>
</figure>
<figure>
<img src="./figures/windowpol2.png" />
<figcaption>Windowed interpolation performed between any two point using
3th order polynomials</figcaption>
</figure>
<figure>
<img src="./figures/windowpol3.png" />
<figcaption>Resulting splines with mismatching derivatives at connection
points</figcaption>
</figure>
<figcaption>Figures depicting derivative mismatch in windowed
polynomials</figcaption>
</figure>

This flaw was fundamental, therefore a different interpolation method
was investigated.

### Implementation {#sec:bspline implementation}

An interpolation method that does naturally enforce continuity in higher
derivatives is the B-spline[@deBoor1978]. It uses local basis functions
of polynomial order p positioned on knots. They are local in the sense
that the basis function at knot $i$ will return to exactly 0 at the
$i+p-1$'th knot. Each basis function on a knot is defined in such a way
that the sum of all basis functions(without coefficients) is 1
everywhere. In addition, it enforces $C^{p-1}$ continuity everywhere for
order $p$.

The 0th order basis function is simply the rectangular function:
$$\begin{equation*}
    B_{i,0}(t)=
    \begin{cases}
      1 & \text{if } t_i \le t < t_{i+1}, \\
      0 & \text{otherwise.}
    \end{cases}
\end{equation*}$$ Higher order basis functions are created using the
Cox-de-Boor recursion formula. $$\begin{equation*}
    B_{i,k}(t) =
    \frac{t - t_i}{t_{i+k} - t_i}\, B_{i,k-1}(t)
    + \frac{t_{i+k+1} - t}{t_{i+k+1} - t_{i+1}}\, B_{i+1,k-1}(t),
    \quad k \ge 1 .
\end{equation*}$$ The first few orders of the basis functions are
illustrated in [4.5](#fig:bspline_basis){reference-type="ref+label"
reference="fig:bspline_basis"}

<figure id="fig:bspline_basis" data-latex-placement="H">
<img src="./figures/bspline_basis.png" />
<figcaption>Figure illustrating the first few order basis function
shapes positioned at different knots<span class="citation"
data-cites="YADAV2020"></span></figcaption>
</figure>

As these basis functions are defined by their surrounding knots,
variable knot spacing can be used. The implementation of B-spline in EM
Ray Tracer presents the user with two options in how the B-spline knots
are setup. Either the number of knots is equal to the number of data
points $+ p+1$, which gives the same number of coefficients as data
points which results in exact interpolation --- the interpolation
completely agrees with the data points. Since the number of coefficients
and data points match, the solution is found using gaussian elimination
and no least-squares is needed.

Alternatively, a lower number of knots can be used then data points.
This results in a least squares fit of the basis functions to the data.
To provide additional smoothing, a penalty is added to the least-squares
fit that penalizes large values in derivatives(default second
order)[@Eilers1996]. This least-squares problem is presented in
[\[eq: leastsquares b-spline\]](#eq: leastsquares b-spline){reference-type="ref+label"
reference="eq: leastsquares b-spline"}. $$\begin{equation}
    \label{eq: leastsquares b-spline}
    0=\frac{\partial(\|y-Bc\|^2 + \lambda\|Dc\|^2)}{\partial c}
\end{equation}$$ Where $y$ is the output tensor from the datapoints,
while B is the design matrix build from the basis functions and the
input data points $x$. $c$ is the coefficient tensor, $\lambda$ is the
dial that adjusts the strength of the smoothing. $D$ is the finite
difference matrix that computes the nth finite difference from the
coefficients.

Instead of standard least-squares methods such as QR and SVD, the
B-spline uses Cholesky solve. In order to perform this type of fitting,
[\[eq: leastsquares b-spline\]](#eq: leastsquares b-spline){reference-type="ref+label"
reference="eq: leastsquares b-spline"} has to be normalized as shown
below. $$\begin{equation*}
   (B^\top B + \lambda P)c= B^\top y
\end{equation*}$$ Cholesky solve is used over the other more
conventional solvers for 2 reasons. Cholesky solver allows fewer
operations for systems with a large number of data points and relatively
few coefficients. It reduces the number of operation by a factor of 2 in
the final solving process[@trefethen1997numerical]. This comes at the
cost of normalizing the matrices which raises the floating point error
and lowers the accuracy of the least square for dense knot tensors. This
is acceptable as the purpose of this implementation is to use a far
lower number of knots then data points to make the fit cheaper. If a
highly accurate fit is required, true interpolation should be used.

Another benefit of Cholesky solve is the automatic detection of an
ill-conditioned system. It will simply indicate it failed instead of
returning poor fits, it's failure directly point at the
Schoenberg-Whitney condition not being met.

The choice wether to use exact interpolation vs the fit depends on
various considerations. It is generally recommended to use the exact
interpolation with exception to two cases. When it is used to smooth the
data due to non-physical values being present, this can occur for noise
from a physically sampled field or a field with undesired
discontinuities. Secondly, the interpolation on a dense grid will store
far more coefficients then a fit would. Fitting the field instead would
make computations with the field cheaper.

The implementation of the B-spline also takes into account multi
dimensional inputs and outputs. This is essential for the efficient use
of the B-spline in processing 3D-fields and components containing
multiple fields.

Various extrapolation options are in place as well. The default raises
and error as to warn the user of any accidental usage. Another option is
\"clamp\" which clamps the field outside the sampled space on the
boundary values. Finally, there is the smoothof option which smooths the
edges off smoothly to 0 at the same order as the B-spline. These tails
are called Hermite polynomial tails and go to exactly 0 within the
default 10% of the total range on that axis.

## Linear interpolator

Certain sections in the software sufficed with much simpler
interpolation methods. As a result the Linear interpolator was
implemented to prevent the unnecessary large computation that would
occur with first order interpolating B-spline. B-spline sets up a matrix
to solve in order to find the coefficient of all basis functions, this
setup is relatively large and scales with $\mathcal{O}(N)$, with N the
number of data points. Linear interpolator instead retains the original
data points and simply interpolates on call. The interpolation consists
of finding the neighboring data points of the requested point en then
performing a linear interpolation on them. This search request uses
`torch.searchsorted` which implements binary search, which scales with
$\mathcal{O}(\log(N))$[@knuth1998taocp3_621].

## Declaration of Generative AI Usage {#declaration-of-generative-ai-usage .unnumbered}

I hereby explicitly disclose the use of generative Artificial
Intelligence (AI) tools in the research, development, and write-up of EM
Ray Tracer:\
**Anthropic Claude Sonnet 5.5\
(Sep - Dec 2026):**

- Research: used to provide personalized explanations of theoretical
  subjects throughout EM Ray Tracer, used to verify wether the author
  has the correct understanding of theoretical knowledge.\
  *Verification:* The author used sources as main theoretical guide.
  Claude was used to answer questions about the explanation present in
  the source. In case inconstancies arose between Claude's answers and
  the source, the source was evidently chosen as the more truthful and
  other sources were considered to verify this.

- Coding: Claude was used heavily in the coding process. To be more
  precise -- the structural setup is estimated to be for 90% written
  directly by Claude, this includes which information lives in what
  class, the decision on these were inputted by the author\
  The inner workings of components were primarily written by the author,
  Claude was used to review the code and give pointers. These include
  among others: the ode solver, the B-spline, the field processing
  systems, the Laplace expansion on system. With exception to the
  Multipole expansion which was written by Claud directly.\
  The test and figures were primarily written by Claude.\
  *Verification:*\
  All code is verified and completely understood by the author. As such
  full responsibility of its contents is also taken by the author.

- Writing: Claude was used in reviewing the written sections. Any
  feedback of Claude was evaluated and integrated into the final thesis
  by the author himself.

**Statement of Responsibility:**\
Consistent with TU Delft's Student Responsibilities guidelines
