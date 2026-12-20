# Theory

EM Ray Tracer is a computational platform for electron-optical
simulation and design that utilizes concepts and methods from several
scientific and engineering disciplines. Its development requires the
implementation and combination of theories spanning a broad range of
fields, from classical electron mechanics to numerical analysis.

The following sections provide a detailed overview of the theoretical
foundations and computational methods implemented throughout EM Ray
Tracer.

## Optical components {#thin optical components}

This section will constrain itself to the mathematics and physics behind
optical components. Many of these components fall under thin components,
these are assumed to be infinitesimally thin along the optical axis and
are therefore not physical. However as the mathematics becomes
considerably easier using this approximation and as many components can
be sufficiently modelled as thin lens, it is still a very useful piece
of theory for both modelling and educational purposes.

These optical components can generally be split up into two groups:
linear and non-linear components. This distinction will first be
illustrated after which various optical components will be discussed,
all of which are implemented in EM Ray Tracer.

### Linear and non-linear components

In EM Ray Tracer, a ray at point z along the optical axis is described
by x, x', y, y', $\delta$, weight/alive. x and y determine the position
of the ray away from the origin centred at the optical axis. x' and y'
determine the slope of the ray $\frac{dx}{dz}$ and $\frac{dy}{dz}$
respectively. $\delta$ is used to add a parameter indicating the energy
spread of each ray, on this only chromatic components have effect.
Finally, weight/alive is relevant for elements that terminate rays such
as apertures. This value represents how much of the ray should still
contribute in a measurement, if any. This last property is evaluated
separately from the previous properties as components may only lower it
but are not allowed to use it to influence the other parameters. This
should be expected as a lower intensity ray should still follow the same
path as a higher intensity ray.

When a ray travels through a thin optical component, each of these will
be instantaneously adjusted by the component. Linear components are
linear on their adjustment, as a result, the component can be fully
described by a matrix. $$\begin{equation*}
\textbf{r}=
    \begin{pmatrix}
        x\\\
        x'\\
        y\\\
        y'
    \end{pmatrix}
    ,\quad \textbf{r}_{out}= M_{component}\cdot \textbf{r}_{in}
\end{equation*}$$ The capability of writing a component as a matrix
gives the benefit of chaining, where multiple linear components are
combined into one matrix and thus one linear component.
$$\begin{equation*}
    \textbf{r}_{out}= M_{system}\cdot \textbf{r}_{in}=\prod_{c}^{system} M_c \cdot\textbf{r}_{in}
\end{equation*}$$ Where $c$ is a component in the system. This attribute
of chaining is lost for non-linear components where each ray has to be
evaluated at each thin component individually to trace it fully through
the system.

It is often convenient to use complex numbers to represent rays. A
complex number is then used for the position $w$ and the slope $\omega$.
$$\begin{equation}
\label{complex representation}
\textbf{r}=
\begin{pmatrix}
    w\\
    \omega
\end{pmatrix}
,\quad w=x+iy,\quad\omega=x' +iy'
\end{equation}$$ EM Ray Tracer is setup capable of supporting chromatic
thin components, however there are no standard elements implemented
currently that showcase this. Chromatic thin components ended up being
outside of the scope of this package for now but their implementation is
considered for the nearby future, primarily for educational purposes.

### Ideal thin lens

The ideal thin lens has the function to focus all rays that are parallel
to the optical axis into one point. This point is commonly referred to
as the focal point and is precisely at distance f after the ideal thin
lens on the optical axis. A parallel ray thus needs to gain a slope of
their current displacement r from the axis over the focal length which
points inward. It is therefore found that $\Delta r'=-r/f$. It can be
seen that this adjustment is linear which indicates this thin lens is a
linear component. As a result a matrix can be setup for the state vector
$[x,x',y,y']$. $$\begin{equation}
M_{\text{thin lens}}=
\begin{bmatrix}
    1 & 0& 0& 0 \\
     -1/f & 1& 0& 0 \\
      0 & 0& 1& 0 \\
       0 & 0& -1/f& 1 \\
\end{bmatrix}
\end{equation}$$ It is important to note that EM Ray Tracer generally
prefers the use of power $p$ over focal length $f$. Power is defined as
$p\equiv1/f$ which results in the matrix. $$\begin{equation}
M_{\text{thin lens}}=
\begin{bmatrix}
    1 & 0& 0& 0 \\
     -p & 1& 0& 0 \\
      0 & 0& 1& 0 \\
       0 & 0& -p& 1 \\
\end{bmatrix}
\end{equation}$$

### Free space propagation

Perhaps surprisingly, the propagation of a ray through free space can
also modeled as an optical components. This results from the state
vector changing with movement along the optical axis even without the
presence of other components. With a distance d moved along the axis the
slope x', y' takes affect on each of their respective coordinates. This
is evidently linear and thus a propagation matrix can be set up.
$$\begin{equation}
M_{\text{free space}}=
\begin{bmatrix}
    1 & d& 0& 0 \\
     0 & 1& 0& 0 \\
      0 & 0& 1& d \\
       0 & 0& 0& 1 \\
\end{bmatrix}
\end{equation}$$

### Rotation

The rays can also be rotated by a thin component. This is of essence in
order to describe misaligned components. The below matrix is effectively
an Euler rotation matrix for a rotation of $\theta$ around the optical
axis. $$\begin{equation}
M_{\text{rotation}}=
\begin{bmatrix}
    cos(\theta) & 0 & -sin(\theta)& 0 \\
     0 & cos(\theta)& 0& -sin(\theta) \\
      sin(\theta) & 0& cos(\theta)& 0 \\
       0 & sin(\theta)& 0& cos(\theta) \\
\end{bmatrix}
\end{equation}$$

### Aperture

The aperture contrasts to the other components discussed so far. The
aperture does not influence the path of the electron and consequently
leaves the state vector $[x,x',y,y',\delta]$ untouched. It instead
affects the weight/alive property of each ray. For a simple round
aperture all rays larger then the specified radius are set to dead and
are not counted in the final trace past the aperture.

If instead an edge width is specified, we speak of a so called soft
aperture. This aperture will then smoothly change the transmission
weight it gives to the rays when passing across the edge from
$r-\frac{w_{edge}}{2}$ to $r+ \frac{w_{edge}}{2}$. The type of function
used to do create this smooth curve is
[\[smoothstep aperture\]](#smoothstep aperture){reference-type="ref+label"
reference="smoothstep aperture"}. $$\begin{equation}
\label{smoothstep aperture}
    f(t)=t^2(3-2t)
\end{equation}$$ Where,
$$t\equiv\frac{R_{outer}^2-r^2}{R_{outer}^2-R_{inner}^2}$$ and $t$ is
clamped between 0 and 1. The application of this soft edge function is
illustrated below.

<figure id="fig:placeholder" data-latex-placement="H">
<img src="./figures/softedge.png" style="width:100.0%" />
<figcaption>Soft aperture edge of radius <span
class="math inline"><em>R</em> = 2</span> mm and edge width <span
class="math inline"><em>w</em> = 1</span> mm.<br />
(a) Transmission against radius <span
class="math inline"><em>r</em></span> for several edge widths, <span
class="math inline"><em>w</em> = 0</span> is the hard edge.<br />
(b) The chosen width in detail: the linear variable <span
class="math inline"><em>t</em></span> (dashed) from <a
href="#smoothstep aperture" data-reference-type="ref+label"
data-reference="smoothstep aperture">[smoothstep aperture]</a> is mapped
through the smoothstep from <a href="#smoothstep aperture"
data-reference-type="ref+label"
data-reference="smoothstep aperture">[smoothstep aperture]</a> (solid).
The shaded band runs from <span
class="math inline"><em>R</em> − <em>w</em>/2</span> to <span
class="math inline"><em>R</em> + <em>w</em>/2</span>.<br />
(c) Ray weight in the aperture plane, with the inner and outer radii of
the band marked.</figcaption>
</figure>

### Multipole

A quadrupole has the intention of focusing along one axis and defocusing
with equal strength along the opposite axis. This can be represented by
a linear map on a state vector of the form: $$\begin{equation}
M_{\text{quadrupole}}=
\begin{bmatrix}
    1 & 0& 0& 0 \\
     -p & 1& 0& 0 \\
      0 & 0& 1& 0 \\
       0 & 0& p& 1 \\
\end{bmatrix}
\end{equation}$$ This is indeed very straight forward and intuitive.
However once the question arises how to expand this to nth-pole or
multipole maps, difficulties arise.

Fortunately, there is another fairly intuitive way of implementing these
multipoles. Lets again start with the quadrupole. For this element, the
properties mentionned from before can be rephrased in the following way.

- for +x $\Rightarrow$ -x kick for converge

- for +y $\Rightarrow$ +y kick for diverge

- for -x $\Rightarrow$ +x kick for converge

- for -y $\Rightarrow$ -y kick for diverge

If we now represent the state and kick as complex numbers w and k where
real is along the x axis and imaginary is along the y axis, using the
convention from
[\[complex representation\]](#complex representation){reference-type="ref+label"
reference="complex representation"}. $$k=\Delta x'+i\Delta y'$$ It can
then be seen that using the conjugate of w keeps sign of x while
flipping the sign of y, consequently it is stated.
$$k\propto \overline{w}$$ To match the kick in strength to that from the
linear map, it is found that for a quadrupole $k=-p\cdot \overline{w}$.

A quadrupole has 2 fold symmetry, that implies when sweeping the
argument of the incoming beam from 0 to 2pi, one will come across 2 full
cycles of converge-diverge-converge. 1 fold symmetry belongs to a dipole
and consists of a constant kick of the slopes in one direction. while
higher order folds such as 3 fold and 4 fold belong to hexapole and
octupole respectively. Reaching these higher orders can be achieved by
raising $\overline{w}$ to a power, this effectively increases the number
of spins/cycles per physical rotation of the ray-argument and with that
increases the number of folds. As a result the general formula for a
n-fold multipole is: $$\begin{equation}
    k=-p\cdot (\overline{w})^{n-1}
\end{equation}$$ Note that this equation is non-linear in w and thus a
multipole can not be described using matrices with exception to the
quadrupole and the dipole(a constant kick).

## Axial equations of motion

This section will present a derivation on how the equations of motion
for an electron in an static electromagnetic field are setup. This
section will also show how the par-axial approximation is derived for a
rotationally symmetric field and it will present the full non-par axial
equations of motion[@HawkesKasper2018].

### relativistic equations of motion {#sec: EOM relativistic}

The electron microscopes this software is designed for often have
electron voltages ranging from 1kV up to 200 kV. At 1 kV the speed of
the electron according to the classical theory is overestimated by 0.15%
while at 200 kV this overestimate increase to 27.24%.

<figure id="fig:placeholder" data-latex-placement="H">
<img src="./figures/electron_rel.png" style="width:50.0%" />
<figcaption>Illustration showing deviation between classical an
relativistic theory on the speed of the electron when having been
accelerated by a voltage<span class="citation"
data-cites="richtberg_virtuelle_experimente"></span></figcaption>
</figure>

Consequently, the equations of motion of an electron need to take into
account relativity in order to be accurate. The following section is
therefore built upon the theories of special relativity instead of
Newtonian.

In an electric field the change in the electron's kinetic energy is
directly related to the change in energy due to the electric field as
described in [\[eq:energy_E\]](#eq:energy_E){reference-type="ref+label"
reference="eq:energy_E"}. $$\begin{equation}
    \label{eq:energy_E}
    \frac{d}{dt}(\gamma mc^2)=-\frac{d}{dt}(q\Phi(r,z))=e\dot\Phi
\end{equation}$$ Consequently, $$\begin{equation}
    \label{eq:lorentz_from_Phi}
    \gamma=1+\frac{e\Phi(r,z)}{mc^2}
\end{equation}$$ With the the signed charge $q=-e$ filled in, with e the
magnitude of charge a single electron has.\
This potential $\Phi(r,z)$ is to be defined relative to when the
electron was at zero kinetic energy, consequently
$\Phi(r,z)=\Phi_{\text{field}}(r,z)+\Phi_0$. where $\Phi_0$ is the
voltage of the cathode and $\Phi_{\text{field}}(r,z)$ is the field of
the lens which goes to 0 for large r or z, i.e. the potential is
grounded.

Using $E^2=p^2c^2+m^2c^4$ and $E=\gamma mc^2$
[\[eq:pfromlorentz\]](#eq:pfromlorentz){reference-type="ref+label"
reference="eq:pfromlorentz"} is found. $$\begin{equation}
    \label{eq:pfromlorentz}
    p^2=(\gamma^2-1)m^2c^2
\end{equation}$$
[\[eq:lorentz_from_Phi\]](#eq:lorentz_from_Phi){reference-type="ref+label"
reference="eq:lorentz_from_Phi"} can be applied to $\gamma^2-1$.
$$\begin{equation}
    \label{eq:gamma2}
    \gamma^2-1=\frac{2e\Phi}{mc^2}(1+\frac{e\Phi}{2mc^2})\equiv\frac{2e\hat\Phi}{mc^2}
\end{equation}$$ where $\hat\Phi$ is defined as the electric potential
with relativistic correction according to
[\[eq:phi_hat_def\]](#eq:phi_hat_def){reference-type="ref+label"
reference="eq:phi_hat_def"}. $$\begin{equation}
    \label{eq:phi_hat_def}
    \hat\Phi\equiv\Phi(1+\frac{e\Phi}{2mc^2})
\end{equation}$$ Finally, combining
[\[eq:pfromlorentz\]](#eq:pfromlorentz){reference-type="ref+label"
reference="eq:pfromlorentz"} with
[\[eq:gamma2\]](#eq:gamma2){reference-type="ref+label"
reference="eq:gamma2"} results in a
[\[eq:phi_hat to p\]](#eq:phi_hat to p){reference-type="ref+label"
reference="eq:phi_hat to p"} linking $\Phi$ to momentum.
$$\begin{equation}
    \label{eq:phi_hat to p}
    p=\sqrt{2me\hat\Phi}
\end{equation}$$ Newtons second law which holds for each orthogonal axis
i is stated in [\[eq:N2\]](#eq:N2){reference-type="ref+label"
reference="eq:N2"}. $$\begin{equation}
    \label{eq:N2}
    \frac{dp_i}{dt}=\sum_k F_{i,k}
\end{equation}$$ This can be rewritten $$\begin{equation}
    \label{eq:momentum_z}
    \frac{dp_i}{dt}=\frac{d(\gamma m\frac{dx_i}{dt})}{dz}v_z=\frac{d(p_zx_i')}{dz}v_z
\end{equation}$$

### Paraxial approximation {#sec: paraxial}

Initially, the force field can be simplified by discarding the higher
order terms. The force is found using the lorentz equation for an
electron: $$\begin{equation}
    \textbf{F}=e\nabla\Phi-e\textbf{v}\times\textbf{B}
\end{equation}$$ For the force resulting from the electric field:
$$\begin{equation}
    \label{eq:paraxial_E_force}
    F_z=e\partial_z\Phi(r,z)\approx e\Phi(z)'
\end{equation}$$
$$F_x=e\partial_x\Phi\approx-\frac{1}{2}ex\Phi''(z),F_y\approx-\frac{1}{2}ey\Phi''(z)$$
For the magnetic field, using
equation[\[eq:bztobr\]](#eq:bztobr){reference-type="ref+label"
reference="eq:bztobr"} with $B_z(z,r)\approx B_z(z)$: $$\begin{equation}
    B_z(r,z)\approx B_z(z)
\end{equation}$$ $$B_r\approx-\frac{1}{2}rB_z'(z)$$
$$B_x\approx-\frac{1}{2}xB_z'(z),\,B_y\approx-\frac{1}{2}yB_z'(z)$$
Consequently the force resulting from the magnetic field:
$$\begin{equation}
    \label{eq:paraxial_B_force}
    F_z=\frac{1}{2}eB_z'(z)(x'y-y'x)v_z\approx 0
\end{equation}$$
$$F_x=-ev_z(y'B_z(z)+\frac{1}{2}yB_z'(z)),\,F_y=+ev_z(x'B_z(z)+\frac{1}{2}xB_z'(z))$$
Furthermore, newton 2 from
[\[eq:N2\]](#eq:N2){reference-type="ref+label" reference="eq:N2"} is
solved using
[\[eq:momentum_z\]](#eq:momentum_z){reference-type="ref+label"
reference="eq:momentum_z"} while using the statement. $$\begin{equation}
v=|\textbf{v}|=\sqrt{v_z^2+v_x^2+v_y^2}=v_z\sqrt{1+x'^2+y'^2}
\end{equation}$$ However, paraxial discards the second order or higher
terms therefore. $$\begin{equation}
    \label{eq:paraxial_N2}
    p_z=\frac{p}{\sqrt{1+x'^2+y'2}}\approx p,\,v_z\approx v
\end{equation}$$ This applied returns $$\begin{equation}
    \frac{dp_i}{dt}\approx v\frac{d(px'_i)}{dz}=vp'x_i'+vpx_i''
\end{equation}$$ Finally both the force fields in
[\[eq:paraxial_B_force\]](#eq:paraxial_B_force){reference-type="ref+label"
reference="eq:paraxial_B_force"} and
[\[eq:paraxial_E_force\]](#eq:paraxial_E_force){reference-type="ref+label"
reference="eq:paraxial_E_force"} are combined with newton 2 and
[\[eq:paraxial_N2\]](#eq:paraxial_N2){reference-type="ref+label"
reference="eq:paraxial_N2"}. $$\begin{equation}
    vpx''=-vp'x'-\frac{1}{2}ex\Phi''-ev(y'B_z+yB_z'/2)
\end{equation}$$ $$\begin{equation}
    vpy''=-vp'y'-\frac{1}{2}ey\Phi''+ev(x'B_z+xB_z'/2)
\end{equation}$$ Which simplifies further using
[\[eq:phi_hat to p\]](#eq:phi_hat to p){reference-type="ref+label"
reference="eq:phi_hat to p"} with
$\frac{p'}{p}=\frac{\gamma\Phi'}{2\hat\Phi}$. $$\begin{equation}
\label{paraxial eom}
    x"=-\frac{\gamma\Phi'}{2\hat\Phi}x'-\frac{\gamma \Phi''}{4\hat\Phi} x-s(y'B_z+yB_z'/2)
\end{equation}$$ $$\begin{equation}
    y"=-\frac{\gamma\Phi'}{2\hat\Phi}y'-\frac{\gamma \Phi''}{4\hat\Phi} y+s(x'B_z+xB_z'/2)
\end{equation}$$ Where $s=\frac{e}{p}=\sqrt{\frac{e}{2m\hat\Phi}}$

### Non-paraxial {#sec: non-paraxial}

Nth order non-paraxial truncation in **---** increases complexity of the
par axial approximations made previously. Two truncation decisions were
made.\
The axial fields $B_z,\phi$ are expanded using the laplace expansion to
find the components\
$B_z,B_x,B_y,E_z,E_x,E_y,\phi$ as a function of $x,y,z$. Each of these
components order is defined by the highest power of $r^n$ they contain.
For a Nth order laplace expansion, the field components
$\textbf{E},\textbf{B}$ are truncated to Nth order while the voltage
$\phi$ is truncated to (N+1)th order in order to ensure the derivatives
agree.\
Finally, **---** does not truncate the geometric term
$w\equiv\sqrt{1+(x')^2+(y')^2}$ but is kept in this full form. Even
though this makes the truncation of the final equations of motion
incomplete, it preserves the separation between the field truncation and
the equations of motion. Numerically it slightly slows down the
computation for lower orders in return for higher accuracy. However, as
directly computing the sqrt is more efficient and accurate for higher
orders it was chosen as the more convenient method. The final equations
of motion are depicted in
[\[eq:non-paraxialEOM\]](#eq:non-paraxialEOM){reference-type="ref+label"
reference="eq:non-paraxialEOM"} where
$s\equiv\sqrt{\frac{e}{2m_e\hat\phi}}$ $$\begin{equation}
    \label{eq:non-paraxialEOM}
    x''=w^2\frac{\gamma}{2\hat\phi}(x'E_z-E_x) + s\cdot w(B_y(1+(x')^2)-B_zy'-x'y'B_x)
\end{equation}$$

$$y''=w^2\frac{\gamma}{2\hat\phi}(y'E_z-E_y) - s\cdot w(B_x(1+(y')^2)-B_zx'-x'y'B_y)$$

With $w\equiv\sqrt{1+(x')^2+(y')^2}$.

## Interpolation {#sec: intergration theory}

Solving the (non-) paraxial equations of motion for an electron ray can
not be done analytically as the static-electromagnetic fields it depend
upon may be of any shape. Consequently iterative step methods can be
used to find numerical solutions.

### Runge-Kutta 4 {#sec: rk4}

One such method under the name of Runge-Kutta 4 (RK4) was used to solve
these equations[@HairerI].

This method relies on a state vector $\textbf{q}$: $[x, x', y, y']$ and
a function $f$ that inputs the state vector and z and returns the
z-derivative of the state vector, $\textbf{q}'$: $[x',x'',y',y'']$. This
function $f$ is effectively the equations of motion presented in
[\[paraxial eom\]](#paraxial eom){reference-type="ref+label"
reference="paraxial eom"} and
[\[eq:non-paraxialEOM\]](#eq:non-paraxialEOM){reference-type="ref+label"
reference="eq:non-paraxialEOM"}. $$\begin{equation}
    \frac{d\textbf{q}}{dz}=f(\textbf{q},z)
\end{equation}$$ Additionally, the state $\textbf{q}_0$ at the first z
should be known which provides as a Dirichlet boundary condition. A
single RK4 step is depicted below. $$\begin{align*}
\mathbf{k}_1 &= \mathbf{f}\left(z_n,\ \mathbf{q}_n\right) \\
\mathbf{k}_2 &= \mathbf{f}\left(z_n + \tfrac{h}{2},\ \mathbf{q}_n + \tfrac{h}{2}\mathbf{k}_1\right) \\
\mathbf{k}_3 &= \mathbf{f}\left(z_n + \tfrac{h}{2},\ \mathbf{q}_n + \tfrac{h}{2}\mathbf{k}_2\right) \\
\mathbf{k}_4 &= \mathbf{f}\left(z_n + h,\ \mathbf{q}_n + h\,\mathbf{k}_3\right) \\
\mathbf{q}_{n+1} &= \mathbf{q}_n + \frac{h}{6}\left(\mathbf{k}_1 + 2\mathbf{k}_2 + 2\mathbf{k}_3 + \mathbf{k}_4\right), \qquad z_{n+1} = z_n + h
\end{align*}$$ The accumulated error of RK4 scales with
$\mathcal{O}(h^4)$, where $h$ is the stepsize.

### Velocity Verlet {#sec: velocity verlet}

A second method used to solve these equations is velocity Verlet, which
is designed for second-order differential equations[@HairerGNI].

This method treats the position $\mathbf{r} = [x, y]$ and the slope
$\mathbf{v} = [x', y']$ separately, and relies on a function
$\mathbf{g}$ that inputs $\mathbf{r}$, $\mathbf{v}$ and $z$ and returns
the second z-derivative of the position, $\mathbf{a}$: $[x'', y'']$.
This function $\mathbf{g}$ is again given by the equations of motion
presented in
[\[paraxial eom\]](#paraxial eom){reference-type="ref+label"
reference="paraxial eom"} and
[\[eq:non-paraxialEOM\]](#eq:non-paraxialEOM){reference-type="ref+label"
reference="eq:non-paraxialEOM"}. $$\begin{equation}
    \frac{d^2\mathbf{r}}{dz^2}=\mathbf{g}\left(\mathbf{r},\frac{d\mathbf{r}}{dz},z\right)
\end{equation}$$ Additionally, $\mathbf{r}_0$ and $\mathbf{v}_0$ at the
first z should be known, which serve as initial conditions. Since
$\mathbf{g}$ depends on $\mathbf{v}$, the standard scheme would be
implicit in $\mathbf{v}_{n+1}$. Therefore, a predicted slope
$\tilde{\mathbf{v}}_{n+1}$ is used. A single velocity Verlet step is
depicted below. $$\begin{align*}
\mathbf{a}_n &= \mathbf{g}\left(\mathbf{r}_n,\ \mathbf{v}_n,\ z_n\right) \\
\mathbf{r}_{n+1} &= \mathbf{r}_n + h\,\mathbf{v}_n + \tfrac{h^2}{2}\mathbf{a}_n \\
\tilde{\mathbf{v}}_{n+1} &= \mathbf{v}_n + h\,\mathbf{a}_n \\
\mathbf{a}_{n+1} &= \mathbf{g}\left(\mathbf{r}_{n+1},\ \tilde{\mathbf{v}}_{n+1},\ z_n + h\right) \\
\mathbf{v}_{n+1} &= \mathbf{v}_n + \frac{h}{2}\left(\mathbf{a}_n + \mathbf{a}_{n+1}\right), \qquad z_{n+1} = z_n + h
\end{align*}$$ The accumulated error of this scheme scales with
$\mathcal{O}(h^2)$, where $h$ is the step size.

## Field expansion {#sec:axial expansion}

This section will explain how the software is able to support a variety
of field input methods. Eventually all field components need to be
evaluated by the (non-)paraxial solver which expects information on
$\textbf{E}, \textbf{B}, \Phi_e$.

For axial round components, there is physically enough information from
the on-axis profiles $\Phi, B_z$ in order to Taylor-expand
transversally. Consequently, the user may specify these fields after
which the code will use a so called axial laplace expansion in order to
find the surrounding field.

For multipole non-round field components, i.e. field components with
higher orders of rotational symmetries. A multipole Laplace expansion is
used to evaluate the field of the optical axis.

Finally, complete 3D fields specified by the user also requires some
attention. Eventhough $\textbf{E}, \textbf{B}$ are already given, it is
still necessary to find the $\Phi_e$ component in order to trace the
electron. A fourier method will be detailed that was used in the
software to retrieve the potential as well.

### Axial Laplace expansion

The maxwell equations are presented in
[\[eq:Maxwell_general\]](#eq:Maxwell_general){reference-type="ref+label"
reference="eq:Maxwell_general"}.\
$$\begin{equation}
    \label{eq:Maxwell_general}
    \nabla\cdot \textbf{E}=\rho/\epsilon
\end{equation}$$ $$\nabla\cdot \textbf{B}=0$$
$$\nabla\times \textbf{E}=-\partial_t\textbf{B}$$
$$\nabla\times \textbf{B}=\mu \textbf{J}+\mu\epsilon\partial_t\textbf{E}$$
For locally stationary empty space
($\rho=0,\textbf{J}=\textbf{0},\partial_t\textbf{E}=\textbf{0},\partial_t\textbf{B}=\textbf{0}$)
these equations simplify to
[\[eq:maxwell_empty\]](#eq:maxwell_empty){reference-type="ref+label"
reference="eq:maxwell_empty"}. $$\begin{equation}
    \label{eq:maxwell_empty}
    \nabla\cdot \textbf{E}=0,\,\nabla\cdot \textbf{B}=0
\end{equation}$$
$$\nabla\times \textbf{E}=0,\,\nabla\times \textbf{B}=0$$ Even though
the symmetry between both field has not been broken, it is the
convention to use $\Phi$ for the electric field and $\textbf{B}$ for the
magnetic field. The electric potential $\Phi$ is defined as
$\textbf{E}\equiv-\nabla\Phi$ in this package. Finally, using
[\[eq:maxwell_empty\]](#eq:maxwell_empty){reference-type="ref+label"
reference="eq:maxwell_empty"} it can be shown that both field variables
follow the laplace equation as depicted in
[\[eq:laplace\]](#eq:laplace){reference-type="ref+label"
reference="eq:laplace"}. $$\begin{equation}
    \label{eq:laplace}
    \nabla^2\Phi=0,\,\nabla^2\textbf{B}=\textbf{0}
\end{equation}$$ The electric potential can be expanded around the
optical axis. Due to axis symmetry the field is only dependant on the
variables $r,z$ and can be written as: $$\begin{equation}
    \Phi(r,z)=\sum_{i=0}^\infty\Phi_i(z)r^i
\end{equation}$$ The laplace equation can be expanded in cilidrical
coordinates:
$$\nabla^2\Phi=\partial_{rr}\Phi+\frac{1}{r}\partial_r\Phi+\partial_{zz}\Phi=0$$
Applying the taylor expansion to the laplace equations returns the
recursive relation for each ith element:
$$-\Phi''_{i-2}(z)r^{i-2}=(i)(i-1)\Phi_i(z)r^{i-2}+i\Phi_i(z)r^{i-2}$$
$$\begin{equation}
    \Phi_i(z)=-\frac{1}{i^2}\Phi_{i-2}"(z)
\end{equation}$$ Finally, the expansion can be set up. Since the field
must be smooth and directionally independent, the $\Phi_1(z)$ must be 0.
From the recursive relation, all uneven terms are consequently 0 as
well. The same derivation holds for $B_z$. $$\begin{equation}
    \Phi(r,z)=\sum_{k=0}^\infty (\frac{-1}{4})^k\frac{1}{(k!)^2}\Phi^{(2k)}(z)r^{2k}
\end{equation}$$ $$\begin{equation}
    B_z(r,z)=\sum_{k=0}^\infty (\frac{-1}{4})^k\frac{1}{(k!)^2}B_z^{(2k)}(z)r^{2k}
\end{equation}$$ The other components of **B** can be found using
$\nabla\cdot B=\frac{1}{r}\partial_r(rB_r)+\partial_zB_z=0$.
$$\begin{equation}
    \label{eq:bztobr}
    \partial_r(rB_r)=-r\partial_zB_z(r,z)
\end{equation}$$

### Multipole Laplace expansion

For non-round lenses, the current theory developed can be extended to
higher order symmetries. each \"fold\" has its own magnitude and
orientation. Where 0 fold is equal to round lenses and thus equivalent
to the axial expansion.

In contrast to the axial expansion. The software uses both the
electrostatic as the magnetic potential in order to preserve symmetry
between both fields as both simply follow the laplace equation in free
space. $$\begin{equation}
    \nabla\Phi_E\equiv-\textbf{E}\quad \nabla\Phi_B\equiv-\textbf{B}
\end{equation}$$ $$\begin{equation}
    \label{eq:multi_laplace}
    \nabla^2\Phi_E=0,\,\nabla^2\Phi_B=0
\end{equation}$$ The multipole expansion is consequently equivalent for
both fields and thus stated for the generalized potential.
$$\begin{equation}
    \Phi(w,z)=Re[\sum_{m=0}^\infty\sum_{k=0}^\infty (\frac{-1}{4})^k\frac{m!}{k!(m+k)!}\Tilde{\Phi}_m^{(2k)}(z)w^{m+k}\bar{w}^k]
\end{equation}$$ With the complex convention from
[\[complex representation\]](#complex representation){reference-type="ref+label"
reference="complex representation"}, k is the order of the expansion and
m is the angular order of interest.\
$\Tilde{\Phi}_m^{(2k)}(z)=a_m-ib_m$ where a is the normal component
while b is the skew component, these specify the rotation and the
magnitude.

### Electro static potential from 3D fields {#sec: phi from fourier}

Computational software used in cooperation with this package regularly
returns the $\textbf{E},\textbf{B}$ vectors at all points x,y,z. However
since for the (non-)paraxial solver the phi fields is also required it
is now shown how phi is efficiently retrieved from a 3D grid of phi
values.

Rho at all positions can be found in the time domain using
$\nabla\cdot\textbf{E}=\rho$, this implements the central difference
method as the grid spacing is known. Consequently, the laplace equation
$\nabla^2\phi=-\rho$ is solved in the fourier domain as shown in
[\[fourier laplace\]](#fourier laplace){reference-type="ref+label"
reference="fourier laplace"}. $$\begin{equation}
    \label{fourier laplace}
    (k_x^2+k_y^2+k_z^2)\Tilde{\phi}=-\Tilde{\rho}
\end{equation}$$

## Analytic standard axial fields {#sec: analytic standard fields}

During the development of EM Ray Tracer, a testing setup was created in
order to validate whether the numerical results agreed with the
analytical theory. This analytical verification relied very heavily on
two analytical axial fields in particular, Glaser's magnetic field and
Schiske's electro-static field.

### Glaser's magnetic lens

Glaser's magnetic lens initially formulated by Walter Glaser is a round
magnetic lens commonly studied in electron optics[@Glaser1941]. As it is
a round lens, its 3D field can thus be defined fully from the on axis
$B_z$ profile, the profile is presented in
[\[eq: Glaser axial profile\]](#eq: Glaser axial profile){reference-type="ref+label"
reference="eq: Glaser axial profile"}. $$\begin{equation}
\label{eq: Glaser axial profile}
    B_z(z)=\frac{B_0}{1+(\frac{z}{a})^2}
\end{equation}$$ $B_0,a$ are the parameters in this equation. $B_0$
affects the global strength of the lens, $a$ influences how spread out
as well as how sharp the field is.

<figure id="fig:glaser varying" data-latex-placement="H">
<img src="./figures/glaser_profile.png" style="width:100.0%" />
<figcaption>Figure illustrating the Glaser axial profile<br />
(a) Shows the effect of varying <span
class="math inline"><em>a</em></span><br />
(b) Shows the effect of varying <span
class="math inline"><em>B</em><sub>0</sub></span></figcaption>
</figure>

### Schiske's electrostatic lens

Schiske's electrostatic lens initially formulated by Peter Schiske is a
round electrostatic lens commonly studied in electron
optics[@Schiske1953]. As it is a round lens, its 3D field can thus be
defined fully from the on axis $\Phi$ profile, the profile is presented
in
[\[eq: Schiske axial profile\]](#eq: Schiske axial profile){reference-type="ref+label"
reference="eq: Schiske axial profile"}. $$\begin{equation}
    \label{eq: Schiske axial profile}
    \Phi=\Phi_0(1-\frac{k^2}{1+(\frac{z}{a})^2})
\end{equation}$$ $\Phi_0,k,a$ are the parameters in this equation.
$\Phi_0$ is the voltage of the incoming electron with respect to the
voltage at which the electron was stationary. $k$ affects the strength
of the einzel lens, the closer k is to 1 the closer the electron will be
to becoming stationary at the field centre. $a$ influences how spread
out as well as how sharp the field is.

<figure id="fig:placeholder" data-latex-placement="H">
<img src="./figures/schiske_profile.png" style="width:100.0%" />
<figcaption>Figure illustrating Schiske’s axial profile<br />
(a) Shows the effect of varying <span
class="math inline"><em>k</em></span><br />
(b) Shows the effect of varying <span
class="math inline"><em>a</em></span></figcaption>
</figure>

## Aberrations {#sec: aberration theory}

An aberration is a deviation of the electron ray from the ideal
position. Say we have a lens, the purpose of the lens is generally to
focus all rays parallel to the optical axis onto a single point at
distance $f$ behind the lens center. However, real physical lenses
unfortunately often have small imperfections and consequently not all
rays ar at the same position when looking at 1 focal length behind the
lens center.

This plane at 1 focal length that is evaluated is arbitrary and can be
moved forward and backward, however one plane position can be found that
is fully in focus when only described by linear theory. That plane is
referred to as the gaussian plane.

The deviations of the ray evaluated at the plane from the ideal focus
point are $\Delta x$ and $\Delta y$. This can be written as a complex
number $\Delta w=\Delta x+ i\Delta y$ to simplify the notation. At the
same time the complex convention of
[\[complex representation\]](#complex representation){reference-type="ref+label"
reference="complex representation"} is used.

For a very general connection between these input and output variable,
one could propose a polynomial sum. This polynomial connection in
[\[eq: full_aberration\]](#eq: full_aberration){reference-type="ref+label"
reference="eq: full_aberration"} could in theory describe any smooth
aberration function given enough coefficients. $$\begin{equation}
    \label{eq: full_aberration}
    \Delta w=\sum_{\alpha\beta\gamma\delta}C_{\alpha\beta\gamma\delta}\cdot w^\alpha \bar{w}^\beta \omega^\gamma \bar{\omega}^\delta
\end{equation}$$ with each of the indices $\alpha,\beta,\gamma,\delta$
ranging from $0$ to $\infty$. $C_{\alpha\beta\gamma\delta}$ are the
complex aberration coefficients. $C_{1000}$ gives
$\Delta w=C_{1000}\cdot w$, which is simply defocus in case of parallel
starting rays. For this, the gaussian plane is at the plane that
minimizes defocus: $|C_{1000}|$. This very general form of coefficients
often called the monomial basis is straight forward in implementation
and is referred to as the \"full\" basis in EM Ray Tracer. However, the
meaning of each indices can be relatively unintuitive at higher orders.

### Polar basis

Another set of basis coefficients that is considered to be more
intuitive are the Krivanek style coefficients refered to as \"polar\" in
EM Ray Tracer[@Krivanek1999]. These coefficients of the form $C_{nm}$
indicate the radial order of the aberration with n, while the number m
indicates the polar order.

The polar basis of coefficients only support on-axis aberrations in
contrast to the full basis. Similar to the full basis it has a link to
the deviation $\Delta w$. $$\begin{equation}
    \Delta w=\sum_{nm}\frac{1}{n+1}[b\,C_{nm}\,\omega^a\bar\omega^{b-1}+a\,\bar C_{nm}\, \omega^b\bar\omega^{a-1} ]
\end{equation}$$ Where $a=\frac{n+1-m}{2}$ and $b=\frac{n+1+m}{2}$. A
visual representation of the aberrations within this basis can be seen
in [1.5](#fig:polar aberr){reference-type="ref+label"
reference="fig:polar aberr"}.

<figure id="fig:polar aberr" data-latex-placement="H">
<img src="./figures/polarfolds.png" style="width:50.0%" />
<figcaption>Figure illustrating the effect of each polar coefficient on
the ray<span class="citation"
data-cites="elementalmicroscopy_EM000005"></span></figcaption>
</figure>
