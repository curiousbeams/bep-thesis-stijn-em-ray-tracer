
# Conclusion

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
