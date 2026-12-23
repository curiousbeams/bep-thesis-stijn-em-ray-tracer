---
title: Theory
numbering:
  enumerator: 4.%s
site:
  outline_maxdepth: 2
---

EM Ray Tracer is a computational platform for electron-optical simulation and design that utilizes concepts and methods from several scientific and engineering disciplines. Its development requires the implementation and combination of theories spanning a broad range of fields, from classical electron mechanics to numerical analysis.

The following sections provide a detailed overview of the theoretical foundations and computational methods implemented throughout EM Ray Tracer.

(sec-thin-components)=
## Optical components

This section will constrain itself to the mathematics and physics behind optical components. Many of these components fall under thin components, these are assumed to be infinitesimally thin along the optical axis and are therefore not physical. However as the mathematics becomes considerably easier using this approximation and as many components can be sufficiently modelled as thin lens, it is still a very useful piece of theory for both modelling and educational purposes.

These optical components can generally be split up into two groups: linear and non-linear components. This distinction will first be illustrated after which various optical components will be discussed, all of which are implemented in EM Ray Tracer.

### Linear and non-linear components

In EM Ray Tracer, a ray at point $z$ along the optical axis is described by $x$, $x'$, $y$, $y'$, $\delta$ and `weight`/`alive`. $x$ and $y$ determine the position of the ray away from the origin centred at the optical axis. $x'$ and $y'$ determine the slope of the ray, $\frac{\mathrm{d}x}{\mathrm{d}z}$ and $\frac{\mathrm{d}y}{\mathrm{d}z}$ respectively. $\delta$ is used to add a parameter indicating the energy spread of each ray, on this only chromatic components have effect. Finally, `weight`/`alive` is relevant for elements that terminate rays such as apertures. This value represents how much of the ray should still contribute in a measurement, if any. This last property is evaluated separately from the previous properties as components may only lower it but are not allowed to use it to influence the other parameters. This should be expected as a lower intensity ray should still follow the same path as a higher intensity ray.

When a ray travels through a thin optical component, each of these will be instantaneously adjusted by the component. Linear components are linear on their adjustment, as a result, the component can be fully described by a matrix.

$$
\mathbf{r}=
\begin{pmatrix}
    x \\
    x' \\
    y \\
    y'
\end{pmatrix},
\quad \mathbf{r}_{\mathrm{out}} = M_{\mathrm{component}} \cdot \mathbf{r}_{\mathrm{in}}
$$

The capability of writing a component as a matrix gives the benefit of chaining, where multiple linear components are combined into one matrix and thus one linear component.

$$
\mathbf{r}_{\mathrm{out}} = M_{\mathrm{system}} \cdot \mathbf{r}_{\mathrm{in}}
= \prod_{c}^{\mathrm{system}} M_c \cdot \mathbf{r}_{\mathrm{in}}
$$

Where $c$ is a component in the system. This attribute of chaining is lost for non-linear components where each ray has to be evaluated at each thin component individually to trace it fully through the system.

It is often convenient to use complex numbers to represent rays. A complex number is then used for the position $w$ and the slope $\omega$.

```{math}
:label: eq-complex-representation
\mathbf{r}=
\begin{pmatrix}
    w \\
    \omega
\end{pmatrix},
\quad w = x + iy,
\quad \omega = x' + iy'
```

EM Ray Tracer is setup capable of supporting chromatic thin components, however there are no standard elements implemented currently that showcase this. Chromatic thin components ended up being outside of the scope of this package for now but their implementation is considered for the nearby future, primarily for educational purposes.

### Ideal thin lens

The ideal thin lens has the function to focus all rays that are parallel to the optical axis into one point. This point is commonly referred to as the focal point and is precisely at distance $f$ after the ideal thin lens on the optical axis. A parallel ray thus needs to gain a slope of their current displacement $r$ from the axis over the focal length which points inward. It is therefore found that $\Delta r'=-r/f$. It can be seen that this adjustment is linear which indicates this thin lens is a linear component. As a result a matrix can be setup for the state vector $[x,x',y,y']$.

$$
M_{\text{thin lens}}=
\begin{bmatrix}
    1 & 0 & 0 & 0 \\
    -1/f & 1 & 0 & 0 \\
    0 & 0 & 1 & 0 \\
    0 & 0 & -1/f & 1
\end{bmatrix}
$$

It is important to note that EM Ray Tracer generally prefers the use of power $p$ over focal length $f$. Power is defined as $p\equiv 1/f$ which results in the matrix.

$$
M_{\text{thin lens}}=
\begin{bmatrix}
    1 & 0 & 0 & 0 \\
    -p & 1 & 0 & 0 \\
    0 & 0 & 1 & 0 \\
    0 & 0 & -p & 1
\end{bmatrix}
$$

### Free space propagation

Perhaps surprisingly, the propagation of a ray through free space can also modeled as an optical components. This results from the state vector changing with movement along the optical axis even without the presence of other components. With a distance $d$ moved along the axis the slope $x'$, $y'$ takes affect on each of their respective coordinates. This is evidently linear and thus a propagation matrix can be set up.

$$
M_{\text{free space}}=
\begin{bmatrix}
    1 & d & 0 & 0 \\
    0 & 1 & 0 & 0 \\
    0 & 0 & 1 & d \\
    0 & 0 & 0 & 1
\end{bmatrix}
$$

### Rotation

The rays can also be rotated by a thin component. This is of essence in order to describe misaligned components. The below matrix is effectively an Euler rotation matrix for a rotation of $\theta$ around the optical axis.

$$
M_{\text{rotation}}=
\begin{bmatrix}
    \cos\theta & 0 & -\sin\theta & 0 \\
    0 & \cos\theta & 0 & -\sin\theta \\
    \sin\theta & 0 & \cos\theta & 0 \\
    0 & \sin\theta & 0 & \cos\theta
\end{bmatrix}
$$

### Aperture

The aperture contrasts to the other components discussed so far. The aperture does not influence the path of the electron and consequently leaves the state vector $[x,x',y,y',\delta]$ untouched. It instead affects the `weight`/`alive` property of each ray. For a simple round aperture all rays larger then the specified radius are set to dead and are not counted in the final trace past the aperture.

If instead an edge width is specified, we speak of a so called soft aperture. This aperture will then smoothly change the transmission weight it gives to the rays when passing across the edge from $r-\frac{w_{\mathrm{edge}}}{2}$ to $r+\frac{w_{\mathrm{edge}}}{2}$. The type of function used to create this smooth curve is:

```{math}
:label: eq-smoothstep
f(t)=t^2(3-2t)
```

Where,

```{math}
:label: eq-soft-t
t\equiv\frac{R_{\mathrm{outer}}^2-r^2}{R_{\mathrm{outer}}^2-R_{\mathrm{inner}}^2}
```

and $t$ is clamped between 0 and 1. The application of this soft edge function is illustrated in [](#fig-softedge).

```{figure} ./figures/softedge.png
:label: fig-softedge
:width: 100%

Soft aperture edge of radius $R = 2$ mm and edge width $w = 1$ mm.

(a) Transmission against radius $r$ for several edge widths, $w = 0$ is the hard edge.

(b) The chosen width in detail: the linear variable $t$ (dashed) from {eq}`eq-soft-t` is mapped through the smoothstep from {eq}`eq-smoothstep` (solid). The shaded band runs from $R - w/2$ to $R + w/2$.

(c) Ray weight in the aperture plane, with the inner and outer radii of the band marked.
```

### Multipole

A quadrupole has the intention of focusing along one axis and defocusing with equal strength along the opposite axis. This can be represented by a linear map on a state vector of the form:

$$
M_{\text{quadrupole}}=
\begin{bmatrix}
    1 & 0 & 0 & 0 \\
    -p & 1 & 0 & 0 \\
    0 & 0 & 1 & 0 \\
    0 & 0 & p & 1
\end{bmatrix}
$$

This is indeed very straight forward and intuitive. However once the question arises how to expand this to $n$th-pole or multipole maps, difficulties arise.

Fortunately, there is another fairly intuitive way of implementing these multipoles. Lets again start with the quadrupole. For this element, the properties mentioned from before can be rephrased in the following way.

- for $+x \Rightarrow -x$ kick for converge
- for $+y \Rightarrow +y$ kick for diverge
- for $-x \Rightarrow +x$ kick for converge
- for $-y \Rightarrow -y$ kick for diverge

If we now represent the state and kick as complex numbers $w$ and $k$ where real is along the $x$ axis and imaginary is along the $y$ axis, using the convention from {eq}`eq-complex-representation`,

$$
k=\Delta x'+i\Delta y'
$$

It can then be seen that using the conjugate of $w$ keeps sign of $x$ while flipping the sign of $y$, consequently it is stated

$$
k\propto \overline{w}
$$

To match the kick in strength to that from the linear map, it is found that for a quadrupole $k=-p\cdot \overline{w}$.

A quadrupole has 2 fold symmetry, that implies when sweeping the argument of the incoming beam from $0$ to $2\pi$, one will come across 2 full cycles of converge-diverge-converge. 1 fold symmetry belongs to a dipole and consists of a constant kick of the slopes in one direction, while higher order folds such as 3 fold and 4 fold belong to hexapole and octupole respectively. Reaching these higher orders can be achieved by raising $\overline{w}$ to a power, this effectively increases the number of spins/cycles per physical rotation of the ray-argument and with that increases the number of folds. As a result the general formula for a $n$-fold multipole is:

$$
k=-p\cdot (\overline{w})^{n-1}
$$

Note that this equation is non-linear in $w$ and thus a multipole can not be described using matrices with exception to the quadrupole and the dipole (a constant kick).

(sec-axialeom)=
## Axial equations of motion

This section will present a derivation on how the equations of motion for an electron in an static electromagnetic field are setup. This section will also show how the paraxial approximation is derived for a rotationally symmetric field and it will present the full non-paraxial equations of motion [@HawkesKasper2018].

(sec-eom-relativistic)=
### Relativistic equations of motion

The electron microscopes this software is designed for often have electron voltages ranging from 1 kV up to 200 kV. At 1 kV the speed of the electron according to the classical theory is overestimated by 0.15% while at 200 kV this overestimate increase to 27.24%.

```{figure} ./figures/electron_rel.png
:label: fig-classical-vs-relativistic
:width: 50%

Illustration showing deviation between classical and relativistic theory on the speed of the electron when having been accelerated by a voltage [@richtberg_virtuelle_experimente]
```

Consequently, the equations of motion of an electron need to take into account relativity in order to be accurate. The following section is therefore built upon the theories of special relativity instead of Newtonian.

In an electric field the change in the electron's kinetic energy is directly related to the change in energy due to the electric field as described in {eq}`eq-energy`.

```{math}
:label: eq-energy
\frac{\mathrm{d}}{\mathrm{d}t}(\gamma mc^2)=-\frac{\mathrm{d}}{\mathrm{d}t}(q\Phi(r,z))=e\dot\Phi
```

Consequently,

```{math}
:label: eq-lorentz-from-phi
\gamma=1+\frac{e\Phi(r,z)}{mc^2}
```

With the signed charge $q=-e$ filled in, with $e$ the magnitude of charge a single electron has.

This potential $\Phi(r,z)$ is to be defined relative to when the electron was at zero kinetic energy, consequently $\Phi(r,z)=\Phi_{\text{field}}(r,z)+\Phi_0$, where $\Phi_0$ is the voltage of the cathode and $\Phi_{\text{field}}(r,z)$ is the field of the lens which goes to 0 for large $r$ or $z$, i.e. the potential is grounded.

Using $E^2=p^2c^2+m^2c^4$ and $E=\gamma mc^2$, {eq}`eq-p-from-lorentz` is found.

```{math}
:label: eq-p-from-lorentz
p^2=(\gamma^2-1)m^2c^2
```

{eq}`eq-lorentz-from-phi` can be applied to $\gamma^2-1$.

```{math}
:label: eq-gamma2
\gamma^2-1=\frac{2e\Phi}{mc^2}\left(1+\frac{e\Phi}{2mc^2}\right)\equiv\frac{2e\hat\Phi}{mc^2}
```

where $\hat\Phi$ is defined as the electric potential with relativistic correction according to {eq}`eq-phi-hat-def`.

```{math}
:label: eq-phi-hat-def
\hat\Phi\equiv\Phi\left(1+\frac{e\Phi}{2mc^2}\right)
```

Finally, combining {eq}`eq-p-from-lorentz` with {eq}`eq-gamma2` results in {eq}`eq-phi-hat-to-p` linking $\Phi$ to momentum.

```{math}
:label: eq-phi-hat-to-p
p=\sqrt{2me\hat\Phi}
```

Newtons second law which holds for each orthogonal axis $i$ is stated in {eq}`eq-n2`.

```{math}
:label: eq-n2
\frac{\mathrm{d}p_i}{\mathrm{d}t}=\sum_k F_{i,k}
```

This can be rewritten

```{math}
:label: eq-momentum-z
\frac{\mathrm{d}p_i}{\mathrm{d}t}=\frac{\mathrm{d}\left(\gamma m\frac{\mathrm{d}x_i}{\mathrm{d}t}\right)}{\mathrm{d}z}v_z=\frac{\mathrm{d}(p_zx_i')}{\mathrm{d}z}v_z
```

(sec-paraxial)=
### Paraxial approximation

Initially, the force field can be simplified by discarding the higher order terms. The force is found using the Lorentz equation for an electron:

$$
\mathbf{F}=e\nabla\Phi-e\mathbf{v}\times\mathbf{B}
$$

For the force resulting from the electric field:

```{math}
:label: eq-paraxial-e-force
\begin{aligned}
F_z &= e\,\partial_z\Phi(r,z)\approx e\,\Phi'(z) \\
F_x &= e\,\partial_x\Phi\approx-\tfrac{1}{2}\,e\,x\,\Phi''(z),
\qquad F_y\approx-\tfrac{1}{2}\,e\,y\,\Phi''(z)
\end{aligned}
```

For the magnetic field, using {eq}`eq-bz-to-br` with $B_z(r,z)\approx B_z(z)$:

$$
\begin{aligned}
B_z(r,z) &\approx B_z(z) \\
B_r &\approx-\tfrac{1}{2}\,r\,B_z'(z) \\
B_x &\approx-\tfrac{1}{2}\,x\,B_z'(z),
\qquad B_y\approx-\tfrac{1}{2}\,y\,B_z'(z)
\end{aligned}
$$

Consequently the force resulting from the magnetic field:

```{math}
:label: eq-paraxial-b-force
\begin{aligned}
F_z &= \tfrac{1}{2}\,e\,B_z'(z)\,(x'y-y'x)\,v_z\approx 0 \\
F_x &= -e\,v_z\left(y'B_z(z)+\tfrac{1}{2}\,y\,B_z'(z)\right),
\qquad F_y=+e\,v_z\left(x'B_z(z)+\tfrac{1}{2}\,x\,B_z'(z)\right)
\end{aligned}
```

Furthermore, Newton's second law from {eq}`eq-n2` is solved using {eq}`eq-momentum-z` while using the statement

$$
v=\lvert\mathbf{v}\rvert=\sqrt{v_z^2+v_x^2+v_y^2}=v_z\sqrt{1+x'^2+y'^2}
$$

However, paraxial discards the second order or higher terms therefore

```{math}
:label: eq-paraxial-n2
p_z=\frac{p}{\sqrt{1+x'^2+y'^2}}\approx p,\qquad v_z\approx v
```

This applied returns

$$
\frac{\mathrm{d}p_i}{\mathrm{d}t}\approx v\frac{\mathrm{d}(px_i')}{\mathrm{d}z}=vp'x_i'+vpx_i''
$$

Finally both the force fields in {eq}`eq-paraxial-b-force` and {eq}`eq-paraxial-e-force` are combined with Newton's second law and {eq}`eq-paraxial-n2`.

$$
\begin{aligned}
vp\,x'' &= -vp'x'-\tfrac{1}{2}\,e\,x\,\Phi''-e\,v\left(y'B_z+yB_z'/2\right) \\
vp\,y'' &= -vp'y'-\tfrac{1}{2}\,e\,y\,\Phi''+e\,v\left(x'B_z+xB_z'/2\right)
\end{aligned}
$$

Which simplifies further using {eq}`eq-phi-hat-to-p` with $\frac{p'}{p}=\frac{\gamma\Phi'}{2\hat\Phi}$.

```{math}
:label: eq-paraxial-eom
\begin{aligned}
x'' &= -\frac{\gamma\Phi'}{2\hat\Phi}x'-\frac{\gamma\Phi''}{4\hat\Phi}x-s\left(y'B_z+yB_z'/2\right) \\
y'' &= -\frac{\gamma\Phi'}{2\hat\Phi}y'-\frac{\gamma\Phi''}{4\hat\Phi}y+s\left(x'B_z+xB_z'/2\right)
\end{aligned}
```

Where $s=\frac{e}{p}=\sqrt{\frac{e}{2m\hat\Phi}}$.

(sec-non-paraxial)=
### Non-paraxial

Nth order non-paraxial truncation in EM Ray Tracer increases complexity of the paraxial approximations made previously. Two truncation decisions were made.

The axial fields $B_z,\Phi$ are expanded using the Laplace expansion to find the components $B_z,B_x,B_y,E_z,E_x,E_y,\Phi$ as a function of $x,y,z$. Each of these components order is defined by the highest power of $r^n$ they contain. For a $N$th order Laplace expansion, the field components $\mathbf{E},\mathbf{B}$ are truncated to $N$th order while the voltage $\Phi$ is truncated to $(N+1)$th order in order to ensure the derivatives agree.

Finally, EM Ray Tracer does not truncate the geometric term $w\equiv\sqrt{1+(x')^2+(y')^2}$ but is kept in this full form. Even though this makes the truncation of the final equations of motion incomplete, it preserves the separation between the field truncation and the equations of motion. Numerically it slightly slows down the computation for lower orders in return for higher accuracy. However, as directly computing the square root is more efficient and accurate for higher orders it was chosen as the more convenient method. The final equations of motion are depicted in {eq}`eq-non-paraxial-eom` where $s\equiv\sqrt{\frac{e}{2m_e\hat\Phi}}$.

```{math}
:label: eq-non-paraxial-eom
\begin{aligned}
x'' &= w^2\frac{\gamma}{2\hat\Phi}\left(x'E_z-E_x\right)
+ s\,w\left(B_y\left(1+(x')^2\right)-B_zy'-x'y'B_x\right) \\
y'' &= w^2\frac{\gamma}{2\hat\Phi}\left(y'E_z-E_y\right)
- s\,w\left(B_x\left(1+(y')^2\right)-B_zx'-x'y'B_y\right)
\end{aligned}
```

With $w\equiv\sqrt{1+(x')^2+(y')^2}$.

(sec-integration-theory)=
## Interpolation

Solving the (non-)paraxial equations of motion for an electron ray can not be done analytically as the static-electromagnetic fields it depend upon may be of any shape. Consequently iterative step methods can be used to find numerical solutions.

(sec-rk4)=
### Runge-Kutta 4

One such method under the name of Runge-Kutta 4 (RK4) was used to solve these equations [@HairerI].

This method relies on a state vector $\mathbf{q}$: $[x, x', y, y']$ and a function $\mathbf{f}$ that inputs the state vector and $z$ and returns the $z$-derivative of the state vector, $\mathbf{q}'$: $[x',x'',y',y'']$. This function $\mathbf{f}$ is effectively the equations of motion presented in {eq}`eq-paraxial-eom` and {eq}`eq-non-paraxial-eom`.

$$
\frac{\mathrm{d}\mathbf{q}}{\mathrm{d}z}=\mathbf{f}(\mathbf{q},z)
$$

Additionally, the state $\mathbf{q}_0$ at the first $z$ should be known which provides as a Dirichlet boundary condition. A single RK4 step is depicted below.

$$
\begin{aligned}
\mathbf{k}_1 &= \mathbf{f}\left(z_n,\ \mathbf{q}_n\right) \\
\mathbf{k}_2 &= \mathbf{f}\left(z_n + \tfrac{h}{2},\ \mathbf{q}_n + \tfrac{h}{2}\mathbf{k}_1\right) \\
\mathbf{k}_3 &= \mathbf{f}\left(z_n + \tfrac{h}{2},\ \mathbf{q}_n + \tfrac{h}{2}\mathbf{k}_2\right) \\
\mathbf{k}_4 &= \mathbf{f}\left(z_n + h,\ \mathbf{q}_n + h\,\mathbf{k}_3\right) \\
\mathbf{q}_{n+1} &= \mathbf{q}_n + \frac{h}{6}\left(\mathbf{k}_1 + 2\mathbf{k}_2 + 2\mathbf{k}_3 + \mathbf{k}_4\right),
\qquad z_{n+1} = z_n + h
\end{aligned}
$$

The accumulated error of RK4 scales with $\mathcal{O}(h^4)$, where $h$ is the stepsize.

(sec-velocity-verlet)=
### Velocity Verlet

A second method used to solve these equations is velocity Verlet, which is designed for second-order differential equations [@HairerGNI].

This method treats the position $\mathbf{r} = [x, y]$ and the slope $\mathbf{v} = [x', y']$ separately, and relies on a function $\mathbf{g}$ that inputs $\mathbf{r}$, $\mathbf{v}$ and $z$ and returns the second $z$-derivative of the position, $\mathbf{a}$: $[x'', y'']$. This function $\mathbf{g}$ is again given by the equations of motion presented in {eq}`eq-paraxial-eom` and {eq}`eq-non-paraxial-eom`.

$$
\frac{\mathrm{d}^2\mathbf{r}}{\mathrm{d}z^2}=\mathbf{g}\left(\mathbf{r},\frac{\mathrm{d}\mathbf{r}}{\mathrm{d}z},z\right)
$$

Additionally, $\mathbf{r}_0$ and $\mathbf{v}_0$ at the first $z$ should be known, which serve as initial conditions. Since $\mathbf{g}$ depends on $\mathbf{v}$, the standard scheme would be implicit in $\mathbf{v}_{n+1}$. Therefore, a predicted slope $\tilde{\mathbf{v}}_{n+1}$ is used. A single velocity Verlet step is depicted below.

$$
\begin{aligned}
\mathbf{a}_n &= \mathbf{g}\left(\mathbf{r}_n,\ \mathbf{v}_n,\ z_n\right) \\
\mathbf{r}_{n+1} &= \mathbf{r}_n + h\,\mathbf{v}_n + \tfrac{h^2}{2}\mathbf{a}_n \\
\tilde{\mathbf{v}}_{n+1} &= \mathbf{v}_n + h\,\mathbf{a}_n \\
\mathbf{a}_{n+1} &= \mathbf{g}\left(\mathbf{r}_{n+1},\ \tilde{\mathbf{v}}_{n+1},\ z_n + h\right) \\
\mathbf{v}_{n+1} &= \mathbf{v}_n + \frac{h}{2}\left(\mathbf{a}_n + \mathbf{a}_{n+1}\right),
\qquad z_{n+1} = z_n + h
\end{aligned}
$$

The accumulated error of this scheme scales with $\mathcal{O}(h^2)$, where $h$ is the step size.

(sec-axial-expansion)=
## Field expansion

This section will explain how the software is able to support a variety of field input methods. Eventually all field components need to be evaluated by the (non-)paraxial solver which expects information on $\mathbf{E}, \mathbf{B}, \Phi_e$.

For axial round components, there is physically enough information from the on-axis profiles $\Phi, B_z$ in order to Taylor-expand transversally. Consequently, the user may specify these fields after which the code will use a so called axial Laplace expansion in order to find the surrounding field.

For multipole non-round field components, i.e. field components with higher orders of rotational symmetries, a multipole Laplace expansion is used to evaluate the field off the optical axis.

Finally, complete 3D fields specified by the user also requires some attention. Even though $\mathbf{E}, \mathbf{B}$ are already given, it is still necessary to find the $\Phi_e$ component in order to trace the electron. A Fourier method will be detailed that was used in the software to retrieve the potential as well.

### Axial Laplace expansion

The Maxwell equations are presented in {eq}`eq-maxwell-general`.

```{math}
:label: eq-maxwell-general
\begin{aligned}
\nabla\cdot\mathbf{E} &= \rho/\epsilon \\
\nabla\cdot\mathbf{B} &= 0 \\
\nabla\times\mathbf{E} &= -\partial_t\mathbf{B} \\
\nabla\times\mathbf{B} &= \mu\mathbf{J}+\mu\epsilon\,\partial_t\mathbf{E}
\end{aligned}
```

For locally stationary empty space ($\rho=0,\ \mathbf{J}=\mathbf{0},\ \partial_t\mathbf{E}=\mathbf{0},\ \partial_t\mathbf{B}=\mathbf{0}$) these equations simplify to {eq}`eq-maxwell-empty`.

```{math}
:label: eq-maxwell-empty
\begin{aligned}
\nabla\cdot\mathbf{E} &= 0, & \nabla\cdot\mathbf{B} &= 0 \\
\nabla\times\mathbf{E} &= 0, & \nabla\times\mathbf{B} &= 0
\end{aligned}
```

Even though the symmetry between both fields has not been broken, it is the convention to use $\Phi$ for the electric field and $\mathbf{B}$ for the magnetic field. The electric potential $\Phi$ is defined as $\mathbf{E}\equiv-\nabla\Phi$ in this package. Finally, using {eq}`eq-maxwell-empty` it can be shown that both field variables follow the Laplace equation as depicted in {eq}`eq-laplace`.

```{math}
:label: eq-laplace
\nabla^2\Phi=0,\qquad\nabla^2\mathbf{B}=\mathbf{0}
```

The electric potential can be expanded around the optical axis. Due to axis symmetry the field is only dependent on the variables $r,z$ and can be written as:

$$
\Phi(r,z)=\sum_{i=0}^\infty\Phi_i(z)r^i
$$

The Laplace equation can be expanded in cylindrical coordinates:

$$
\nabla^2\Phi=\partial_{rr}\Phi+\frac{1}{r}\partial_r\Phi+\partial_{zz}\Phi=0
$$

Applying the Taylor expansion to the Laplace equation returns the recursive relation for each $i$th element:

$$
-\Phi''_{i-2}(z)\,r^{i-2}=i(i-1)\Phi_i(z)\,r^{i-2}+i\,\Phi_i(z)\,r^{i-2}
$$

$$
\Phi_i(z)=-\frac{1}{i^2}\Phi''_{i-2}(z)
$$

Finally, the expansion can be set up. Since the field must be smooth and directionally independent, $\Phi_1(z)$ must be 0. From the recursive relation, all uneven terms are consequently 0 as well. The same derivation holds for $B_z$.

$$
\begin{aligned}
\Phi(r,z) &= \sum_{k=0}^\infty\left(\frac{-1}{4}\right)^k\frac{1}{(k!)^2}\Phi^{(2k)}(z)\,r^{2k} \\
B_z(r,z) &= \sum_{k=0}^\infty\left(\frac{-1}{4}\right)^k\frac{1}{(k!)^2}B_z^{(2k)}(z)\,r^{2k}
\end{aligned}
$$

The other components of $\mathbf{B}$ can be found using $\nabla\cdot\mathbf{B}=\frac{1}{r}\partial_r(rB_r)+\partial_zB_z=0$.

```{math}
:label: eq-bz-to-br
\partial_r(rB_r)=-r\,\partial_zB_z(r,z)
```

### Multipole Laplace expansion

For non-round lenses, the current theory developed can be extended to higher order symmetries. Each "fold" has its own magnitude and orientation, where 0 fold is equal to round lenses and thus equivalent to the axial expansion.

In contrast to the axial expansion, the software uses both the electrostatic and the magnetic potential in order to preserve symmetry between both fields as both simply follow the Laplace equation in free space.

$$
\nabla\Phi_E\equiv-\mathbf{E},\qquad\nabla\Phi_B\equiv-\mathbf{B}
$$

```{math}
:label: eq-multi-laplace
\nabla^2\Phi_E=0,\qquad\nabla^2\Phi_B=0
```

The multipole expansion is consequently equivalent for both fields and thus stated for the generalized potential.

```{math}
:label: eq-multipole-expansion
\Phi(w,z)=\mathrm{Re}\left[\sum_{m=0}^\infty\sum_{k=0}^\infty\left(\frac{-1}{4}\right)^k\frac{m!}{k!(m+k)!}\,\tilde{\Phi}_m^{(2k)}(z)\,w^{m+k}\bar{w}^k\right]
```

With the complex convention from {eq}`eq-complex-representation`, $k$ is the order of the expansion and $m$ is the angular order of interest.

$\tilde{\Phi}_m^{(2k)}(z)=a_m-ib_m$ where $a$ is the normal component while $b$ is the skew component, these specify the rotation and the magnitude.

(sec-phi-from-fourier)=
### Electrostatic potential from 3D fields

Computational software used in cooperation with this package regularly returns the $\mathbf{E},\mathbf{B}$ vectors at all points $x,y,z$. However since for the (non-)paraxial solver the $\Phi$ field is also required it is now shown how $\Phi$ is efficiently retrieved from a 3D grid of field values.

$\rho$ at all positions can be found in the spatial domain using $\nabla\cdot\mathbf{E}=\rho$, this implements the central difference method as the grid spacing is known. Consequently, the Laplace equation $\nabla^2\Phi=-\rho$ is solved in the Fourier domain as shown in {eq}`eq-fourier-laplace`.

```{math}
:label: eq-fourier-laplace
(k_x^2+k_y^2+k_z^2)\,\tilde{\phi}=-\tilde{\rho}
```

(sec-analytic-standard-fields)=
## Analytic standard axial fields

During the development of EM Ray Tracer, a testing setup was created in order to validate whether the numerical results agreed with the analytical theory. This analytical verification relied very heavily on two analytical axial fields in particular, Glaser's magnetic field and Schiske's electrostatic field.

### Glaser's magnetic lens

Glaser's magnetic lens initially formulated by Walter Glaser is a round magnetic lens commonly studied in electron optics [@Glaser1941]. As it is a round lens, its 3D field can thus be defined fully from the on-axis $B_z$ profile, the profile is presented in {eq}`eq-glaser-axial-profile`.

```{math}
:label: eq-glaser-axial-profile
B_z(z)=\frac{B_0}{1+\left(\frac{z}{a}\right)^2}
```

$B_0,a$ are the parameters in this equation. $B_0$ affects the global strength of the lens, $a$ influences how spread out as well as how sharp the field is.

```{figure} ./figures/glaser_profile.png
:label: fig-glaser-varying
:width: 100%

Figure illustrating the Glaser axial profile.

(a) Shows the effect of varying $a$.

(b) Shows the effect of varying $B_0$.
```

### Schiske's electrostatic lens

Schiske's electrostatic lens initially formulated by Peter Schiske is a round electrostatic lens commonly studied in electron optics [@Schiske1953]. As it is a round lens, its 3D field can thus be defined fully from the on-axis $\Phi$ profile, the profile is presented in {eq}`eq-schiske-axial-profile`.

```{math}
:label: eq-schiske-axial-profile
\Phi=\Phi_0\left(1-\frac{k^2}{1+\left(\frac{z}{a}\right)^2}\right)
```

$\Phi_0,k,a$ are the parameters in this equation. $\Phi_0$ is the voltage of the incoming electron with respect to the voltage at which the electron was stationary. $k$ affects the strength of the einzel lens, the closer $k$ is to 1 the closer the electron will be to becoming stationary at the field centre. $a$ influences how spread out as well as how sharp the field is.

```{figure} ./figures/schiske_profile.png
:label: fig-schiske-profile
:width: 100%

Figure illustrating Schiske's axial profile.

(a) Shows the effect of varying $k$.

(b) Shows the effect of varying $a$.
```

(sec-aberration-theory)=
## Aberrations

An aberration is a deviation of the electron ray from the ideal position. Say we have a lens, the purpose of the lens is generally to focus all rays parallel to the optical axis onto a single point at distance $f$ behind the lens center. However, real physical lenses unfortunately often have small imperfections and consequently not all rays are at the same position when looking at 1 focal length behind the lens center.

This plane at 1 focal length that is evaluated is arbitrary and can be moved forward and backward, however one plane position can be found that is fully in focus when only described by linear theory. That plane is referred to as the Gaussian plane.

The deviations of the ray evaluated at the plane from the ideal focus point are $\Delta x$ and $\Delta y$. This can be written as a complex number $\Delta w=\Delta x+ i\Delta y$ to simplify the notation. At the same time the complex convention of {eq}`eq-complex-representation` is used.

For a very general connection between these input and output variables, one could propose a polynomial sum. This polynomial connection in {eq}`eq-full-aberration` could in theory describe any smooth aberration function given enough coefficients.

```{math}
:label: eq-full-aberration
\Delta w=\sum_{\alpha\beta\gamma\delta}C_{\alpha\beta\gamma\delta}\cdot w^\alpha\,\bar{w}^\beta\,\omega^\gamma\,\bar{\omega}^\delta
```

with each of the indices $\alpha,\beta,\gamma,\delta$ ranging from $0$ to $\infty$. $C_{\alpha\beta\gamma\delta}$ are the complex aberration coefficients. $C_{1000}$ gives $\Delta w=C_{1000}\cdot w$, which is simply defocus in case of parallel starting rays. For this, the Gaussian plane is at the plane that minimizes defocus: $\lvert C_{1000}\rvert$. This very general form of coefficients often called the monomial basis is straightforward in implementation and is referred to as the "full" basis in EM Ray Tracer. However, the meaning of each index can be relatively unintuitive at higher orders.

### Polar basis

Another set of basis coefficients that is considered to be more intuitive are the Krivanek style coefficients referred to as "polar" in EM Ray Tracer [@Krivanek1999]. These coefficients of the form $C_{nm}$ indicate the radial order of the aberration with $n$, while the number $m$ indicates the polar order.

The polar basis of coefficients only supports on-axis aberrations in contrast to the full basis. Similar to the full basis it has a link to the deviation $\Delta w$.

```{math}
:label: eq-polar-aberration
\Delta w=\sum_{nm}\frac{1}{n+1}\left[b\,C_{nm}\,\omega^a\bar\omega^{b-1}+a\,\bar C_{nm}\,\omega^b\bar\omega^{a-1}\right]
```

Where $a=\frac{n+1-m}{2}$ and $b=\frac{n+1+m}{2}$. A visual representation of the aberrations within this basis can be seen in [](#fig-polar-aberr).

```{figure} ./figures/polarfolds.png
:label: fig-polar-aberr
:width: 50%

Figure illustrating the effect of each polar coefficient on the ray [@elementalmicroscopy_EM000005]
```