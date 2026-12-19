# Formula Sheet

[Contents](../README.md) · Notebook pp. 1–15 · [Practice problems](practice.md)

Use SI units and peak phasors with $e^{j\omega t}$. The links lead to derivations. Each section states the assumptions that matter for choosing a formula.

## 1 · [Fields and interfaces](../notes/01-maxwell.md)

$$
\begin{aligned}
\nabla\cdot\mathbf D&=\rho_f,& \nabla\cdot\mathbf B&=0,\\
\nabla\times\mathbf E&=-\partial_t\mathbf B,&
\nabla\times\mathbf H&=\mathbf J_f+\partial_t\mathbf D,\\
\nabla\cdot\mathbf J_f&=-\partial_t\rho_f,&
\mathbf F&=q(\mathbf E+\mathbf v\times\mathbf B).
\end{aligned}
$$

For $\Delta\mathbf A=\mathbf A_2-\mathbf A_1$, take $\hat{\mathbf n}$ from 1 to 2.

$$
\begin{aligned}
\hat{\mathbf n}\cdot\Delta\mathbf D&=\rho_s,&
\hat{\mathbf n}\cdot\Delta\mathbf B&=0,\\
\hat{\mathbf n}\times\Delta\mathbf E&=\mathbf 0,&
\hat{\mathbf n}\times\Delta\mathbf H&=\mathbf K_f.
\end{aligned}
$$

## 2 · [Electrostatics](../notes/02-electrostatics.md) and [materials](../notes/03-materials.md)

For a point charge in an infinite homogeneous medium, $R$ is distance from the source. For Poisson’s equation below, $\varepsilon$ is constant.

$$
\mathbf E=\frac{q\hat{\mathbf R}}{4\pi\varepsilon R^2},\quad
\mathbf E=-\nabla V,\quad
V_b-V_a=-\int_a^b\mathbf E\cdot d\boldsymbol\ell,\quad
\nabla^2 V=-\frac{\rho_f}{\varepsilon}.
$$

| Quantity | Expression | Assumption |
| --- | --- | --- |
| Electric displacement | $\mathbf D=\varepsilon_0\mathbf E+\mathbf P=\varepsilon\mathbf E$ | Linear, isotropic dielectric |
| Current density | $\mathbf J_c=\sigma\mathbf E$ | Ohmic conduction |
| Charge relaxation | $\rho_f(t)=\rho_f(0)e^{-t/\tau_q}$, $\tau_q=\varepsilon/\sigma$ | Uniform medium |
| Drude conductivity | $\widetilde\sigma=Nq^2\tau_m/[m(1+j\omega\tau_m)]$ | Carrier collision time $\tau_m$ |
| Layered plates | $C/A=(\sum_i d_i/\varepsilon_i)^{-1}$ | Layers stacked along the field |
| Electric energy | $W_e=CV^2/2$, $w_e=\mathbf E\cdot\mathbf D/2$ | Linear, nondispersive medium |

## 3 · [Magnetostatics and induction](../notes/04-magnetostatics.md)

$$
\oint_C\mathbf H\cdot d\boldsymbol\ell=I_{\mathrm{enc}}\quad\text{(steady)},\qquad
\Phi=\int_S\mathbf B\cdot d\mathbf a,\qquad
\mathcal E=-\frac{d(N\Phi)}{dt}.
$$

| System | Result |
| --- | --- |
| Infinite wire | $H_\phi=I/(2\pi r)$ |
| Long solenoid | $H=nI$, $n=N/\ell$, $L=\mu N^2 A/\ell$ |
| Linear inductor | $L=N\Phi/I$, $v_L=L\,dI/dt$, $W_m=LI^2/2$ |
| Uniform ideal-conductor line | $C'=\varepsilon g$, $L'=\mu/g$, $G'=\sigma g$ |
| Geometry factor | $g=w/d$ for wide plates, $g=2\pi/\ln(b/a)$ for coax |

## 4 · [Waves](../notes/05-plane-waves.md), [loss](../notes/06-loss-polarization.md) and [interfaces](../notes/07-reflection.md)

For a single forward wave, $\widetilde{\mathbf E}\propto e^{-\gamma z}$ and $\widetilde{\mathbf H}=\hat{\mathbf s}\times\widetilde{\mathbf E}/\eta$.

$$
\gamma=\alpha+j\beta=\sqrt{j\omega\mu(\sigma+j\omega\varepsilon)},\qquad
\eta=\sqrt{\frac{j\omega\mu}{\sigma+j\omega\varepsilon}}.
$$

| Regime | Expression |
| --- | --- |
| General propagation | $\lambda=2\pi/\beta$, $v_p=\omega/\beta$, $\delta_s=1/\alpha$ for $\alpha>0$ |
| Lossless | $v_p=1/\sqrt{\mu\varepsilon}$, $\eta=\sqrt{\mu/\varepsilon}$ |
| Low loss, $\sigma\ll\omega\varepsilon$ | $\alpha\approx(\sigma/2)\sqrt{\mu/\varepsilon}$ |
| Good conductor, $\sigma\gg\omega\varepsilon$ | $\alpha\approx\beta\approx\sqrt{\omega\mu\sigma/2}$ |
| Power density | $\mathbf S=\mathbf E\times\mathbf H$, $\langle\mathbf S\rangle=\frac12\operatorname{Re}(\widetilde{\mathbf E}\times\widetilde{\mathbf H}^*)$ |

At normal incidence between lossless media with no sheet source,

$$
\Gamma_E=\frac{\eta_2-\eta_1}{\eta_2+\eta_1},\quad
\tau_E=1+\Gamma_E,\quad \Gamma_H=-\Gamma_E,\quad
R=|\Gamma_E|^2,\quad T=\frac{\eta_1}{\eta_2}|\tau_E|^2=1-R.
$$

## 5 · [Steps](../notes/08-transients.md) and [junctions](../notes/09-junctions.md)

For a lossless line with resistive endpoints,

$$
Z_0=\sqrt{L'/C'},\quad v_p=1/\sqrt{L'C'},\quad T=\ell/v_p,\quad
A_0=V_s\frac{Z_0}{R_g+Z_0}.
$$

At a boundary seen from a line of impedance $Z_0$, $\Gamma=(Z_{\mathrm{seen}}-Z_0)/(Z_{\mathrm{seen}}+Z_0)$. The voltage step at the incident-side node is $(1+\Gamma)A$ for incoming step $A$.

| Wave after $n$ round trips | Arrival at probe $z$ | Voltage increment |
| --- | --- | --- |
| Forward | $2nT+z/v_p$ | $A_0(\Gamma_g\Gamma_L)^n$ |
| Backward | $(2n+2)T-z/v_p$ | $\Gamma_L A_0(\Gamma_g\Gamma_L)^n$ |

## 6 · [Steady state](../notes/10-standing-waves.md) and [matching](../notes/11-matching.md)

Take $d$ from the load toward the source on a lossless line, $Z_0>0$ real.

$$
\Gamma_L=\frac{Z_L-Z_0}{Z_L+Z_0},\quad
\Gamma(d)=\Gamma_L e^{-j2\beta d},\quad
Z(d)=Z_0\frac{1+\Gamma(d)}{1-\Gamma(d)} .
$$

$$
\mathrm{VSWR}=\frac{1+|\Gamma_L|}{1-|\Gamma_L|},\qquad
P_L=\frac{|V^+|^2}{2Z_0}(1-|\Gamma_L|^2).
$$

| Case | Shortcut |
| --- | --- |
| Short / open | $Z_{\mathrm{short}}=jZ_0\tan(\beta d)$, $Z_{\mathrm{open}}=-jZ_0\cot(\beta d)$ |
| Half / quarter wave | $Z(\lambda/2)=Z_L$, $Z(\lambda/4)=Z_0^2/Z_L$ |
| Real load transformer | $Z_t=\sqrt{Z_0R_L}$, length $\lambda_t/4$ |
| Shunt stub with same $Z_0$ | Find $y=1+jb$, add $y_s=-jb$. Short gives $-j\cot(\beta_s\ell_s)$, open gives $j\tan(\beta_s\ell_s)$. |

**Unit check.** $\mathbf J$ is in A/m², $\mathbf K$ in A/m, $\mathbf S$ in W/m² and $P$ in W. A material impedance and a line impedance both have units of ohms but refer to different field or circuit ratios.

---

[← Quarter-Wave and Single-Stub Matching](../notes/11-matching.md) · [Contents](../README.md) · [Practice Problems and Solutions →](practice.md)
