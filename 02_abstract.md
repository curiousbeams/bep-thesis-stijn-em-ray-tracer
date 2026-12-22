
# Abstract

Aberration correction and electron-optical design rely on simulation
tools that are often closed, hard to extend, or unable to provide
gradients with respect to design parameters. This thesis presents EM Ray
Tracer, an open-source Python package built on [PyTorch](05_method.md#sec-pytorch) for the
simulation, aberration analysis and optimization of electron-optical
systems. The package has three goals: determining aberration
coefficients to arbitrary order, keeping every user-supplied parameter
differentiable with respect to every output, and serving as an
educational tool.


Rays are traced through a combined system of [ideal thin components](06_results.md#sec-linearsem) as
well as round, multipole and [3D](06_results.md#sec-currentloop) field components. The solver that traces
the rays mainly uses fourth order [Runge-Kutta](05_method.md#sec-rk4arg) integration of paraxial or
non-paraxial [equations of motion](04_theory.md#sec-axialeom). Fields can be [specified](05_method.md#sec-processing) analytically,
sampled with a differentiable B-spline interpolator, or built from the
standard Glaser and Schiske lenses. Overlapping axial fields are
superposed. [Aberration coefficients](05_method.md#sec-aberration) are fitted to the traced rays on an
arbitrary polar or monomial (full) basis after the image rotation has
been removed. Automatic differentiation from PyTorch provides exact gradients, which
are used for optimization with objectives such as ``Spotsize``,
``Transmission`` and target aberration coefficients. Both gradient based
optimization and iterative grid search can be used to find an image plane refered to as least RMS (``least_rms``).


The package is validated against [Glaser aberration theory](06_results.md#sec-glaserabb). The fitted
spherical aberration C30 agrees with the analytical aberration integral
to at least six significant digits for non-paraxial orders of three and
higher. A [Rose hexapole corrector](06_results.md#sec-result-rose) with magnetic Glaser lenses is
simulated, and the hexapole strength that cancels C30 differs from
theory by 0.17%. Differentiability is demonstrated by optimizing a
user-defined [analytic field](06_results.md#sec-optim-analyt) and an [interactive widget](06_results.md#fig-optimization). The package has not yet been compared with
established tracers such as [GPT](https://pulsar.nl/gpt/), [TEMGYM Advanced](https://www.sciencedirect.com/science/article/pii/S0304399123000554) and [EOD](https://www.lencova.com/), chromatic components are remaining to be implemented and its
3D-field support has so far only been checked for internal consistency.
