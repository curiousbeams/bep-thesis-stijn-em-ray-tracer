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
