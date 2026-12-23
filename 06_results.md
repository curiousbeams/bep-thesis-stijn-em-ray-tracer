---
title: Results
numbering:
  enumerator: 6.%s
site:
  outline_maxdepth: 2
---

In this chapter, numerous examples of the software in use will be presented. It is the intention to show what the software can do, how efficient it is as well as the limitations currently present in EM Ray Tracer.

(sec-linearsem)=
## Ideal thin setup

This section provides a number of examples for conventional electron microscope setups. Each are modeled using ideal thin electron-optical components. [The widget](#fig-em) depicts the trace of rays from a fan entering each of these system. Specifically, the scanning microscope in the widget is built as follows:

```{code} python
from em_ray_tracer import Aperture, OpticalSystem, Plane, Rays, RayTracer, ThinLens

system = OpticalSystem.from_components(
    ThinLens.from_focal_length(0.05, z=0.2, name="C1"),  # positions and focal lengths in m
    Aperture(radius=0.05, z=0.5, name="spray aperture"),
    ThinLens.from_focal_length(0.15, z=0.7, name="C2"),
    Aperture(radius=0.05, z=1.2, name="objective aperture"),
    ThinLens.from_focal_length(0.13, z=1.3, name="objective"),
    Plane(z=1.5, name="specimen"),
)
rays = Rays.from_fan(semiangle=0.15, num_rays=64)  # a fan in the x-z plane

trace = RayTracer.from_models(system, rays, z_end=1.5).trace(record=True)
trace.transmission("specimen")  # the fraction of the rays that reach the specimen
```

With no solver given, `RayTracer` uses the linear transfer matrix solver. The fan is considerably wider than a realistic beam, so that the individual rays can be distinguished at the scale at which the column is drawn. Each of the crossover planes were found using the default gradient optimizer, LBFGS.

:::{figure} #app:ray_diagrams
:label: fig-em
:placeholder: ./figures/ray_diagrams_placeholder.png

Thin-lens electron column, with $z$ increasing down the page as is conventional for a microscope. The source is indicated by the dot at the top, rays are drawn in green until they are stopped by an aperture, and the crossovers are marked by dashed lines on the left. In the S/TEM column, the diffracted beam is drawn in blue below the specimen, and the planes at which it rejoins the direct beam are labeled as images. The sliders set the focal length of each lens and the radius of each aperture, and the text below the figure describes the current state of the column. The columns, their positions and the slider ranges follow the [electron-column widget](https://cbl.curve.space/research-electron-optics) at the Curious Beams lab website, itself after the EPFL LSME TEM ray diagrams [(© 2025 Duncan T.L. Alexander, CC-BY 4.0)](https://www.epfl.ch/labs/lsme/tem-ray-diagrams/).

:::

### Direct and diffracted beams

In a transmission microscope, the specimen deflects part of the beam by the scattering angle. The widget models this as a second trace through the same column, with a `Deflector` at the specimen that tilts the entire illumination by that angle. A plane at which the direct and diffracted beams cross at the same point again is an image plane of the specimen. A plane at which each beam is focused to a point of its own is a diffraction plane, since all rays leaving the specimen at the same angle arrive there at the same position. Changing the intermediate lens selects which of the two planes is projected onto the detector, which constitutes the difference between imaging and diffraction.

### Optimization widget

The widget in [](#fig-sem-optimization) gives a specific example for the SEM two condenser setup. It shows how the parameters for each of the thin components can be adjusted in order to optimize towards objectives. The objectives in the widget are minimizing the probe size at the specified image plane while keeping the percentage of the rays transmitted near to 50\%.

:::{figure} #app:sem_optimization
:label: fig-sem-optimization
:placeholder: ./figures/sem_optimization_placeholder.png

:::

(sec-glaserabb)=
## Glaser spherical aberration

This section presents the result of a standalone Glaser magnetic lens. It investigates how well the coefficient $C_s$ or $C_{30}$ is estimated using different non-paraxial solvers and the found coefficient value is compared to the Glaser aberration theory.

```{figure} ./figures/glaser_spherical.png
:label: fig-cs-glaser
:width: 100%

Evaluation of $C_{30}$ or $C_s$ aberration accuracy when compared to the aberration theory of the Glaser magnetic field
```

[](#fig-cs-glaser) presents the achieved accuracy from fitting $C_{30}$ to a Glaser magnetic lens of various strengths.

This was performed by first direct fitting the rotation and consequently removing the rotation from the output rays. Afterwards an aberration fit was performed using the axial basis up to 5th order. The plane at which the fit is performed was analytically determined by the Glaser lens theory.

The figure in top left corner presents the analytical results from the aberration integral on the Glaser lens. Overlaid are the numerically found results of a Glaser lens with various field strengths defined by parameter $k^2$. The results are created using a 3th order non-paraxial solver.

The figure in the bottom left corner provides the relative difference between the exact and numerical solution. The error appears to be on the order of $10^{-7}$.

The figure on the right shows the relative result between the theoretical value and the numerically found value for $C_{30}$, it is evaluated for the non-paraxial order 1, 3, 5, 7. The first order solver appears to be inaccurate with an error around $4\%$, while the higher orders only have error at the order of $10^{-7}$ as presented for order 3 in the left bottom result.

## General aberration analysis

Other aberration coefficients then spherical aberration, $C_{30}$, can be analyzed. In this section [a widget](#fig-aberration-fitting) will be shown that illustrates the fitting capabilities of EM Ray Tracer.

This widget puts three elements in front of a round magnetic Glaser lens, which naturally creates spherical aberration. A thin `Quadrupole` acts as a stigmator, a thin `Multipole` of order 3 acts as a hexapole, and the recording plane is displaced from the Gaussian image plane to defocus the probe. Their strengths are set from the dialed coefficients using first-order theory: a thin $n$-fold element at a distance $z_q$ after the source gives the probe a coefficient $C_{n-1,n} = K z_q^{\,n} |M|^n$. The fit has no knowledge of this relation, so agreement between the fitted and dialed values implies agreement between theory and trace.

```{code} python
import math

from em_ray_tracer import AberrationBasis, IntegratorParams, Multipole, ODESolver
from em_ray_tracer import OpticalSystem, Plane, Quadrupole, Rays, RayTracer, RoundFieldLens
from em_ray_tracer.constants import ETA, relativistic_potential

a, voltage = 1e-3, 10e3
B0 = math.sqrt(4 * relativistic_potential(voltage)) / (ETA * a)  # k² = 1
lens = RoundFieldLens.glaser(B0=B0, a=a, z=20 * a)
z_image, M = 0.0208436, 0.06513  # Gaussian image plane and |M| of this lens, found beforehand

c10, c12, phi12, alpha = -150e-9, 150e-9, math.radians(30), 20e-3  # the target probe
z_q = 6 * a  # the stigmator's distance from the source
system = OpticalSystem.from_components(
    Quadrupole(c12 / (z_q**2 * M**2), z=z_q, orientation=phi12),
    Multipole(3, 0.0, z=8 * a, orientation=0.0),  # a hexapole, switched off
    lens,
    Plane(z=z_image + c10, name="probe"),
)
rays = Rays.from_cone(alpha * M, n_azimuthal=24, n_shells=6, voltage=voltage)
solver = ODESolver.nonparaxial(3, IntegratorParams.RK4(dz=a / 50))
tracer = RayTracer.from_models(system, rays, solver=solver)

fit = tracer.fit_aberrations(AberrationBasis.axial(order=3), plane="probe", rotation="larmor")
fit.rescaled(slope_scale=1 / M).to_polar()  # per slope at the probe: magnitudes [m], angles [rad]
```

Two details of this call are important. First, `rotation="larmor"` rotates the traced positions back by the [Larmor angle](05_method.md#larmor-fit) before fitting, so that the angle of the stigmator is recovered in the frame in which it was set. Second, `rescaled(slope_scale=1 / M)` converts the coefficients from slopes at the source to slopes at the probe, which are larger by a factor $1/|M|$.

### Interactive widget

:::{figure} #app:aberration_fitting
:label: fig-aberration-fitting
:placeholder: ./figures/aberration_fitting_placeholder.png

A 20 mrad probe with $C_{10} = -150$ nm and $C_{12} = 150$ nm at $30°$ in addition to the intrinsic spherical aberration of the lens, traced to third order and fitted with the axial basis to third order. **Top left:** the landing positions of the 144 rays (dots) and the positions predicted by the fitted aberration function (rings), in the frame rotated back by the Larmor angle. **Top right:** the fitted $\chi$ over the aperture in units of the wavelength, together with its zero contour. **Bottom:** the displacement of the outermost ray caused by each term, $|C_{nm}|\,\alpha^n$, for the fitted (bars) and dialed (white ticks) coefficients. The table below the figure lists the dialed and fitted values, as well as the RMS of the residual that the fit leaves unexplained.

:::

The following interactions, performed in order, illustrate the capabilities of the widget:

1. **The table.** Every fitted coefficient matches the dialed value to within about 1%, and the residual is a few picometers for a probe that is tens of nanometers across. The spherical aberration originates from the Glaser lens alone, and matches the value fitted for that lens without any elements in front of it.
2. **Dialing in `three-fold C23`** and rotating `its angle φ23` makes the three-fold component appear in the spot, in $\chi$ and in the bars, at the angle to which it was set.
3. **Changing the basis to `fit to order 1`** removes $C_{30}$, which is needed to explain the outer rays, so the fit compensates with defocus instead: the fitted $C_{10}$ jumps from $-150$ to $+92$ nm, the defocus that best balances the missing spherical aberration, and the residual rises from picometers to over a nanometer. The rings then no longer coincide with the dots.
4. **Increasing the semi-angle `α`** rescales the bars as $\alpha^n$, so the higher-order terms grow fastest and spherical aberration comes to dominate the spot.
5. **Setting `two-fold C12` to zero** also removes the small $C_{32}$ bar, which is below 0.1 nm at the edge of the aperture. This is a combination aberration of the stigmator and the spherical aberration of the lens. It was not dialed in, yet the trace and the fit recover it.

### Observations

The fit is a linear least-squares problem on a small number of columns, and refitting after a change of basis takes milliseconds without retracing. What the fit recovers is limited by the trace and the basis rather than by the elements: a term that the solver includes but the basis omits appears as a shifted lower-order coefficient and a larger residual. A growing residual therefore indicates that a higher fitting order is needed.

The fitted coefficients are also differentiable. The fit is built from PyTorch operations on the traced rays, so a coefficient such as $C_{30}$ can serve as the objective of an optimization, `AberrationTarget("C30")`, with its gradient propagating back through the trace to the field that produced it. The [optimization widget](#fig-optimization) uses the same machinery with simpler objectives.

## Higher order optimization for minimizing probe size

Each subsystem of EM Ray Tracer, from the transfer matrices to the integration through fields and the aberration fit, consists of a chain of PyTorch operations. PyTorch can differentiate such a chain in reverse mode: after a single trace, one backward pass yields the derivative of any quantity computed from the rays with respect to every parameter that requires it, at a cost comparable to that of a trace and independent of the number of parameters. This turns the ray tracer into a design tool, in which the column is adjusted by gradient descent until it meets the specified objectives.

### Learnable parameters and objectives

Every physical quantity in EM Ray Tracer, such as a focal length, a field strength, a position or an aperture radius, is stored as a PyTorch parameter that does not require gradients by default. Calling `learn` on a component makes such a parameter learnable:

```python
condenser.learn("field.B0")  # the peak field of a field lens
thin_lens.learn("power")  # the power of a thin lens
plane.learn("z")  # where a plane sits
```

An objective can be any function of a trace that returns a scalar. The package provides the most common objectives, among which `SpotSize`, `RayTarget`, `Transmission`, `Magnification`, `ImagePlane`, `FocalLength` and `AberrationTarget`, and a new objective is defined as a small dataclass with a `loss` method. `RayTracer.optimize` then traces the rays, evaluates the weighted sum of the objectives, back-propagates and updates the parameters, using LBFGS by default.

### A probe-forming column

The widget in [](#fig-optimization) designs a two-lens probe-forming column. A point source emits a 3 mrad cone, a condenser lens C at 60 mm forms a crossover, and an objective lens O at 140 mm focuses this crossover onto the specimen. Two requirements are imposed at the specimen: the smallest possible probe, and a chosen probe semi-angle, which sets the trade-off between current and aberrations. The strengths of the two lenses are the unknowns.

The probe angle is not one of the built-in objectives, however custom objectives can be specified as illustrated by the following code.

```{code} python
from dataclasses import dataclass

import torch

from em_ray_tracer import IntegratorParams, ODESolver, OpticalSystem, Plane, Rays, RayTracer
from em_ray_tracer import RoundFieldLens, SpotSize
from em_ray_tracer.optimize import Objective


@dataclass
class ProbeAngle(Objective):
    """The probe's RMS semi-angle at ``plane``, relative to ``target``."""

    target: float
    plane: str | None = None

    def loss(self, evaluation):
        rays = evaluation.rays(self.plane)
        angle = torch.sqrt((rays.xp**2 + rays.yp**2).mean())
        return (angle / self.target - 1) ** 2


# starting strengths from the thin-lens design (stage 1 of the widget)
condenser = RoundFieldLens.glaser(B0=0.0695, a=4e-3, z=0.06, name="C")
objective = RoundFieldLens.glaser(B0=0.0521, a=4e-3, z=0.14, name="O")
for lens in (condenser, objective):
    lens.learn("field.B0")

system = OpticalSystem.from_components(condenser, objective, Plane(z=0.2, name="specimen"))
rays = Rays.from_cone(3e-3, n_azimuthal=8, n_shells=3, voltage=10e3)
solver = ODESolver.paraxial(IntegratorParams.RK4(dz=1e-3))
tracer = RayTracer.from_models(system, rays, solver=solver)

spot = SpotSize(plane="specimen")
spot.weight = 1 / 100e-6**2  # a 100 µm spot weighs as much as a 100% error in the angle
tracer.optimize([spot, ProbeAngle(5e-3, plane="specimen")], num_iters=3)
float(condenser.field.B0), float(objective.field.B0)  # [T]
```

### Three stages

The widget solves the problem three times, each time with a more faithful model and starting from the previous solution.

1. **Thin lenses**, whose powers are learned and which are traced with transfer matrices. This stage is computationally cheap and finds the right neighborhood from a poor initial guess.
2. **Glaser fields, paraxial.** Each thin-lens focal length is converted to the peak field of a Glaser lens with the same projective focal length, and the peak fields $B_0$ are learned through the paraxial ODE solver.
3. **Glaser fields, third order.** The same lenses are traced with `ODESolver.nonparaxial(3)`, so that the optimizer now accounts for the spherical aberration inherent to the lenses.

The same objectives and the same `optimize` call are used in all three stages; only the system and the solver change. A good initial guess is important here, as in any non-convex design problem. A Glaser lens has two strengths for every projective focal length, and thin lenses admit solutions of negative power, so a poor starting point can converge to the wrong solution.

The buttons of the widget run LBFGS one iteration at a time and redraw the figure in between. Each call is `optimize(objectives, num_iters=1, optimizer_params=OptimizerParams.LBFGS(max_iter=1, max_eval=10))`, and the history of the optimizer carries over from one call to the next. The `max_eval` argument is essential: with a single iteration, PyTorch otherwise allows only one function evaluation per step, which leaves no room for the line search and causes the first steps on the field strengths to overshoot.

### Interactive widget

:::{figure} #app:higher_optimization
:label: fig-optimization
:placeholder: ./figures/optimization_placeholder.png

The probe-forming column after 14 LBFGS steps of the thin-lens stage, which reduce the loss from about 4 to $10^{-22}$. **Top left:** the rays from the source through the condenser C and the objective O to the specimen, in the frame that rotates with them once the lenses are fields. **Top right:** the probe at the specimen, at the scale given in its title. **Bottom:** the loss on a logarithmic scale and the two focal lengths as a function of the step, colored by stage, with the condenser drawn solid and the objective dashed.

:::

The following interactions, performed in order, illustrate the behavior of the optimizer:

1. **Pressing `start over`, followed by `one LBFGS step`** a few times, shows the thin-lens design converging from its initial guess of 15 and 40 mm.
2. **Choosing `2 · fields, paraxial`** converts the thin-lens focal lengths to fields. The RMS radius of the probe is then 7 µm, because a field lens is not equivalent to a thin lens of the same focal length. Ten steps reduce it below 10 nm, with the focal lengths changing by a fraction of a millimeter.
3. **Choosing `3 · fields, third order`** makes the loss jump, after which it settles within one or two steps at a probe of 0.6 µm. This is the lower limit that the spherical aberration of the lenses imposes on a 5 mrad probe, and no choice of the two strengths can go below it. Each step takes about half a second in this stage, compared with a fraction of that in the paraxial stage.
4. **Changing the `semi-angle α`** to 3 mrad and running ten more steps lets the optimizer find new strengths, and the probe shrinks to about 0.2 µm, since spherical aberration scales with the cube of the angle.
5. **Moving the `specimen z`** and stepping again shows that the design adapts from its current state.

### Observations

The optimizer has no knowledge of optics. It only sees a loss and its gradient, and the gradient is obtained by differentiating the same code that traces the rays, through the transfer matrices, the RK4 steps and the field expansions. A different design goal only requires another objective, such as a minimum current through an aperture, a target $C_{30}$ or $C_{12}$, a magnification, or any weighted combination of these.

The parameters can be any quantity held by the system, including positions, and the same machinery scales to many parameters at once, such as the multipole strengths of an aberration corrector.

(sec-optim-analyt)=
## Analytic field optimization with soft edge aperture

This section provides an example that demonstrates the optimization of a user specified analytic field. The user specified the following around the (arbitrary) analytical field in order to make internal parameters learnable.

```python
p0 = torch.as_tensor(0, dtype=DTYPE)
def profile(z: torch.Tensor, shape_p=p0, A=A) -> torch.Tensor:
    # Arbitrary parameter dependant profile:
    core = (1 + (z / A) ** 2) ** (-shape_p)
    z_s = 0.8 * A * shape_p
    shoulder = (1 + ((z - z_s) / (2 * A)) ** 2) ** (-(1 + shape_p))
    lobe = torch.exp(-(((z - 3.5 * A) / (1.2 * A)) ** 2))
    return B0 * (core + 0.35 * shoulder - 0.08 * lobe)

# setup the lens:
lens = RoundFieldLens.from_axial_analytical(
    axial=profile,
    fieldkind="magnetic",
    half_extent=8 * A,
    z=50e-3,
    name="lens",
)

# choose which parameters to optimize:
lens.learn("field.params.shape_p")
```

Additionally, a soft edge aperture was added to the system. The smooth edge allows for gradient information to pass with useful information and optimization to happen smoothly. Consequently the optimization process converged mostly in one step using LBFGS with strong Wolfe. It demonstrates that all the gradients were able to pass through the Runge-Kutta 4 as well as the analytical input. The field parameter optimum was found for which the transmission fraction equals $0.3$. The optimization results are depicted in [](#fig-analyt-opt).

```{figure} ./figures/analyt_opt.png
:label: fig-analyt-opt
:width: 100%

Illustration of optimization process of a system containing an analytic round magnetic field lens that was specified by the user. The objective is a transmission fraction through a soft aperture of precisely $0.3$.
```

## Multipole thin to field comparison

This example illustrates the application of thin multipoles and thin field multipoles.

```{figure} ./figures/multipole_fieldvsthin.png
:label: fig-thinfield-multipole
:width: 100%

Figure that depicts quadrupole and hexapole variants of a field lens and a thin element
```

The top left figure from [](#fig-thinfield-multipole) depicts traces through two different components. The field quadrupole is indicated with the line while the thin quadrupole is indicated with a dashed line. The shaded region is the region at which the Gaussian shaped quadrupole field is defined. The Gaussian profile is only 3 mm thick and sized such that it equals the strength of the thin quadrupole. The profile can be seen in the bottom left corner.

In a similar manner, both a hexapole thin component and hexapole field lens are traced. The input and output rays are depicted in the figure on the right. The lines are representative of the thin hexapole while the blue dots represent the output rays of the hexapole field.

(sec-result-rose)=
## Rose's hexapole corrector

This section will present a more complex example that uses Rose's hexapole corrector named after Harald Rose [@Rose1990; @Haider1998Nature]. This corrector makes it possible to correct for spherical aberration caused in this case by the Glaser magnetic lens. It was shown by Scherzer with Scherzer's theorem that any static, space-charge-free, rotationally-symmetric electromagnetic field creates spherical aberrations which is why this corrector is useful [@Scherzer1936]. See [](07_discussion.md#sec-rose-comparison) for an evaluation as well as comparison to theory.

```{figure} ./figures/field_rose.png
:label: fig-field-rose
:width: 100%

Rose field hexapole traced with 0.02 mm step size, the objective plane is found using the iterative grid search method
```

This example depicted in [](#fig-field-rose) traces a 200 kV bundle of rays through a hexapole spherical-aberration corrector. The system consists of a collimator referred to as **C**, a first hexapole **H1**, a transfer doublet **TL1** and **TL2** which simply consists of two equal but opposite Glaser lenses. A second hexapole **H2** and the finally objective lens **OL**. Since **TL1** and **TL2** are equal and opposite, their Larmor rotations cancel.

The round lenses are magnetic Glaser fields while each hexapole is a field lens with their 3th angular-order profile specified. This profile is rectangular magnetic profile that is smoothed at the edges. This makes the system a combination of axial field lenses and multipole field lenses.

The aberration coefficients are obtained by fitting a fifth-order axial basis to non-paraxial traces of expansion order 3 with the image rotation removed beforehand using direct rotation fit.

The five configurations visible in [](#fig-field-rose) are compared: no corrector, H1 field hexapole alone, and H1+H2 with thin hexapole and H1+H2 with 20 mm and 40 mm field hexapoles.

The figure above shows the summed round axial field on the left, then the ray paths to the right, and the spot diagram at the probe is depicted below. The probe position is determined for each of the setups using the iterative grid search method to minimize least RMS. $A_2$ or $C_{23}$ cancels exactly for the double thin hexapole setup while it nearly cancels for the field hexapoles with varying lengths. The thin pair leaves $C_{30}$ unchanged, while the 40 mm pair greatly lowers it.

(sec-currentloop)=
## Current loop

This section presents a trace through a 3D sampled field, specifically a current loop producing a field which is computed using the Biot-Savart law and sampled.

```{figure} ./figures/current_loop.png
:label: fig-current-loops
:width: 100%

Visualization of trace of a single component system carrying a current loop that is tilted by 20 degree and shifted by 1 mm in $x$ and -0.8 mm in $y$
```

The top left and top right images in [](#fig-current-loops) show traces of rays from a point source in the $xz$-plane and $yz$-plane respectively. The left bottom field presents the $xy$-plane view of the field as well as trace of the rays projected onto it. The right bottom graph shows the interpolated profiles of the on-axis field.

This current loop is tilted and off-centered in order to illustrate how EM Ray Tracer can trace through asymmetric 3D fields. Currently, there is no evaluation against theory in place on whether the results from this 3D field are correct. There are only internal consistency checks performed.

## B-spline interpolation of Glaser and Schiske profiles

In this example, the accuracy of the B-spline is evaluated for the smooth Glaser and Schiske fields.

```{figure} ./figures/bspline_res.png
:label: fig-true-spline-accuracy

Evaluation of the accuracy of a B-spline with 10 000 sampled points on a Glaser and Schiske round lens
```

The top row of the figures in [](#fig-true-spline-accuracy) visualize the splined profile from the sampled field lenses. The order used of the spline is 7 and the interpolation is set to `True`, thus the window size can be ignored.

The second layer of figures presents the absolute error between the true field and the splined field. Both Glaser and Schiske result with a max error of approximately $10^6$ below the peak of the field.

The third layer of figures present the relative error of various derivatives of the profile. Both profiles have relative errors of max $10^{-6}$ similar to the second layer. However the higher derivatives such as 3 and 4th order appear to introduce additional error when compared to the exact profiles. 4th order peaks with a relative error of approximately $10^{-4}$.