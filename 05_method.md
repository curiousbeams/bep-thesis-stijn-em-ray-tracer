# Method

During the development of EM Ray Tracer, numerous design choices were
made. The sections of this chapter will provide an in depth description
and argumentation of these choices. Various alternative designs will be
presented as well, some were even implemented partially before changing
to the current design.

EM Ray Tracer was built around achieving a handful of individual goals.
Consequently, all of the features within the software can be traced back
to serving one or more of these goals. These are:

- Determine the aberration coefficients up to arbitrary order of a given
  optical system present in an electron microscope.

- All user inputted parameters should remain differentiable towards the
  output parameters, consequently optimization should be possible of any
  output from the software.

- The package must be usable as an educational tool, this implies
  students should be able to vary system parameters and see the effect
  on the resulting optical aberrations. Furthermore, user friendliness
  must be taken into account and the software will be designed in an
  intuitive and documented way.

## General software structure

This section will present the general structure of the software, how it
was developed and what considerations were taken into account.

### Dependencies

EM Ray Tracer is written fully in python. Most of the code uses PyTorch
which provides differentiability as well as efficient handling and
performing operations with tensors. Much less often, NumPy is used to
patch a few of the gaps PyTorch is currently missing or it is used in
systems where no gradient will ever be needed. These include, systems
that read from csv/txt files and visualization of data. Matplotlib and
optionally PyVista are used to visualize data.

#### Language

EM Ray Tracer was written solely in python. This decision was argued
primarily from the point of accessibility. Python is currently the most
used language and often used for educational purposes. As EM Ray Tracer
should be user-friendly, accessible and usable as educational tool,
python resulted in the clear choice.

Counterarguments were considered in this tradeoff, primarily numerical
speed due to the large overhead of python. However, most of the
computation is setup to pass batched tensors into libraries. These
libraries have their backend written in C++ and are highly optimized in
favor of computational efficiency. Any looping or repeated computation
used within the software has been minimized and is unnoticeable for the
expected forms of computations this software will perform.

Python provides less control over memory and hardware then other
languages such as C++ and Rust. EM Ray Tracer solves this issue by
utilizing the hardware-control infrastructure of PyTorch. An additional
benefit is that this infrastructure naturally supports GPU-acceleration
using CUDA.

#### PyTorch

The primary library used within this software is PyTorch. PyTorch
provides users the ability to keep track and store the value of the
gradients through each step of a computation, this is method is commonly
refered to as Automatic Differentiation(AD)[@Paszke2019]. The gradients
are stored in a so called graph. When the user consequently requests the
gradient of an output with respect to an input value, PyTorch simply
uses the chain rule of differentiation to multiply each of the
derivative values from the graph linking the two variables.

The retrieved gradients could in theory be used for anything, however it
is often implemented to optimize parameters. Gradient based optimization
is highly efficient and can come in many different shapes and forms.
Specifically, EM Ray Tracer makes use of stochastic gradient descent
(SGD) and the more sophisticated L-BFGS, Adam, AdamW.

One might wonder why go through all this trouble while doing 2 forward
passes and calculating the forward difference would also work. There are
2 substantial advantages. First of all, all of the gradients stored by
PyTorch are exact while a finite difference method would have to compete
between the floating point error and the number of forward passes.

Secondly, the computational speed is generally much higher. Finite
difference computation time scales linearly with the number of input
parameters it is finding the gradient with respect to. Gradient tracking
instead scales linearly with the number of loss functions it has to
evaluate. In most cases there is only one loss function, while that loss
function depends on countless parameters. It is thus clear that
automatic differentiation brings a clear benefit for
optimization[@baydin2018automatic p. 13].

For this reason, PyTorch and the technique of automatic differentiation
is uniquely famous for its contribution to the efficiency of machine
learning. These models are generally trained on optimizing an incredibly
large number of weights on only a few loss functions. Consequently,
using finite difference for machine learning would have been horribly
inefficient compared to automatic differentiation.

Furthermore, other features such as GPU acceleration using CUDA and
builtin gradient optimization algorithms such as the ones discussed
earlier in this section where used throughout EM Ray Tracer.

An important consequence of building around PyTorch is that other
standard libraries are incompatible and do not allow PyTorch tensors
carrying gradients to pass through. Consequently, components that would
normally be imported from existing scientific libraries had to be
written manually from PyTorch based functions instead. One concrete
example is the B-spline interpolator, SciPy is generally used for this
but as that would break the graph, a B-spline interpolator had to be
written.

#### Other libraries

Other libraries used within this package are NumPy, Matplotlib and
PyVista. Numpy is used in a number of subsystems in order to patch the
features PyTorch does not have natively. These include reading from a
npz file and reading from txt/csv files. Certain sections are not
intended to use gradient optimization and would only suffer from extra
overhead when using PyTorch. Which is the case for many of the functions
defined in the visualization name space as this is aimed towards
plotting and thus use Numpy.

In the same visualization section, Matplotlib is used extensively. This
library is used as the primary visualization tool. Matplotlib is limited
to 2D plots and in case the user desires 3D visualization, PyVista has
to be imported. This dependency falls under the \"viz\" dependency-group
and when imported allows making visualizations of the ray trajectory in
3D. PyVista has been put under an extra dependency-group as it a
relatively large library, while not being a central feature of the
software.

### Testing and Debugging

It is essential for the development of any reasonably sized physical
simulator to incorporate some form of testing and validation
infrastructure. EM Ray Tracer uses pytest's infrastructure for this and
has incorporated over 200 tests of various types to structurally verify
all components of the software. These tests can range from comparing the
numerical results to analytical solutions all the way to confirming
wether gradients still flow through the computation.

For the physics validation tests, extensive use have been made of
Glaser's magnetic lens and Schiske's electrostatic lens, see
[1.5](#sec: analytic standard fields){reference-type="ref+label"
reference="sec: analytic standard fields"}. This is because many
features of the software are related to axial fields surrounding this
shape. Properties of the electron traveling through these standard
shapes can be calculated analytically and are thus used to compare to
the numerically found results. The aberration analysis for example has
currently primarily been validated by comparing the results of the
numerical fit to the aberration coefficients from a Glaser lens. These
aberration coefficients of a Glaser lens can be calculated analytically
using an third order aberration integral.

Internal consistencies are tested as well on various front, this allows
for rapid expanding and development of internal features and validating
against existing systems. An example of this is the feature that allows
creation of thick lens linear maps of non-linear field components.
Tracing the rays directly and using the transfer map components should
create the same output rays, consequently their outputs can be compared
in order to verify that at least locally their results match. Similar
internal checks are performed on all subsystems of the software.

External checks were performed as well, these compare results against
existing libraries and software that is used and empirically validated
by others. An example is the B-spline interpolator which had to be
written from PyTorch functions in order retain the gradient graph. In
order to validate the written interpolator, the same exact interpolation
was performed using \"`scipy.interpolate.BSpline`\".

#### Error and Warning system

Outside of testing performed during development, attention was put into
a descriptive and intuitive error system. These were put into place in
order to prevent accidental incorrect output or hard to read internal
error messages. Descriptive error messages are placed in regions where
understanding what the user should fix is not intuitive from the default
error message.

This can be illustrated with the user inputted sampled-field. There are
some import requirements mentioned in the method description which the
sampled dataset has to follow. For each of the errors the user could
make in following these requirements, a descriptive error message is
returned including what needs to be adjusted.

Warnings are also implemented throughout the package. These are used
whenever a specified parameter is changed due to a clear impossibility.
The rotation fitter demonstrates this, when a user specifies it wants to
fit the larmor rotation from the magnetic field. If the software then
determines there are no components with a non-zero magnetic field, it
will default to a direct fit and give a warning that states this.

### System integration

The division of tasks is an important part to make a software manageable
and expandable. EM Ray Tracer has been setup in such a way that various
subsystems can be replaced and tested individually. A schematic of the
internal structure of EM Ray Tracer is depicted in
[2.1](#fig:EMRT internals){reference-type="ref+label"
reference="fig:EMRT internals"}

<figure id="fig:EMRT internals" data-latex-placement="H">
<img src="./figures/architecture.png" />
<figcaption>Visualization of the sub-systems in EM Ray
Tracer</figcaption>
</figure>

The following sections of this chapter will discuss each of the
subsystems visible in this figure. Each of the subsystem has the
following task.

- System : Structure and manage the components of the optical system

- Field processing : Convert field component input-formats into smooth
  differentiable functions

- Field expansion : Expand specified fields into the necessary 3D
  fields.

- Solver : Solve the equations of motion on the complete 3D optical
  system

- Trajectory : Format and present requested trajectory information

- Visualization : Create visualizations in 2D and 3D of the trajectory
  and system.

- Aberration analysis : Compare the input and output rays of the system
  to find aberrations.

- Optimization : Optimize objectives using learnable parameters

In addition, there is a set of interpolation tools which are used
throughout the package. The implementation of these are explained in
[Appendix A](#Appendix A).

## Optical system {#sec: optical system}

<figure id="fig:standard_sem" data-latex-placement="H">
<img src="./figures/SEM.png" />
<figcaption>System trace of a SEM with all the ideal components of a
standard two condenser + objective SEM</figcaption>
</figure>

The optical system houses all the components and makes other subsystems
able to access and modify them. There are various methods in which a
user can create or add components. Each component is defined by the
software in type, its parameters, the name and its position on the
optical axis. The sections below will illustrate each of these component
types.

When an optical system is traced, empty regions are replaced with Gap
elements. These Gap's hold a linear transfer map that translates the
rays from start to the end of the gap.

Thin components can be placed on top of field components. In that case,
the system instance creates a simple cut into the field component in
which the thin component gets positioned. this ensures that the solver
evaluates the thin component exactly at that position despite it being
in the middle of a field.

### Thin element

Thin elements can be instantiated from existing standard elements such
as a thin lens, aperture, quadrupole, multipole, biprism, etc. See
[1.1](#thin optical components){reference-type="ref+label"
reference="thin optical components"} for more detail.\
Thick elements which consist of a set of thin element can be made as
well. These currently consist only of double deflectors.\
Each of these elements can be applied on a set of rays to trace them
through the component. The linear components also return a linear map
which can be used to create a linear map of the complete optical system.

### Round and Multipole Fieldlens

Round and Multipole field lenses are built around the axial profile(s)
that defines them. The round field lens only has one profile which is
the on-axis field while the multipole field lens contains a profile for
each of the rotational orders. These components can house multiple field
types at once, e.g. both electrostatic and magnetic profiles.

The primary function these components have to fulfill is to return the
correct value of the requested nth derivative of the on-axis profile(s).
There fields are defined locally while the derivative value requested is
using the global optical axis position. The component then returns a
dictionary containing this derivative value (on the requested angular
order) for each of the defined field types.

Defining these on-axis profiles can be achieved in two ways. By
inputting a sampled set of datapoints or by inputting an analytical
function. Both of these have to consequently be processed by the Field
processing system.

For these components to be raytraced in the solver, they also have to be
expanded to be evaluatable in 3D. This task is performed by the field
expansion system.

Currently, only the round field lens is setup to allow overlap with
other round field lenses. When two or more components overlap, a so
called field span component is instantiated that combines all component
and sums their profiles together. This field span component is
effectively one large field lens component.

<figure id="fig:overlap" data-latex-placement="H">
<img src="./figures/overlap.png" style="width:100.0%" />
<figcaption>Illustrative representation on the current implementation of
overlapping components</figcaption>
</figure>

Finally, standard profiles used often such as the Glaser magnetic lens
and Schiske's electrostatic lens can be instantiated using built-in
class methods. These are built-in as they provide good examples of
electromagnetic lenses and serve as an education tool. More information
on these profiles can be found in
[1.5](#sec: analytic standard fields){reference-type="ref+label"
reference="sec: analytic standard fields"}

### 3D Fieldlens

3D fieldlenses can be considered quite similar in setup to the round and
multipole field lens. Their defining profile is a 3D field which can
currently only be build from a sampled 3D grid. This grid is then
processed by the field processing system and expanded by the field
expansion system. The 3D field lens currently does not allow overlap
with other 3D elements.

## Field processing

Most systems within EM Ray Tracer require the field components to have a
smooth differentiable profile. However, the methods used to define these
profiles may not be smooth nor have support for higher order
derivatives. In the section below, each of these methods will be
illustrated. It will be shown how they are used, what they require and
how their input gets processed.

### Sampled Axial and 3D profiles {#sec: sampled input}

This section presents the sampled methods for round field lenses and 3D
field lenses. The multipole field lens currently does not support
sampled input.

#### Axial

The round field lens is defined by a single axial profile per field. One
way in which EM Ray Tracer allows these profiles to be defined is using
sampled data points, e.g. from a numerical field solver.

These data points can be inputted into the software by specifying the
path to the csv or txt file containing the data. The sampled points are
then splined using the B-spline, see
[4.6](#sec: bspline){reference-type="ref+label"
reference="sec: bspline"}. The parameters of the B-spline can be
specified by the user but defaults to full interpolation at 5th order.

To ensure no error occurs unnoticed, a number of check are performed on
the data set to ensure it follows the requirements set by the processing
tools. One important check confirms wether the electrostatic and
magnetic fields fall close to zero near the edges. This is referred to
as the fields being grounded and ensures that no substantial cut-off
error occurs which would not be present for infinite fields. It is
acknowledged that the electrostatic potential ending at a different
voltage then at the start of the component would be physical. The
electron will then have a different energy, however this propagation of
energy is currently not implemented.

The grounded check still passes for small offsets from zero. In order to
prevent high derivatives from occurring at these discontinuities a
smooth-off is used. This smooth-off is a 10th order polynomial which
provides smooth tapered derivatives up to 9th order.

The profile is specified in the local reference frame of the component.
Once the component is put into the system a global reference frame is
used for calling the derivatives. These global positions are then
converted by the component to the local reference frame along the
optical axis. The off-axis field is created from the on-axis profile,
thus this already enforces the same reference frame as the system.

An illustrative example of how one would instantiate a sampled axial
field lens is shown below.

    fieldlens = RoundFieldLens.from_file_with_axial_samples(
        "field_lens_sampled.csv",
        kind_set=("magnetic", "electrostatic"),
        z=60e-3,
        name="Field_lens_1")

#### 3D

The 3D field lens essentially expands the methods used for sampled field
to multiple dimensions. It uses the same B-spline interpolation which
internally has multi-dimensional support. The supported file formats are
npz and csv which specify the E and B fields. Due to the methods used in
the expansion system, it is currently not possible to use variable grid
spacing.

Likewise, there are checks in place for various input errors in the same
way as the axial profile, this includes the grounded check. In contrast
to the axial sampled profile, the 3D field uses the more complex and
flexible built-in edge smooth-off option from the B-spline.

The EM grids can frequently be off-center with respect to the optical
axis. Thus an option has been put into place to manually center the
fields with a offset in the off-axis coordinates. The on-axis
positioning works in the same way as the sampled axial component.

### Analytic Axial and Multipole profiles {#sec: analytic input}

Another method to specify the on-axial profile of a field lens is using
the analytical function. This method requires specification of the
profile using torch based functions. An example function for a round
field lens is depicted below.

    def analytic(z: torch.Tensor, phi0 = 1e3, Q = 1e3, K = 1):
        width = 10e-3
        phi = phi0 * (
            torch.exp(K * torch.arctan(Q * (z + width / 2)))
            - torch.exp(K * torch.arctan(Q * (z - width / 2)))
        )
        return phi

This function is consequently converted into a batched or vectorized
function using `torch.vmap`. Higher derivatives can then be requested
using iterated `torch.func.jacrev`, this calculates the derivative using
automatic differentiation(AD). It was decided to use backward-mode AD
instead of forward-mode AD as this was found to perform the
differentiation $2.76\pm0.015$ times as fast. This was based upon
statistically evaluating 1000 computations using both AD methods over
the example field from above. The analytical field above can
consequently be depicted as well as its derivatives, see
[2.4](#fig:analytprofile){reference-type="ref+label"
reference="fig:analytprofile"}.

<figure id="fig:analyticalprofile" data-latex-placement="H">
<img src="./figures/analytical_fig.png" style="width:50.0%" />
<figcaption>Electrostatic potential profile and first derivative from
profile defined above</figcaption>
</figure>

The analytical fields are specified in the same reference frame as the
sampled fields.

## Field expansion {#field-expansion}

The ray tracer used within EM Ray Tracer expects precisely 3 fields from
each field components, these are $\textbf{E},\textbf{B},\Phi$. There is
currently no field component implemented that allows the user to specify
these directly, as that would request the user to provide more
information than strictly needed. In general, the electric field and the
electrostatic potential supply the same information, thus only one of
the two has to be specified. Even more so, symmetries present in the
field of the component can be used to further minimize the amount of
data the user has to specify. Expanding these symmetries is where the
field expansion system is used. The next sections will provide the main
methods used to extract the remaining information from the user data
such that the component can be used by the ray tracer.

### Laplace and Multipole expansion

The Laplace and multipole expansion make use of n-fold rotational
symmetries to expand the on-axis profiles to the 3D fields. See
[1.4](#sec:axial expansion){reference-type="ref+label"
reference="sec:axial expansion"} for how they work.

The Laplace solver expands round field lenses. The round field lens is
defined by the on-axis $\Phi_e,B_z$ fields which is by convention and
introduces an asymmetry. It was decided to truncate the field expansion
in such a way that the order of the expansion N is equal to the highest
of $r$ present in $\textbf{E}, \textbf{B}$. Consequently, the highest
power of $r$ present in the electrostatic potential is equal to the
$N+1$. [2.1](#tab:expansion-orders){reference-type="ref+label"
reference="tab:expansion-orders"} gives the concrete highest terms used
for the first few orders.

::: {#tab:expansion-orders}
   Order $N$   Transverse $E,\,B$   Longitudinal $E_z,\,B_z$   Potential $\Phi_e$
  ----------- -------------------- -------------------------- --------------------
       1            $r^{1}$                 $r^{0}$                 $r^{2}$
       3            $r^{3}$                 $r^{2}$                 $r^{4}$
       5            $r^{5}$                 $r^{4}$                 $r^{6}$
       7            $r^{7}$                 $r^{6}$                 $r^{8}$

  : Radial expansion terms by order $N$.
:::

\
Since the lens is round, all aberrations preserve rotational symmetry
and thus $C_{nm}$ must have m=0 for non-zero coefficients. Since the
polar coefficients are only allowed for $n+m= odd$, only odd order
aberration coefficients are present for round lenses. Evaluating the
Laplace expansion at even order thus does not change the aberrations
visible in the lens.

Regarding the computation methods, various considerations were made
during the implementation of the Laplace expansion. The coefficients for
each of the expansion orders are calculated once using a Horner's method
batched over all fields and then stored across evaluations in order to
minimize computations.\
Despite the rest of EM Ray Tracer working with x,y, the expansion uses u
which is defined as $u=x^2+y^2$ and calculated once at each evaluation.\
Repeated derivative calls are omitted by planning at the start of the
evaluation what derivatives will be needed based on the truncation.
These are then computed once and shared by each of the expansion series
per evaluation.\
The kind of fields present are determined primarily by the field
component carrying this information as a property. Otherwise, it is
determined by probing what fields are returned at an arbitrary point in
the field.

The expansion additionally caries a pre-computation method. This allows
for an axial positions tensor to be passed through the system and
compute the derivatives and coefficients in one batched call instead of
at each solver step. It requires the solver to know which z-positions
will be evaluated beforehand which is only applicable to fixed step
integrators such as Runge-Kutta 4. A test was performed on the effect of
this speed-up using pre-computed coefficients, it found that this
accelerates the computation by roughly $2.5$ times.

The implementation of the Multipole expansion shares many similarities
with the Laplace expansion. The primary difference is the field used to
define each of the angular order profiles. A multipole field lens uses
$\Phi_e,\Phi_b$ with their respective definitions
$\textbf{E}=-\nabla \Phi_e,\quad \textbf{B}=-\nabla \Phi_b$. This
preserves the symmetry between both fields and makes the implementation
more concise. The angular dependance could have been implemented in
various ways. It was chosen to use a real iterative polynomial method as
it introduced no trigonometric functions and removes the need of complex
dtypes. The iteration manually follows the effect of complex
multiplication. $$\begin{equation}
    r=x+iy \Rightarrow r^n=(x+iy)\cdot r^{n-1}
\end{equation}$$ Which results in the angular factors:

   $m$   $c_m = r^m \cos(m\theta)$   $s_m = r^m \sin(m\theta)$
  ----- --------------------------- ---------------------------
    1               $x$                         $y$
    2           $x^2 - y^2$                    $2xy$
    3          $x^3 - 3xy^2$               $3x^2y - y^3$

  : Real and imaginary parts of $(x + iy)^m$ for the first three
  harmonics.

\
The truncation depends on the same principle as the Laplace expansion,
however the angular order automatically introduces higher order terms of
r then would be expected using Laplace. Consequently the truncation has
to be stopped earlier to account for this. Due to the symmetry of the
both potentials, the truncations are only specified for the generalized
potential $P$, the longitudinal field $P_z$ and the transverse field
$Q$.

   Series                 #Terms
  -------- -------------------------------------
    $P$     $\lfloor (N + 1 - m)/2 \rfloor + 1$
   $P_z$      $\lfloor (N - m)/2 \rfloor + 1$
    $Q$       $\lfloor (N + 1 - m)/2 \rfloor$

  : Number of terms per series for angular order $m$, with radial order
  $N$.

\

### Fourier solver

The 3D field profile has a very different problem then the round and
multipole lenses. Unprocessed, the full $\textbf{E}$ and $\textbf{B}$
fields can already be requested at x,y,z. However, for the component to
work in the ray tracer, it also needs to supply the electrostatic
potential $\Phi_e$. Thus, there is the reverse problem of solving
$\Phi_e$ from $\textbf{E}=-\nabla\Phi_e$, see
[1.4.3](#sec: phi from fourier){reference-type="ref+label"
reference="sec: phi from fourier"}.

The method implemented in EM Ray tracer first converts $\textbf{E}$ to
the scalar field $\rho$ using the central difference method on the
original sampled grid. Afterwards, the Poisson equation
$\nabla^2\Phi_e=-\rho$ is solved in the Fourier domain. The solution
being real is used in order to half the number of operations when
converting to the Fourier domain. Phi is consequently corrected by
subtracting the mean value of phi at the entrance of the field.

## Solver

Ray tracing through the whole system requires evaluating of each
component in the order of their position along the optical axis. Each
component changes the state properties of the ray instance.

The ray object holds the properties x, x', y, y', $\delta$, weight/alive
and z. It is affected by the components described in
[2.2](#sec: optical system){reference-type="ref+label"
reference="sec: optical system"}. For thin components, the rays get
updated by the apply method of the component. For, field components the
equations of motion is used to update the ray state with each step
through the field.

### Equations of motion

The equation of motion describe the motion of a ray through the field.
It is of the shape: $$\begin{equation}
    \begin{pmatrix}
        x'\\ x'' \\ y' \\ y''
    \end{pmatrix}
    =    \begin{pmatrix}
        x'\\ f_x(x,x') \\ y' \\ f_y(y,y')
    \end{pmatrix}
\end{equation}$$ For paraxial, the equations of motion are described in
[1.2.2](#sec: paraxial){reference-type="ref+label"
reference="sec: paraxial"} while for non-paraxial they are described in
[1.2.3](#sec: non-paraxial){reference-type="ref+label"
reference="sec: non-paraxial"}. These equations of motion are based upon
steps small steps along the optical axis. This implementation is simpler
then the implementation using time based equations of motion. However,
it does restrict the flexibility of the tracer as electrons being
reflected can not be modeled.

### Integration {#sec: integration}

The solver integrates the field components using the equations of motion
from [1.2.2](#sec: paraxial){reference-type="ref+label"
reference="sec: paraxial"} or
[1.2.3](#sec: non-paraxial){reference-type="ref+label"
reference="sec: non-paraxial"} along the optical axis. Currently, two
integrators are implemented, Runge-Kutta 4 and velocity Verlet. See
[1.3](#sec: intergration theory){reference-type="ref+label"
reference="sec: intergration theory"} for more information on their
inner workings. Each step is applied to the whole ray bundle as a single
tensor operation. The field enters only through the equations of motion
$f$, so one field evaluation per $z$ is shared by all rays.

A field span of length $L$ is divided into $n=\lceil L/\Delta z\rceil$
equal steps with $h=L/n$, so the last step ends exactly on the span
boundary, where the next component starts. This makes the true stepsize
always lower or equal to the requested step size while exactly
preserving the component start and end points.

Runge Kutta 4 is used as the primary integrator in all systems of EM Ray
Tracer. Since RK4 only needs the field at $z_n$, $z_n+h/2$ and $z_n+h$,
the field coefficients are stored once on the half-step grid $z_0+kh/2$
with $k=0,1,2,...\rightarrow2n$.\
$\mathbf{k}_2$ and $\mathbf{k}_3$ share the midpoint, so a step costs
four evaluations of $\mathbf{f}$ but only three distinct field lookups.
The computationally expensive part, which are the axial derivatives and
the Laplace expansion of
[1.2.3](#sec: non-paraxial){reference-type="ref+label"
reference="sec: non-paraxial"}, is therefore evaluated once per
half-step grid point rather than once per ray and stage.

<figure id="fig:rk4_illustrativestep" data-latex-placement="H">
<img src="./figures/rk4_fig.png" style="width:50.0%" />
<figcaption>Points evaluated at each Runge-Kutta 4 step<span
class="citation" data-cites="lowebms_rk4"></span></figcaption>
</figure>

#### Runge-Kutta 4 argumentation

RK4 is the primary integrator due to a number of arguments:

- **Accuracy to cost ratio.** The global error $\mathcal{O}(h^4)$
  defined by the Butcher barrier[@Butcher2016], so halving the step
  reduces the error by a factor of 16. This matters because aberrations
  are small corrections. Third-order terms lie roughly $10^{-6}$ below
  the paraxial terms, and fitting coefficients such as $C_{30}$ and
  $C_{50}$ needs an error well below that. Methods of order 1 or 2 would
  need very small steps to reach this.

- **Order equals stages up to four.** RK4 is the highest-order explicit
  Runge--Kutta method whose number of stages equals its order. Order
  five already needs six stages (the Butcher barrier), so beyond RK4 the
  cost per step rises faster than the order. Consequently RK4 hits the
  sweet spot for the Runge-Kutta methods.

- **Smooth right-hand side.** The fields integrated by the solver are
  either defined by smooth analytic functions or naturally smoothed byt
  the interpolator, thus the high order of the RK4 method is actually
  realized. Thin elements with discontinuities such as the ideal thin
  lens are not evaluated by the integrator, therefore no step crosses a
  discontinuity.

- **No special structure is lost.** Velocity Verlet is symplectic and
  second-order only when the acceleration does not depend on the
  slope[@HairerGNI]. The magnetic terms $B\,y'$ and $B\,x'$, and the
  damping term $\gamma\phi'/(2\hat\phi)\,x'$ of the electrostatic case,
  both depend on the slope. Consequently, verlocity Verlet would lose
  its symplectic advantage there while remaining second order, RK4 does
  not have this issue an proceeds to be the better integrator.

- **Explicit and differentiable.** The step count is fixed by $\Delta z$
  and not adaptive, thus the computational graph has a fixed shape and
  gradients with respect to lens strengths and positions are obtained by
  automatic differentiation through the steps. An adaptive step size
  would make the graph depend on the parameters being
  optimized[@Chen2018].

- **Simplicity and batching.** RK4 uses no error estimate, and a fixed
  step is shared by all rays, therefore there is only one set of
  right-hand-side calls for the whole bundle.

  Method                  Order   Evaluations of $f$ per step  Remark
  ---------------------- ------- ----------------------------- ------------------------------------
  Euler                     1                  1               too inaccurate for aberration fits
  Velocity Verlet           2                1--2              implemented, not symplectic
  Runge-Kutta 4             4         4 (3 field lookups)      implemented
  Dormand--Prince 4(5)      5                6--7              adaptive, not yet implemented

  : Comparison of integrators for the equations of motion

#### Limitations

The step is fixed, so it does not adapt to the field. $\Delta z$ must be
small compared with the shortest length scale of the field. The step
size can be checked by repeating a trace with $\Delta z/2$ and comparing
the rays. The error should drop by about a factor of 16 according to the
Butcher barrier .

#### paraxial coefficient precalculation

For non-paraxial, the values for the equations of motion on the
half-step grid are calculated before hand using one batched call and
storing the values. The paraxial equations of motion instead go one step
further and do a batched computation of the coefficients used in the
ODE, as they are constant for all rays in the paraxial case. This allows
each step to only consist of a lookup for the coefficients and a matrix
multiplication on the state vector.

## Trajectory

The trajectory provides access to the results found by the solver. It
provides a number of options to the user for retrieving information from
the trace.

#### Position book keeping

The position of rays at z positions are only kept in 2 cases. Either it
is kept at planes as they are used to register information of the rays
at a z position.

Otherwise, snapshots can be used to store the position of the rays at a
large number of positions. If the user specifies the `"light"` option,
the snapshots are only made at all start and end positions of the
component. However if the snapshot feature is set to `True`, it will
store all evaluated position of the trace. This allows visualizations to
be made of non-linear sections at the cost of a more expensive
bookkeeping.

<figure id="fig:plottrajectory" data-latex-placement="H">
<img src="./figures/trajectory.png" style="width:100.0%" />
<figcaption>Illustration showing the effect of different snapshot modes.
Left shows the True snapshot mode which is accurate. The middle mode
show the "light" mode which simply linearly uses the end points to plot
the rays. The right figure shows a graph with only the points for the
"light" mode.</figcaption>
</figure>

## Visualization

The visualization module produces 2D ray and spot diagrams with
`matplotlib` and 3D ray plots with `pyvista`. Trajectory plots require a
trace made with `record=True`.

#### Basic plots

These plots form the building blocks used for the visualization system.

- `plot_rays`: creates a ray plot of the off-axis coordinates $x$ or $y$
  against $z$, in m or mm, with either axis orientation. Rays blocked by
  an aperture end at that plane. It can also return the largest plotted
  off-axis value, which is used to set axis limits.

- `plot_spot`: creates a spot diagram of the surviving rays on a plane.

- `plot_rays_3d`: 3D view of the ray paths.

#### Visualizing elements

When an optical system is supplied, `draw_components` overlays its
elements on the ray diagram such that their presence is visible. The
thin lenses are modelled as solid lines, planes are dashed lines,
apertures are thick bars with an opening, while deflectors and biprisms
project as markers on the optical axis. Lenses and planes are labeled by
their name if specified.

#### Standard and composite plots

Finally there is a `Standardplots` group that uses the building blocks
from above to create more complex visualizations.

- `single`: one ray diagram with automatically scaled limits, shown on
  screen or saved to a path given on the command line.

- `multi_order`: side-by-side comparison of the paraxial solution and
  the non-paraxial solutions of order $1, 3, \dots$ up to a chosen
  order. All the orders are integrated with the same fixed-step RK4
  scheme. Optionally, it shows the normalized on-axis fields $\Phi$ and
  $B_z$, and marks the plane that minimizes the RMS spot radius within a
  given spatial interval, this will also show the found spot radius in
  nm.

## Aberration analysis

The results from the trace can be analyzed for aberrations using the
aberrations analysis system. This consists of 3 sub-systems: the general
coefficient fit, the plane of least RMS estimator and a rotation fitter.
Both the general coefficient fit and the rotation fit are applied at a
pre-specified plane. It is often desired to find and analyze the plane
at which the image made is sharpest. That is where the estimator for the
least RMS plane is used.

### General coefficient fit

The general coefficient fit requires the user to specify the basis to
use for the fitting. These basis are discussed in section
[1.6](#sec: aberration theory){reference-type="ref+label"
reference="sec: aberration theory"}. The following function is used to
fit against the found output positions. $$\begin{equation}
    \Delta w=\sum _{\alpha\beta\gamma\delta}^{\text{basis}}C_{\alpha\beta\gamma\delta}\cdot w^{\alpha}\overline{w}^\beta\omega^\gamma\overline{\omega}^\delta
\end{equation}$$ Here the input data is $w,\omega$ for each of the
starting reference rays. the output is the $\Delta w$ which is the same
as $w_{out}$ for each of the output rays, note this value has to be
de-rotated as rotation is not fitted in the general fit. All of the
coefficients $C_{\alpha\beta\gamma\delta}$ can be complex and thus there
are 2N equations for N rays used in the fitting process. The influence
of each ray is weighted using the weight/alive value it has at the
output plane. The following sum is minimized: $$\begin{equation}
    \min_\textbf{c}[\sum_i^{\text{rays}}W_i\cdot|w_{out,i}-\textbf{d}(w_i,\omega_i)\cdot\textbf{c}|^2]
\end{equation}$$ Where $\textbf{c}$ is a real valued tensor which holds
both the real and imaginary coefficient values. $W$ is the weight tensor
that ensures the weight found for each ray is included in the fit. The
columns belonging to the same coefficient are normalized with 2-norm
before the fit, this is to ensure each of the coefficients get fitted on
equal footing. After the fit, the coefficients are then scaled back.

The least squares is performed using QR, as preserving accuracy for this
fit is more important that minimizing the number of computations by
using a different method such as Cholesky solve. The normal equations
from Cholesky solve would square the condition number, which increases
the risk of miss fitting.

### Estimator of least rms plane {#sec:least rms}

One of the most important capabilities the software must include is
being able to find the position at which an image is sharpest. EM Ray
Tracer uses the summed variance or RMS of the rays to determine this
sharpness. Thus minimizing this quantity finds the plane best suitable
for imaging. $$\begin{equation}
    r^2=Var(x)+Var(y)
\end{equation}$$ EM Ray Tracer provides two different methods for
finding the plane that minimizes this quantity. The first method used
the optimization framework setup by the optimization system. It uses the
$r^2$ value as the loss function at position $z$ and minimizes this
using any of the optimizers supported by PyTorch. It is generally
recommended to use Adam or L-BFGS for the optimization, Adam for when
the loss function is rougher while L-BFGS in case it is mostly smooth.

The second is an iterative grid search, which reduces the risk of ending
in a local minimum, as can happen with gradient-based methods. The full
trajectory is recorded and linearly interpolated. The specified domain
is sampled with a spacing equal to the integration step size, using at
most 1000 points, and the point with the smallest RMS radius is
selected. The interval between its two neighboring points is then
sampled again. This refinement is repeated at most ten times, and stops
earlier once the difference with the neighboring points is sufficiently
small.

[2.7](#fig:IGS1){reference-type="ref+label" reference="fig:IGS1"} gives
an illustrative example of a ray crossing where one of the steps in the
iterative process is performed. The sample point on this grid that
minimizes the RMS values is indicated in red. Note that the points just
outside the domain are evaluated as well to ensure the complete domain
is checked.

<figure id="fig:IGS1" data-latex-placement="H">
<img src="./figures/IGS.png" style="width:100.0%" />
<figcaption>Illustration demonstrating one step of the iterative grid
search</figcaption>
</figure>

Similarly, [2.8](#fig:IGS2){reference-type="ref+label"
reference="fig:IGS2"} gives an illustration on how the convergence
sequence finds the minima of the RMS loss function.

<figure id="fig:IGS2" data-latex-placement="H">
<img src="./figures/IGS2.png" style="width:100.0%" />
<figcaption>Figure illustrating the iterative convergence sequence
implemented</figcaption>
</figure>

Provided that the initial grid is fine enough to resolve the global
minimum, the second method finds it within the specified domain at the
cost of more computations.

### Rotation

The rotation applied on the rays has to be removed before performing the
aberration fit, as the general fit does not account for this. There are
multiple method to do so allowed by EM Ray Tracer. The simplest is the
user specifying the rotation manually in case it is known from a
different source. In case it is unknown to the user, it can be found
using either a direct fit or a Larmor fit.

#### direct fit

The direct fit only uses information from the output plane and the
reference starting rays. It use least squares to make a best guess on
how much of a rotation the rays have experienced when traveling through
the system. This method suffers from some ambiguity as a cross over of
the rays and a rotation of pi appear to be equal in output. Thus, it was
decided the direct fit is only allowed to find a rotation spanning from
$-\pi/2$ to $\pi/2$.

The least squares performed on a rotation matrix can be solved
analytically[@DrydenMardia1998]. Using the 2 equations:
$$\begin{equation*}
    z=\sum_{\text{rays : }i } w_i\cdot\overline{\text{ref}_i}\cdot W_i
\end{equation*}$$ $$\begin{equation*}
    \theta=\operatorname{arctan2}(Im(s),Re(s))
\end{equation*}$$ Where $w_i$ is the output position, $\text{ref}_i$ is
the reference value of the starting rays, this is either $w_{in}$ or
$\omega_{in}$. Therefore the rotation works well from a point source or
a set of parallel rays. However in the case both the slopes and
positions vary per ray a joint method is used. This method assumes the
unrotated system can be approximated by a linaer model of the form:
$$\begin{equation}
    w_{out}=M_{0}w_{in}+M_{1}\omega_{in} + \text{offset}
\end{equation}$$ With $M_{0},M_{1}$ real coefficients. If rotation is
present, it is assumed to multiply the whole right hand side by
$e^{i\theta}$. Thus a weighted least squares is performed to find
$c_0=e^{i\theta}M_{0},\,c_1=e^{i\theta}M_{1}$ which is then squared and
summed to prevent the sign from $M$ to affect the result.
$$\begin{equation*}
    s=c_0^2+c_1^2
\end{equation*}$$ Finally the rotation is found using
$\theta=\frac{1}{2}\operatorname{arctan2}(Im(s),Re(s))$.

#### Larmor fit

The Larmor fit method instead extracts the rotation information from the
on-axis magnetic field and electrostatic potential, it solves the
integral in
[\[eq: larmor integral\]](#eq: larmor integral){reference-type="ref+label"
reference="eq: larmor integral"}. $$\begin{equation}
    \label{eq: larmor integral}
    \theta=\int_{system}\eta\frac{B_z}{2\sqrt{\hat\Phi}}dz
\end{equation}$$ With $\eta=\sqrt{\frac{e}{2m_e}}$ and $\hat\Phi$ the
on-axis relativistic electrostatic potential, see
[1.2.1](#sec: EOM relativistic){reference-type="ref+label"
reference="sec: EOM relativistic"}. The on-axis $B_z$ and $\Phi$
profiles are requested from all components of the system, this Larmor
fit currently only supports round field lenses.

The integration method used is Simpson integration. For each field
component it defaults to using 2001 points for the integration on that
component. Simpson's integration was chosen as the error scales with
$\mathcal{O}(h^4)$ and provides a sweet spot between accuracy and
efficiency for the smooth function that are expected to be
evaluated[@burden2015numerical].

The rotation found from this integral is exact and has no ambiguity,
however it is wrapped on purpose to provide symmetry with the direct
rotation fit. The sign is instead handled by the aberration coefficients
for both fitting methods.

## Optimization

The optimization system is responsible for providing optimization
methods which are applicable to a great variety of parameters used
throughout the system. It has been taken into consideration during the
development to allow gradient optimization in most regions of EM Ray
Tracer. The parameters that can be optimized or used to optimize range
from component positions, lengths and field parameters to aberration
coefficients and spot sizes.

### Objectives

There are a number of objectives internally defined by EM Ray Tracer.
These contain a loss function that when minimized should optimize for
the objective.

- **Ray target**, this objective evaluates how close rays end up at a
  specified point on a plane. It returns the mean squared distance from
  the rays with respect to this point.

- **Spot size**, this objective was presented earlier in
  [2.8.2](#sec:least rms){reference-type="ref+label"
  reference="sec:least rms"}. It returns the summed variance of the rays
  and can be minimized for a sharper image.

- **Transmission**, optimizes for the rays to a specified transmission
  percentage. The loss function returns the squared percentile
  difference.

- **Image plane**, is used to make the system have a gaussian image
  plane at a target point. The loss function returns the squared
  difference between the target and true gaussian plane position.

- **Magnification**, optimizes the system for a target magnification,
  can optionally also include optimization for a target rotation. The
  loss function is the squared (absolute) difference between the target
  and true magnification.

- **Focal length**, optimizes the system for a target focal length. The
  loss function is the squared absolute difference between the target
  and true focal length.

- **Aberration target**, optimizes the system for one of the aberration
  coefficients. The loss function is the squared absolute difference
  between the target and true value.

### Optimizers and Schedulers

There are a number of optimizer and scheduler types by default supported
in EM Ray Tracer. The optimizer type determines how the parameters are
adjusted based upon the current position and gradients as well as past
positions and gradients. A scheduler is optional and introduces variable
learning throughout the optimization process. It monitors the progress
of the optimization process and changes the learning rate accordingly to
speedup the convergence and prevent divergence.

The optimizers supported by default in EM Ray Tracer are:

- **Adam**, this is a first-order method with a adaptive step size for
  each individual parameter, it is computed from running averages of the
  gradient over previous steps. Robust for rough loss functions and as
  such it is a good default choice.

- **AdamW**, similar to regular Adam but with a slight decay on the
  weights/value of the parameters. This does not make sense for
  parameters like the position of the focal plane, as the zero is
  arbitrary. Parameters such are aberration coefficients do benefit for
  this as it can prevent blow-up.

- **SGD**, the simplest optimizer that updates the parameters only using
  the gradient of the last step, which is scaled by the learning rate
  and made negative. Optionally momentum can be used to prevent ending
  up in a local minima.

- **LBFGS**, this is a quasi-Newton method that approximates the inverse
  Hessian from a limited history of gradients. By default it uses a
  strong Wolfe line search for the step length. This method should be
  used as default on smooth loss functions as it generally converges
  fastest and finds a good learning rate by itself.

The schedulers supported by default in EM Ray Tracer are:

- **Plateau**, reduces the learning rate by a fixed factor when the
  monitored loss has not improved for a set number of steps (the
  patience). Adapts to the actual training progress.

- **Exponential**, multiplies the learning rate by a constant factor
  $\gamma<1$ for every step, this gives a smooth, steady decay that is
  non-adaptive.

- **Cosine Annealing**, decreases the learning rate from its initial
  value to a small minimum using a half cosine over a pre-specified
  number of steps. The decay is slow at the start and end, while it is
  fastest in the middle.

<figure id="fig:schedulers" data-latex-placement="H">
<img src="./figures/schedulers.png" style="width:80.0%" />
<figcaption>Illustration of the learning rate adjustment of the
schedulers used throughout EM Ray Tracer</figcaption>
</figure>

