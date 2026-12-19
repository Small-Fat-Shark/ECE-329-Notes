# 05 · Plane Waves and Energy Flow

[Contents](../README.md) · Notebook pp. 7–9 · [Formula sheet](../review/formulas.md)

Two independent checks reveal the direction of a wave. Follow a fixed point on the waveform to see which way it moves. Then calculate $\mathbf E\times\mathbf H$ to see which way energy flows.

## Deriving the wave equation

Consider a uniform, linear, source-free, lossless and nondispersive medium. Here $\rho_f=0$, $\mathbf J_f=\mathbf 0$, and $\varepsilon,\mu$ are real constants. Take the curl of Faraday’s law.

$$
\nabla\times(\nabla\times\mathbf E)
=-\mu\partial_t(\nabla\times\mathbf H)
=-\mu\varepsilon\partial_t^2\mathbf E .
$$

Use $\nabla\times(\nabla\times\mathbf E)=\nabla(\nabla\cdot\mathbf E)-\nabla^2\mathbf E$ and $\nabla\cdot\mathbf E=0$ to get

$$
\boxed{\nabla^2\mathbf E=\mu\varepsilon\partial_t^2\mathbf E},\qquad
\nabla^2\mathbf H=\mu\varepsilon\partial_t^2\mathbf H.
$$

For $\mathbf E=\hat{\mathbf x}E_x(z,t)$, the first equation reduces to $\partial_z^2 E_x=\mu\varepsilon\partial_t^2 E_x$. The solution is the sum of two traveling waveforms.

$$
E_x(z,t)=f(t-z/v_p)+g(t+z/v_p),\qquad
v_p=\frac{1}{\sqrt{\mu\varepsilon}} .
$$

## Signs, speed and impedance

Hold $t-z/v_p=t_0$ fixed. The point moves as $z=v_p(t-t_0)$, so the first term travels along $+z$. The second travels along $-z$. In a single transverse electromagnetic (TEM) plane wave, $\mathbf E,\mathbf H,\hat{\mathbf s}$ are mutually perpendicular.

$$
\eta=\sqrt{\frac{\mu}{\varepsilon}},\qquad
\mathbf H=\frac{1}{\eta}\hat{\mathbf s}\times\mathbf E.
$$

| Direction | $E_x(z,t)$ | $H_y(z,t)$ | Spatial phasor factor |
| --- | --- | --- | --- |
| $+\hat{\mathbf z}$ | $f(t-z/v_p)$ | $+f(t-z/v_p)/\eta$ | $e^{-j\beta z}$ |
| $-\hat{\mathbf z}$ | $g(t+z/v_p)$ | $-g(t+z/v_p)/\eta$ | $e^{+j\beta z}$ |

In vacuum, $c\simeq3.00\times10^8\,\mathrm{m/s}$ and $\eta_0\simeq120\pi\,\Omega\simeq377\,\Omega$. With $\mathbf E(z,t)=\operatorname{Re}\{\widetilde{\mathbf E}(z)e^{j\omega t}\}$ and frequency $f$,

$$
\beta=\omega\sqrt{\mu\varepsilon}=\frac{2\pi}{\lambda},\qquad
v_p=\frac{\omega}{\beta}=\lambda f .
$$

## Notebook example · Two samples of a trapezoidal pulse

Page 8 sketches the field at $z=0$. The pulse travels toward $-z$ at $v_p=100\,\mathrm{m/s}$. Write the sketch as a function, with $u$ in seconds and field in V/m.

$$
F(u)=\begin{cases}
0,&u<0,\\
u,&0\le u<1,\\
1,&1\le u<2,\\
(4-u)/2,&2\le u\le4,\\
0,&u>4 .
\end{cases}
\qquad E_x(z,t)=F(t+z/v_p).
$$

![The samples at 0.4 seconds and 3.2 seconds have equal field values on opposite slopes of the trapezoid.](../figures/pulse.svg)

- At $z=300\,\mathrm m,\ t=0.2\,\mathrm s$, the argument is $0.2+3=3.2$. The falling edge gives $E_x=0.4\,\mathrm{V/m}$.
- At $z=-300\,\mathrm m,\ t=3.4\,\mathrm s$, the argument is $3.4-3=0.4$. The rising edge gives $E_x=0.4\,\mathrm{V/m}$.

The samples agree in value but have slopes of $-0.5$ and $+1$, respectively. To track a pulse, follow the same feature of the waveform at both positions.

## Poynting’s theorem

The instantaneous energy flux density is $\mathbf S=\mathbf E\times\mathbf H$ in W/m². Start with

$$
\nabla\cdot(\mathbf E\times\mathbf H)=
\mathbf H\cdot(\nabla\times\mathbf E)-\mathbf E\cdot(\nabla\times\mathbf H).
$$

Substitute the two curl equations. For a linear nondispersive medium with time-independent parameters,

$$
\boxed{\nabla\cdot\mathbf S+
\partial_t\left(\frac{\varepsilon E^2}{2}+\frac{\mu H^2}{2}\right)
+\mathbf J_f\cdot\mathbf E=0}.
$$

The terms represent outward power flow per volume, the rate of change of stored energy density and work done on free currents per volume. For an ohmic current, the last term is $\sigma E^2\ge0$, the Joule heating rate.

For sinusoidal steady state with **peak phasors**,

$$
\langle\mathbf S\rangle=\frac12\operatorname{Re}
\{\widetilde{\mathbf E}\times\widetilde{\mathbf H}^{*}\}.
$$

The conjugate preserves the phase difference. The factor $1/2$ comes from averaging $\cos^2$ over a period. Omit it when both phasors are RMS values.

## Notebook example · Radiation from a current sheet

At $z=0$, an imposed infinite sheet current $\mathbf K=K(t)\hat{\mathbf x}$ radiates into identical lossless media on both sides, with no incoming waves. Choose the normal along $+z$. Tangential $\mathbf E$ is continuous and the two magnetic fields have opposite directions. Enforcing $\hat{\mathbf z}\times(\mathbf H_2-\mathbf H_1)=\mathbf K$ gives

$$
\begin{aligned}
\mathbf E(z,t)&=-\hat{\mathbf x}\frac{\eta}{2}K(t-|z|/v_p),\\
\mathbf H(z,t)&=-\hat{\mathbf y}\frac{\operatorname{sgn}(z)}{2}K(t-|z|/v_p),\quad z\ne0 .
\end{aligned}
$$

For $K(t)=K_0\cos\omega t$, the average outward power per area on **each** side is $\eta K_0^2/8$. Page 9 uses $K_0=2\,\mathrm{A/m}$. With $\eta$ in ohms, the numerical flux is $\eta/2$ W/m² per side. At the sheet, $\langle\mathbf K\cdot\mathbf E\rangle=-\eta K_0^2/4$. The source supplies exactly the sum of both outgoing fluxes.

---

[← Magnetic Fields, Flux and Inductance](04-magnetostatics.md) · [Contents](../README.md) · [Lossy Media and Polarization →](06-loss-polarization.md)
