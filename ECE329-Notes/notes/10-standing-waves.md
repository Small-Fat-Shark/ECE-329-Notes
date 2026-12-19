# 10 · Input Impedance, Standing Waves and Power

[Contents](../README.md) · Notebook pp. 13–15 · [Formula sheet](../review/formulas.md)

In the transient problem, $z$ increases from the source to the load. For sinusoidal steady state, it is convenient to start at the **load** and move toward the source. Define $d=\ell-z$. Thus $d=0$ at the load and $d=\ell$ at the input. Positive current still points toward the load.

## From a load to an input impedance

Assume a lossless line with real $Z_0>0$. Write $V^+$ and $V^-$ for the forward and reflected **peak voltage phasors at the load**. Since $\widetilde V_L=Z_L\widetilde I_L$,

$$
\Gamma_L=\frac{V^-}{V^+}=\frac{Z_L-Z_0}{Z_L+Z_0},\qquad
Z_L=R_L+jX_L .
$$

Moving a distance $d$ toward the source changes the phases in opposite directions.

$$
\begin{aligned}
\widetilde V(d)&=V^+e^{j\beta d}+V^-e^{-j\beta d},\\
\widetilde I(d)&=\frac{V^+}{Z_0}e^{j\beta d}-\frac{V^-}{Z_0}e^{-j\beta d}.
\end{aligned}
$$

The **local reflection coefficient** is the ratio of the second voltage term to the first. The phase changes twice as fast as the phase of one traveling wave.

$$
\boxed{\Gamma(d)=\Gamma_L e^{-j2\beta d}},\qquad
Z(d)=\frac{\widetilde V(d)}{\widetilde I(d)}
=Z_0\frac{1+\Gamma(d)}{1-\Gamma(d)} .
$$

Equivalently, insert $\Gamma_L$ and group the sines and cosines.

$$
\boxed{Z(d)=Z_0\frac{Z_L+jZ_0\tan(\beta d)}
{Z_0+jZ_L\tan(\beta d)}}.
$$

The input impedance is $Z_{\mathrm{in}}=Z(\ell)$. Near a tangent pole, use the reflection-coefficient form or take a limit. Normalizing gives $z_n(d)=Z(d)/Z_0$ and $\Gamma(d)=(z_n-1)/(z_n+1)$.

## Short and open circuits

For a short, $\Gamma_L=-1$. The two voltages cancel at $d=0$, while the currents add.

$$
\widetilde V(d)=2jV^+\sin(\beta d),\qquad
\widetilde I(d)=\frac{2V^+}{Z_0}\cos(\beta d),\qquad
Z_{\mathrm{short}}=jZ_0\tan(\beta d).
$$

For real $V^+$ the time-domain voltage is $-2V^+\sin(\beta d)\sin(\omega t)$ and the current is $(2V^+/Z_0)\cos(\beta d)\cos(\omega t)$. Their average product is zero.

For an open, $\Gamma_L=+1$, so the roles of the voltage and current envelopes reverse.

$$
\widetilde V(d)=2V^+\cos(\beta d),\qquad
\widetilde I(d)=\frac{2jV^+}{Z_0}\sin(\beta d),\qquad
Z_{\mathrm{open}}=-jZ_0\cot(\beta d).
$$

![Normalized voltage and current envelopes on a short-circuited lossless line](../figures/standing.svg)

| Load | At $d=0$ | At $d=\lambda/4$ | At $d=\lambda/2$ |
| --- | --- | --- | --- |
| Short | Short | Open | Short |
| Open | Open | Short | Open |
| Matched | $Z_0$ | $Z_0$ | $Z_0$ |
| Finite nonzero $Z_L$ | $Z_L$ | $Z_0^2/Z_L$ | $Z_L$ |

A half-wave line repeats the load impedance. Both voltage and current acquire a minus sign, leaving their ratio unchanged. A quarter-wave line inverts the normalized impedance. [Chapter 11](11-matching.md) uses this property to design a matching section.

## Standing-wave ratio

Put $\Gamma_L=\rho e^{j\phi}$ with $0\le\rho\le1$ for a passive load. Factoring the incident wave out of the total voltage gives

$$
|\widetilde V(d)|=|V^+|\sqrt{1+\rho^2+2\rho\cos(\phi-2\beta d)}.
$$

Maxima occur when $\phi-2\beta d=2m\pi$ and minima when $\phi-2\beta d=(2m+1)\pi$, for integer $m$ and nonzero reflection. The envelope repeats every $\lambda/2$.

$$
\mathrm{VSWR}=\frac{V_{\max}}{V_{\min}}=\frac{1+\rho}{1-\rho},\qquad
\rho=\frac{\mathrm{VSWR}-1}{\mathrm{VSWR}+1}.
$$

A matched line has VSWR 1. A fully reflecting load has infinite VSWR. The ratio alone determines the magnitude of the reflection coefficient. Locating a maximum or minimum relative to the load supplies phase information.

## Average power

Insert the two phasors into $\tfrac12\operatorname{Re}\{\widetilde V\widetilde I^*\}$. The cross terms are purely imaginary, leaving a difference of two real traveling-wave powers.

$$
P_L=P(d)=\frac{|V^+|^2-|V^-|^2}{2Z_0}
=\frac{|V^+|^2}{2Z_0}(1-|\Gamma_L|^2).
$$

On a lossless line this net power is the same at every $d$, even though voltage and current magnitudes vary.

**Additional example.** A 50 Ω line with a 100 Ω load has $\Gamma_L=1/3$, VSWR 2 and reflected power fraction $1/9$. For $|V^+|=10$ V peak, the incident power is 1 W and the load receives $8/9$ W. A quarter wavelength away, $Z=25\,\Omega$. The sign of the local reflection coefficient has flipped, while its magnitude is unchanged.

---

[← Cascaded Lines and Junctions](09-junctions.md) · [Contents](../README.md) · [Quarter-Wave and Single-Stub Matching →](11-matching.md)
