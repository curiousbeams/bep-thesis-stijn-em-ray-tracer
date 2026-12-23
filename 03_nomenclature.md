---
title: Nomenclature
label: nomenclature
site:
  hide_outline: true
---

Symbols are listed per category. Some letters are reused in different chapters (e.g. $p$, $k$, $n$, $m$, $h$); the context given in the description indicates which meaning applies. Units are given where a symbol has a dimension; "–" denotes a dimensionless quantity.

::::{tab-set}

:::{tab-item} Ray coordinates and variables

| Symbol | Description | Unit |
|:--|:--|:--|
| $z$ | Position along the optical axis | $\mathrm{m}$ |
| $x,\ y$ | Transverse ray position relative to the optical axis | $\mathrm{m}$ |
| $x',\ y'$ | Ray slopes, $x'=\mathrm{d}x/\mathrm{d}z$ and $y'=\mathrm{d}y/\mathrm{d}z$ | – |
| $r$ | Radial distance from the optical axis, $r=\sqrt{x^2+y^2}$ | $\mathrm{m}$ |
| $\theta$ | Rotation angle around the optical axis (Larmor or misalignment rotation); polar angle in the multipole expansion | $\mathrm{rad}$ |
| $\delta$ | Relative energy deviation of a ray (chromatic parameter) | – |
| $\mathbf{r}$ | Linear ray vector $[x,x',y,y']^{\top}$; position vector $[x,y]$ (Verlet scheme) | – |
| $\mathbf{q}$ | State vector $[x,x',y,y']$ used by the Runge–Kutta solver | – |
| $w$ | Complex ray position, $w=x+iy$ | $\mathrm{m}$ |
| $\omega$ | Complex ray slope, $\omega=x'+iy'$ | – |
| $\overline{w},\ \overline{\omega}$ | Complex conjugate of $w$ and $\omega$ | $\mathrm{m}$, – |
| $w_{\mathrm{in}},\ \omega_{\mathrm{in}}$ | Complex position and slope of the reference (input) rays | $\mathrm{m}$, – |
| $w_{\mathrm{out}}$ | Complex position of the output rays at the evaluation plane | $\mathrm{m}$ |
| $\Delta w$ | Aberration displacement, $\Delta w=\Delta x+i\Delta y$ | $\mathrm{m}$ |
| $u$ | Squared radius, $u=x^2+y^2$, used in the Laplace expansion | $\mathrm{m^2}$ |
| `weight`/`alive` | Per-ray transmission weight, which only apertures may lower | – |
:::

:::{tab-item} Optical components

| Symbol | Description | Unit |
|:--|:--|:--|
| $M$ | Linear transfer matrix of a component ($M_{\mathrm{thin\ lens}}$, $M_{\mathrm{free\ space}}$, $M_{\mathrm{rotation}}$, $M_{\mathrm{quadrupole}}$, $M_{\mathrm{system}}$) | – |
| $f$ | Focal length of the ideal thin lens | $\mathrm{m}$ |
| $p$ | Optical power, $p\equiv 1/f$ (also the multipole strength); also used for momentum in the equations of motion and for the B-spline order | $\mathrm{m^{-1}}$ |
| $d$ | Free-space propagation distance | $\mathrm{m}$ |
| $k$ | Complex kick of the ray slope, $k=\Delta x'+i\Delta y'$ | – |
| $n$ | Fold number of a multipole ($n=2$ quadrupole, $n=3$ hexapole, $n=4$ octupole) | – |
| $R_{\mathrm{inner}},\ R_{\mathrm{outer}}$ | Inner and outer radius of the soft aperture edge | $\mathrm{m}$ |
| $w_{\mathrm{edge}}$ | Edge width of a soft aperture | $\mathrm{m}$ |
| $t$ | Normalised radial variable of the soft aperture, clamped between 0 and 1 | – |
| $f(t)$ | Smoothstep function $f(t)=t^2(3-2t)$ | – |
:::

:::{tab-item} Physical constants and electron dynamics

| Symbol | Description | Unit |
|:--|:--|:--|
| $e$ | Elementary charge (magnitude of the electron charge, $q=-e$) | $\mathrm{C}$ |
| $m,\ m_e$ | Electron rest mass | $\mathrm{kg}$ |
| $c$ | Speed of light in vacuum | $\mathrm{m\,s^{-1}}$ |
| $\epsilon,\ \mu$ | Permittivity and permeability of the medium | $\mathrm{F\,m^{-1}}$, $\mathrm{H\,m^{-1}}$ |
| $\gamma$ | Relativistic Lorentz factor, $\gamma=1+e\Phi/mc^2$ | – |
| $\mathbf{p},\ p_z$ | Electron momentum and its component along the optical axis | $\mathrm{kg\,m\,s^{-1}}$ |
| $\mathbf{v},\ v_z$ | Electron velocity and its component along the optical axis | $\mathrm{m\,s^{-1}}$ |
| $E$ | Total relativistic energy, $E=\gamma mc^2$ | $\mathrm{J}$ |
| $\mathbf{F}$ | Lorentz force on the electron | $\mathrm{N}$ |
| $\eta$ | Constant $\eta=\sqrt{e/2m_e}$ | $\mathrm{C^{1/2}\,kg^{-1/2}}$ |
| $s$ | Magnetic coupling $s=e/p=\sqrt{e/(2m\hat{\Phi})}$ in the equations of motion | $\mathrm{T^{-1}\,m^{-1}}$ |
| $w$ (equations of motion) | Geometric factor $\sqrt{1+x'^2+y'^2}$ | – |
:::

:::{tab-item} Fields and potentials

| Symbol | Description | Unit |
|:--|:--|:--|
| $\mathbf{E}$ | Electric field, $\mathbf{E}=-\nabla\Phi_e$ | $\mathrm{V\,m^{-1}}$ |
| $\mathbf{B}$ | Magnetic flux density, $\mathbf{B}=-\nabla\Phi_b$ | $\mathrm{T}$ |
| $E_x,\,E_y,\,E_z$ | Cartesian components of $\mathbf{E}$ | $\mathrm{V\,m^{-1}}$ |
| $B_x,\,B_y,\,B_z$ | Cartesian components of $\mathbf{B}$; $B_z(z)$ is the on-axis profile | $\mathrm{T}$ |
| $B_r$ | Radial component of $\mathbf{B}$ | $\mathrm{T}$ |
| $\Phi,\ \Phi_e$ | Electrostatic potential (relative to zero kinetic energy) | $\mathrm{V}$ |
| $\Phi_b$ | Magnetic scalar potential | $\mathrm{T\,m}$ |
| $\Phi_0$ | Accelerating (cathode) potential of the electron beam; the Schiske lens reference voltage | $\mathrm{V}$ |
| $\Phi_{\mathrm{field}}$ | Lens potential, which tends to zero far from the lens | $\mathrm{V}$ |
| $\hat{\Phi}$ | Relativistically corrected potential, $\hat{\Phi}=\Phi\,(1+e\Phi/2mc^2)$ | $\mathrm{V}$ |
| $\Phi_i(z)$ | $i$-th radial expansion coefficient of the axial potential | $\mathrm{V\,m^{-i}}$ |
| $\Phi^{(2k)}$ | $2k$-th derivative of the on-axis profile with respect to $z$ | – |
| $\tilde{\Phi}_m$ | Complex multipole amplitude of angular order $m$, $\tilde{\Phi}_m=a_m-ib_m$ ($a_m$ normal, $b_m$ skew component) | – |
| $\rho$ | Charge density | $\mathrm{C\,m^{-3}}$ |
| $\mathbf{J}$ | Current density | $\mathrm{A\,m^{-2}}$ |
| $k_x,\,k_y,\,k_z$ | Spatial frequencies in the Fourier solution for $\Phi_e$ | $\mathrm{m^{-1}}$ |
| $\tilde{\phi},\ \tilde{\rho}$ | Fourier transforms of the potential and the charge density | – |
:::

:::{tab-item} Field expansions, lens models and the Rose corrector

| Symbol | Description | Unit |
|:--|:--|:--|
| $N$ | Order of the non-paraxial (Laplace) truncation; for the B-spline, the number of data points | – |
| $m$ | Angular order (fold) of a multipole field or aberration | – |
| $k$ | Index of the radial Laplace expansion series (also the Schiske field strength, see below) | – |
| $P,\ P_z,\ Q$ | Number of terms in the multipole expansion series for the potential, the longitudinal component and the transverse component | – |
| $c_m,\ s_m$ | Cosine and sine multipole harmonics, $r^m\cos(m\theta)$ and $r^m\sin(m\theta)$ | $\mathrm{m}^{m}$ |
| $B_0$ | Peak on-axis field of the Glaser lens | $\mathrm{T}$ |
| $a$ | Half-width of the Glaser and Schiske axial profile | $\mathrm{m}$ |
| $k$ (Schiske) | Strength parameter of the Schiske lens, with $k^2$ the relative potential dip at the centre | – |
| $K$ | Design strength of the hexapole in the Rose corrector | $\mathrm{m^{-2}}$ |
| $K^{*}$ | Hexapole strength for which $C_{30}$ vanishes | $\mathrm{m^{-2}}$ |
| $L$ | Length of a field component or span; length of the field hexapole | $\mathrm{m}$ |
| $h$ | Step size of the integrator, $h=L/n$; in the Rose corrector, ratio between the position $w$ at H1 and the slope $\omega$ at the probe plane | $\mathrm{m}$ |
:::

:::{tab-item} Aberration analysis and fitting

| Symbol | Description | Unit |
|:--|:--|:--|
| $C_{\alpha\beta\gamma\delta}$ | Complex aberration coefficients of the full (monomial) basis, $\Delta w=\sum C_{\alpha\beta\gamma\delta}\,w^\alpha\overline{w}^\beta\omega^\gamma\overline{\omega}^\delta$ | varies |
| $\alpha,\beta,\gamma,\delta$ | Exponents of $w,\overline{w},\omega,\overline{\omega}$ in the full basis | – |
| $C_{nm}$ | Complex aberration coefficients of the polar (Krivanek) basis; $n$ is the radial and $m$ the polar order | varies |
| $a,\ b$ | Auxiliary indices in the polar basis, $a=(n+1-m)/2$ and $b=(n+1+m)/2$ | – |
| $C_{10}$ | Defocus | $\mathrm{m}$ |
| $C_{30},\ C_s$ | Third-order spherical aberration | $\mathrm{m}$ |
| $C_{50}$ | Fifth-order spherical aberration | $\mathrm{m}$ |
| $C_{23},\ A_2$ | Threefold (second-order) astigmatism | $\mathrm{m}$ |
| $\Delta C_{30}$ | Change in $C_{30}$ introduced by a hexapole pair, $\Delta C_{30}=-\tfrac{2}{3}K^2Lh^4$ | $\mathrm{m}$ |
| $\mathbf{c}$ | Real-valued coefficient tensor holding the real and imaginary parts of the fitted coefficients | varies |
| $W_i$ | Weight of ray $i$ in the weighted least-squares fit | – |
| $\mathbf{d}$ | Design (basis) row of the fit, evaluated at $(w_i,\omega_i)$ | varies |
| $r^2$ | Spot variance used as RMS spot-size measure, $r^2=\mathrm{Var}(x)+\mathrm{Var}(y)$ | $\mathrm{m^2}$ |
| $z_{\mathrm{probe}}$ | Position of the probe (least-RMS) plane | $\mathrm{m}$ |
| $\mathrm{ref}_i$ | Reference value ($w_{\mathrm{in}}$ or $\omega_{\mathrm{in}}$) of ray $i$ in the rotation fit | – |
| $M_0,\ M_1$ | Real coefficients of the rotation model; $c_0=e^{i\theta}M_0$ and $c_1=e^{i\theta}M_1$ | – |
:::

:::{tab-item} Numerical integration

| Symbol | Description | Unit |
|:--|:--|:--|
| $\mathbf{f}$ | Right-hand side of the equations of motion, $\mathrm{d}\mathbf{q}/\mathrm{d}z=\mathbf{f}(\mathbf{q},z)$ | – |
| $\mathbf{g}$ | Second derivative function of the Verlet scheme, $\mathrm{d}^2\mathbf{r}/\mathrm{d}z^2=\mathbf{g}(\mathbf{r},\mathbf{v},z)$ | – |
| $\mathbf{k}_1\ldots\mathbf{k}_4$ | Intermediate slopes of an RK4 step | – |
| $\mathbf{a}$ | Acceleration $[x'',y'']$ in the Verlet scheme | $\mathrm{m^{-1}}$ |
| $\mathbf{v}$ (Verlet) | Slope vector $[x',y']$ | – |
| $z_n$ | Axial position of the $n$-th integration step | $\mathrm{m}$ |
| $\Delta z$ | Requested integration step size | $\mathrm{m}$ |
| $n$ (solver) | Number of steps in a span, $n=\lceil L/\Delta z\rceil$ | – |
| $\mathcal{O}(\cdot)$ | Order of magnitude (error or computational complexity) | – |
| $\lceil\cdot\rceil,\ \lfloor\cdot\rfloor$ | Ceiling and floor function | – |
:::

:::{tab-item} B-spline fitting

| Symbol | Description | Unit |
|:--|:--|:--|
| $B_{i,k}(t)$ | B-spline basis function of order $k$ on knot $i$ | – |
| $t_i$ | $i$-th knot of the B-spline | – |
| $p$ (B-spline) | Polynomial order of the spline; continuity is $C^{p-1}$ | – |
| $y$ | Data values (output tensor) of the sampled function | varies |
| $B$ | B-spline design matrix built from the basis functions at the data points | – |
| $c$ (B-spline) | Spline coefficient tensor | varies |
| $\lambda$ | Smoothing strength of the penalised least-squares fit | – |
| $D$ | Finite-difference matrix acting on the spline coefficients | – |
| $P$ (B-spline) | Penalty matrix, $P=D^{\top}D$ | – |
| $C^{p-1}$ | Class of functions that are $p-1$ times continuously differentiable | – |
| $i$ | Imaginary unit | – |
:::

:::{tab-item} Operators and notation

| Symbol | Description | Unit |
|:--|:--|:--|
| $\nabla$ | Gradient operator | $\mathrm{m^{-1}}$ |
| $\nabla^2$ | Laplace operator | $\mathrm{m^{-2}}$ |
| $\partial_z,\ \partial_r$ | Partial derivative with respect to $z$ or $r$ | – |
| $'$ | Derivative with respect to $z$ (for field profiles and for ray slopes) | – |
| $\dot{\ }$ | Derivative with respect to time | – |
| $\mathrm{Re},\ \mathrm{Im}$ | Real and imaginary part | – |
| $\lvert\cdot\rvert,\ \lVert\cdot\rVert$ | Absolute value (modulus) and Euclidean norm | – |
| $\mathrm{Var}(\cdot)$ | Variance over the rays in a bundle | – |
| $\arctan 2$ | Two-argument arctangent | $\mathrm{rad}$ |
:::

:::{tab-item} Abbreviations

| Abbreviation | Meaning |
|:--|:--|
| AD | Automatic differentiation |
| Adam, AdamW | Adaptive moment estimation optimisers (AdamW with decoupled weight decay) |
| CUDA | Compute Unified Device Architecture (NVIDIA GPU computing platform) |
| FEM | Finite element method |
| GPU | Graphics processing unit |
| L-BFGS | Limited-memory Broyden–Fletcher–Goldfarb–Shanno optimiser |
| QR, SVD | QR and singular value decomposition, matrix factorisations for least squares |
| RK4 | Fourth-order Runge–Kutta method |
| RMS | Root mean square |
| SEM | Scanning electron microscope |
| SGD | Stochastic gradient descent |
| 3D | Three-dimensional |
| C, H1, H2, TL1, TL2, OL | Collimator, first and second hexapole, transfer lenses and objective lens of the Rose corrector |
:::

::::
