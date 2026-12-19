# 11 · Quarter-Wave and Single-Stub Matching

[Contents](../README.md) · Notebook pp. 14–15 · [Formula sheet](../review/formulas.md)

The goal is for the feed line to see $Z_{\mathrm{in}}=Z_0$ at the design frequency. This makes $\Gamma_{\mathrm{in}}=0$ and VSWR 1 on the feed line. Standing waves may still exist between the matching network and the load.

## Choose a matching method

| Given | Convenient method | Quantity to control |
| --- | --- | --- |
| Positive real load $R_L$ | Quarter-wave transformer | Characteristic impedance of the inserted section |
| Complex load with positive resistance | Move to a real-impedance point, then transform | Position and transformer impedance |
| Complex load and a shunt branch | Single-stub matching | Position and stub length |

![Quarter-wave transformer between a feed and a resistive load, and a single shunt stub placed a distance d from a complex load](../figures/matching.svg)

## Quarter-wave transformer

Take an inserted lossless section of characteristic impedance $Z_t$ and length $\lambda_t/4$, where $\lambda_t$ is the wavelength **in that section**. From [the quarter-wave identity](10-standing-waves.md),

$$
Z_{\mathrm{in}}=\frac{Z_t^2}{R_L}=Z_0
\quad\Longrightarrow\quad
\boxed{Z_t=\sqrt{Z_0R_L}} .
$$

**Additional example.** To match 100 Ω to 50 Ω, choose $Z_t=\sqrt{5000}\,\Omega\approx70.71\,\Omega$. If the section has $v_p=2.0\times10^8\,\mathrm{m/s}$ at 100 MHz, then $\lambda_t=2\,\mathrm m$ and the physical length is 0.50 m. Substitution gives $70.71^2/100\approx50\,\Omega$.

For a complex load, a real $Z_t$ cannot make $Z_t^2/Z_L$ real by itself. First move along a lossless line until $\Gamma(d)$ is real, which makes $Z(d)$ real for a finite, passive load with positive resistance. Use that resistance in place of $R_L$.

## Shunt single-stub matching

Parallel branches add in **admittance**. Define $Y_0=1/Z_0$, $y=Y/Y_0$ and $y_L=Z_0/Z_L$. Measure $d$ from the load toward the source. The main line transforms the load to

$$
y(d)=\frac{y_L+j\tan(\beta d)}{1+jy_L\tan(\beta d)}.
$$

1. Find a position $d$ with $\operatorname{Re}y(d)=1$. Write the result as $1+jb$.
2. Connect a lossless shunt stub with normalized input admittance $y_s=-jb$.
3. Check $y_{\mathrm{total}}=1$ and thus $Z_{\mathrm{in}}=Z_0$.

For a stub of the same characteristic impedance as the main line, electrical length $\beta_s\ell_s$ and its own wavelength $\lambda_s$,

$$
y_{\mathrm{short}}=-j\cot(\beta_s\ell_s),\qquad
y_{\mathrm{open}}=j\tan(\beta_s\ell_s).
$$

These are the reciprocals of the normalized impedances in Chapter 10. If the stub uses a different impedance $Z_s$, multiply both expressions by $Z_0/Z_s$ when normalizing to the main line. Equivalent lengths repeat every $\lambda_s/2$.

## Worked extension of the page 15 sketch

Match $Z_L=50+j50\,\Omega$ to $Z_0=50\,\Omega$. Use the same wave speed and impedance for the main line and stub.

**Normalize.** $z_L=1+j$ and $y_L=1/(1+j)=(1-j)/2$.

**Choose the position.** At $d=\lambda/4$, normalized impedance is inverted, so the normalized admittance is $y(d)=z_L=1+j$. The real part is already 1.

**Cancel the imaginary part.** A short-circuited stub with $\ell_s=\lambda/8$ has electrical length $\pi/4$ and contributes $-j\cot(\pi/4)=-j$.

$$
y_{\mathrm{total}}=(1+j)-j=1,\qquad
Z_{\mathrm{in}}=50\,\Omega,\qquad \Gamma_{\mathrm{in}}=0.
$$

**Alternative solution.** For finite $t=\tan(\beta d)$, the conductance condition is

$$
\operatorname{Re} y(d)=\frac{(1+t^2)/2}{1+t+t^2/2}=1
\quad\Longrightarrow\quad t=-\frac12.
$$

Taking $0\le d<\lambda/2$ gives $d=(\pi-\arctan(1/2))\lambda/(2\pi)\approx0.4262\lambda$. Now $y(d)=1-j$, and an open $\lambda/8$ stub adds $+j$. The first solution at $\lambda/4$ is easy to miss if you search only finite values of $\tan(\beta d)$.

## Final checks

- Label the reference plane. Zero reflection at the network input can coexist with nonzero reflection at the original load.
- Use the wavelength of each line section at the design frequency. A fixed physical length changes electrical length as frequency changes.
- A lossless reactive stub contributes only susceptance. It cannot correct an incorrect real part at the chosen connection point.

---

[← Input Impedance, Standing Waves and Power](10-standing-waves.md) · [Contents](../README.md) · [Formula Sheet →](../review/formulas.md)
