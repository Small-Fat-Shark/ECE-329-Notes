# 03 · Conduction, Polarization and Capacitance

[Contents](../README.md) · Notebook pp. 3–5, 7 · [Formula sheet](../review/formulas.md)

A material can store electric energy and carry current at the same time. Permittivity $\varepsilon$ (F/m) and conductivity $\sigma$ (S/m) describe these two responses.

## Free charge and bound charge

The polarization $\mathbf P$ is electric dipole moment per unit volume. In a linear isotropic dielectric,

$$
\mathbf D=\varepsilon_0\mathbf E+\mathbf P,\quad
\mathbf P=\varepsilon_0\chi_e\mathbf E,\quad
\varepsilon=\varepsilon_0(1+\chi_e)=\varepsilon_0\varepsilon_r.
$$

- Free charge determines $\nabla\cdot\mathbf D=\rho_f$.
- Ohm’s law gives conduction current density $\mathbf J_c=\sigma\mathbf E$ in A/m².
- A perfect insulator has $\sigma=0$ and can still support displacement current $\partial_t\mathbf D$.
- Inside a perfect electric conductor (PEC), $\mathbf E=0$. A conductor in electrostatic equilibrium is equipotential, and the external field is normal to its surface.

## Continuity and charge relaxation

The net outward current through a fixed surface equals the rate at which the enclosed free charge decreases.

$$
\iint_{\partial V}\mathbf J_f\cdot d\mathbf a
=-\frac{d}{dt}\iiint_V\rho_f\,dV,\qquad
\nabla\cdot\mathbf J_f=-\partial_t\rho_f.
$$

For constant $\sigma,\varepsilon$ with only ohmic current, use $\nabla\cdot\mathbf E=\rho_f/\varepsilon$ to obtain

$$
\partial_t\rho_f+\frac{\sigma}{\varepsilon}\rho_f=0,\qquad
\rho_f(t)=\rho_f(0)e^{-t/\tau_q},\qquad
\boxed{\tau_q=\frac{\varepsilon}{\sigma}}.
$$

After one $\tau_q$ the local free volume charge density has fallen to $1/e$ of its initial value. In an isolated conductor, charge can redistribute onto the surface while the total charge stays constant.

## Notebook example · A two-layer capacitor

The lower plate is grounded at $z=0$. The dielectric interface is at $z=1\,\mathrm m$ and the upper plate at $z=2\,\mathrm m$. The bottom layer has $\varepsilon_1=\varepsilon_0$ and the top layer $\varepsilon_2=2\varepsilon_0$. The plates carry free surface densities $+q_s$ on top and $-q_s$ below, with $q_s=\varepsilon_0(2\,\mathrm{V/m})$. Ignore fringing.

![Two dielectric layers with equal normal D. The potential rises to 2 V at the interface and 3 V at the top plate.](../figures/capacitor.svg)

**1. Determine the flux.** The field points down from the positive plate. No free charge sits at the dielectric interface, so $\mathbf D_1=\mathbf D_2=-q_s\hat{\mathbf z}$.

**2. Divide by each permittivity.** The fields are $\mathbf E_1=-2\hat{\mathbf z}\,\mathrm{V/m}$ and $\mathbf E_2=-\hat{\mathbf z}\,\mathrm{V/m}$. The upper layer has the weaker field and the smaller voltage drop.

**3. Integrate one layer at a time.** With $z$ measured in meters and $V$ in volts,

$$
V(z)=-\int_0^z E_z(z')\,dz'=
\begin{cases}
2z,&0\le z\le1,\\
2+(z-1),&1\le z\le2 .
\end{cases}
$$

Thus $V(1)=2\,\mathrm V$ and $\boxed{V(2)=3\,\mathrm V}$. The potential is continuous even though its slope changes from 2 to 1.

**4. Check with series capacitances.** Both layers carry the same flux, and their voltage drops add. For thicknesses $d_i$ and common area $A$,

$$
\frac{1}{C}=\frac{d_1}{\varepsilon_1 A}+\frac{d_2}{\varepsilon_2 A},
\qquad
\frac{C}{A}=\frac{q_s}{3\,\mathrm V}
=\frac{2\varepsilon_0}{3\,\mathrm m}
\approx5.90\,\mathrm{pF/m^2}.
$$

The value on page 4 is **capacitance per area**. Multiply it by $A$ for total capacitance. Layers placed side by side across the same voltage would instead add in parallel.

## Energy stored in the field

For a fixed, linear capacitor, $C=Q/V$ and $I=C\,dV/dt$. Charging from zero gives

$$
W_e=\int_0^Q \frac{q}{C}\,dq=\frac12 CV^2,\qquad
w_e=\frac12\mathbf E\cdot\mathbf D.
$$

$W_e$ is energy in joules, while $w_e$ is energy per volume in J/m³. In the example, both layers have the same $D$, so the energy density in the lower layer is twice that in the upper one.

## Conductivity from carrier motion

The Lorentz–Drude model on page 5 describes momentum loss with a mean collision time $\tau_m$. Let $N$ be the carrier number density, $m$ the mass and $q$ the signed charge.

$$
m\frac{d\mathbf v}{dt}=q\mathbf E-\frac{m}{\tau_m}\mathbf v,\qquad
\mathbf J_c=Nq\mathbf v.
$$

At DC steady state, set $d\mathbf v/dt=0$. For a sinusoid with time convention $e^{j\omega t}$, replace differentiation by $j\omega$.

$$
\begin{aligned}
\sigma_{\mathrm{DC}}&=\frac{Nq^2\tau_m}{m},\\
\widetilde\sigma(\omega)&=\frac{Nq^2}{m(1/\tau_m+j\omega)}
=\frac{\sigma_{\mathrm{DC}}}{1+j\omega\tau_m}.
\end{aligned}
$$

For electrons, both drift relative to the field and conventional current relative to drift reverse direction. This accounts for $q^2$. Keep the two time constants separate. The microscopic $\tau_m$ describes momentum relaxation, while $\tau_q$ describes the decay of bulk free charge.

---

[← Electrostatics and Electric Potential](02-electrostatics.md) · [Contents](../README.md) · [Magnetic Fields, Flux and Inductance →](04-magnetostatics.md)
