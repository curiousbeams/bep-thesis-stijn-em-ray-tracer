
# Abstract {#abstract .unnumbered}

Aberration correction and electron-optical design rely on simulation
tools that are often closed, hard to extend, or unable to provide
gradients with respect to design parameters. This thesis presents EM Ray
Tracer, an open-source Python package built on PyTorch for the
simulation, aberration analysis and optimization of electron-optical
systems. The package has three goals: determining aberration
coefficients to arbitrary order, keeping every user-supplied parameter
differentiable with respect to every output, and serving as an
educational tool.\
Rays are traced through a combined system of ideal thin components as
well as round, multipole and 3D field components. The solver that traces
the rays mainly uses fourth order Runge-Kutta integration of paraxial or
non-paraxial equations of motion. Fields can be specified analytically,
sampled with a differentiable B-spline interpolator, or built from the
standard Glaser and Schiske lenses. Overlapping axial fields are
superposed. Aberration coefficients are fitted to the traced rays on an
arbitrary polar or monomial (full) basis after the image rotation has
been removed. Automatic differentiation provides exact gradients, which
are used for optimization with objectives such as spot size,
transmission and target aberration coefficients. Both gradient based
optimization and iterative grid search can be used to find the least RMS
plane.\
The package is validated against Glaser aberration theory. The fitted
spherical aberration C30 agrees with the analytical aberration integral
to at least six significant digits for non-paraxial orders of three and
higher. A Rose hexapole corrector with magnetic Glaser lenses is
simulated, and the hexapole strength that cancels C30 differs from
theory by 0.17%. Differentiability is demonstrated by optimizing a
user-defined analytic field. The package has not yet been compared with
established tracers such as GPT, TEMGYM Advanced and EOD, and its
3D-field support has so far only been checked for internal consistency.
