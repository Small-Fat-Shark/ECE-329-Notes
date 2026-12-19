# 07 · Reflection and Transmission at Normal Incidence

[Contents](../README.md) · Notebook p. 11 · [Formula sheet](../review/formulas.md)

A wave in medium 1 strikes the plane $z=0$ at normal incidence. Assume uniform lossless media with positive real impedances and no impressed surface current. Define all amplitude ratios at the interface.

## Write three waves and impose two conditions

The incident electric field points along $+\hat{\mathbf x}$ and travels along $+z$. Suppress the common time factor $e^{j\omega t}$.

| Wave | $\widetilde E_x$ | $\widetilde H_y$ |
| --- | --- | --- |
| Incident | $E_0 e^{-j\beta_1 z}$ | $+(E_0/\eta_1)e^{-j\beta_1 z}$ |
| Reflected | $\Gamma E_0 e^{+j\beta_1 z}$ | $-(\Gamma E_0/\eta_1)e^{+j\beta_1 z}$ |
| Transmitted | $\tau E_0 e^{-j\beta_2 z}$ | $+(\tau E_0/\eta_2)e^{-j\beta_2 z}$ |

The reflected wave travels along $-z$. From $\mathbf H=\hat{\mathbf s}\times\mathbf E/\eta$, the reflected magnetic field picks up a minus sign. Apply tangential electric and magnetic field continuity at $z=0$.

$$
1+\Gamma=\tau,\qquad
\frac{1-\Gamma}{\eta_1}=\frac{\tau}{\eta_2}.
$$

Solving both equations gives the **electric-field amplitude coefficients**

$$
\boxed{\Gamma=\frac{\eta_2-\eta_1}{\eta_2+\eta_1}},\qquad
\boxed{\tau=1+\Gamma=\frac{2\eta_2}{\eta_1+\eta_2}} .
$$

If the same $+\hat{\mathbf y}$ axis defines each magnetic field component, $\Gamma_H=-\Gamma$ and $\tau_H=1-\Gamma$. Equal impedances eliminate normal-incidence reflection even if the wave speeds differ.

## Can the transmitted amplitude exceed the incident amplitude?

The incident average power density has magnitude $|E_0|^2/(2\eta_1)$ for peak phasors. Define nonnegative reflected and transmitted power fractions.

$$
R=\frac{|\langle S_r\rangle|}{|\langle S_i\rangle|}=|\Gamma|^2,\qquad
T=\frac{\eta_1}{\eta_2}|\tau|^2,\qquad R+T=1.
$$

The signed reflected flux points along $-z$, so $\langle S_{i,z}\rangle+\langle S_{r,z}\rangle=\langle S_{t,z}\rangle$. When comparing magnitudes, add the reflected and transmitted powers to recover the incident power.

**Additional example.** Let $\eta_2=2\eta_1$. Then $\Gamma=1/3$ and $\tau=4/3$. The power fractions are $R=1/9$ and $T=(1/2)(4/3)^2=8/9$. A transmitted field amplitude ratio above one is consistent with power conservation. [Chapter 9](09-junctions.md) gives the same numbers for voltage at a line junction.

## Notebook derivation · A standing wave in front of a PEC

If $z\ge0$ is a perfect electric conductor, the total tangential electric field vanishes at its surface, forcing $\Gamma=-1$. For $z<0$ let $\beta=\beta_1$ and take $E_0$ real.

$$
\begin{aligned}
\widetilde E_x&=E_0(e^{-j\beta z}-e^{j\beta z})=-2jE_0\sin(\beta z),\\
\widetilde H_y&=\frac{E_0}{\eta_1}(e^{-j\beta z}+e^{j\beta z})
=\frac{2E_0}{\eta_1}\cos(\beta z).
\end{aligned}
$$

Recovering the real time-dependent fields gives

$$
E_x=2E_0\sin(\beta z)\sin(\omega t),\qquad
H_y=\frac{2E_0}{\eta_1}\cos(\beta z)\cos(\omega t).
$$

![Standing-wave envelopes measured from a PEC or a short circuit. Electric and magnetic maxima are a quarter wavelength apart.](../figures/standing.svg)

1. At the surface, $E_x=0$ and the magnetic field amplitude is twice its incident value.
2. A quarter wavelength away, the electric field reaches an antinode and the magnetic field a node. Successive nodes of the same field are $\lambda/2$ apart.
3. The product $\widetilde E_x\widetilde H_y^*$ is imaginary, so $\langle S_z\rangle=0$. The instantaneous energy flux can still oscillate.

The plot uses $d=-z$, measured from the surface back toward the source. On a [short-circuited line](10-standing-waves.md), the corresponding electric node is a voltage node and the magnetic antinode is a current antinode.

---

[← Lossy Media and Polarization](06-loss-polarization.md) · [Contents](../README.md) · [Transmission Lines and Step Response →](08-transients.md)
