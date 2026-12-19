# 06 · Lossy Media and Polarization

[Contents](../README.md) · Notebook pp. 9–11 · [Formula sheet](../review/formulas.md)

Keep the $e^{j\omega t}$ convention throughout. Separating amplitude decay from phase change lets us read the attenuation length, wavelength and propagation direction directly from a field expression.

## Frequency-domain fields

For a single frequency, $\partial_t\rightarrow j\omega$. Consider a homogeneous, linear, isotropic material with real $\mu,\varepsilon>0$, conductivity $\sigma\ge0$, no impressed volume current and no free volume charge.

$$
\begin{aligned}
\nabla\times\widetilde{\mathbf E}&=-j\omega\mu\widetilde{\mathbf H},\\
\nabla\times\widetilde{\mathbf H}&=(\sigma+j\omega\varepsilon)\widetilde{\mathbf E}.
\end{aligned}
$$

Take the curl of the first equation and use $\nabla\cdot\widetilde{\mathbf E}=0$ to eliminate the gradient term.

$$
\nabla^2\widetilde{\mathbf E}-\gamma^2\widetilde{\mathbf E}=0,\qquad
\boxed{\gamma^2=j\omega\mu(\sigma+j\omega\varepsilon)}.
$$

Choose the root $\gamma=\alpha+j\beta$ with $\alpha,\beta\ge0$ for a forward wave in a passive medium. In the lossless limit $\gamma=j\omega\sqrt{\mu\varepsilon}$, giving the Helmholtz equation $\nabla^2\widetilde{\mathbf E}+\beta^2\widetilde{\mathbf E}=0$. The magnetic field satisfies the same type of equation.

$$
\widetilde{\mathbf E}(z)=\hat{\mathbf x}E_0e^{-\gamma z}
=\hat{\mathbf x}E_0e^{-\alpha z}e^{-j\beta z},\qquad
\widetilde{\mathbf H}(z)=\hat{\mathbf y}\frac{E_0}{\eta}e^{-\gamma z}.
$$

- $\alpha$ is the attenuation constant in Np/m. At one skin depth $\delta_s=1/\alpha$, field amplitude falls to $1/e$ and average power density to $1/e^2$.
- $\beta$ is the phase constant in rad/m. The wavelength is $2\pi/\beta$ and phase speed is $\omega/\beta$.
- $\eta$ is the intrinsic impedance. For $\eta=|\eta|e^{j\theta_\eta}$, $H_y$ lags $E_x$ by $\theta_\eta$ in the forward wave.

## Which approximation applies?

The ratio of conduction to displacement current amplitudes is $p=\sigma/(\omega\varepsilon)=\tan\delta_{\mathrm{loss}}$. Equate the real and imaginary parts of $\gamma^2$ to obtain $\alpha^2-\beta^2=-\omega^2\mu\varepsilon$ and $2\alpha\beta=\omega\mu\sigma$. Solving gives

$$
\begin{aligned}
\alpha&=\omega\sqrt{\frac{\mu\varepsilon}{2}}\sqrt{\sqrt{1+p^2}-1},\\
\beta&=\omega\sqrt{\frac{\mu\varepsilon}{2}}\sqrt{\sqrt{1+p^2}+1},\\
\eta&=\sqrt{\frac{j\omega\mu}{\sigma+j\omega\varepsilon}}
=\frac{\sqrt{\mu/\varepsilon}}{(1+p^2)^{1/4}}e^{j(\arctan p)/2}.
\end{aligned}
$$

| Material | Condition | Useful results |
| --- | --- | --- |
| Perfect dielectric | $p=0$ | $\alpha=0$, $\beta=\omega\sqrt{\mu\varepsilon}$, $\eta=\sqrt{\mu/\varepsilon}$ |
| Low-loss dielectric | $p\ll1$ | $\alpha\approx(\sigma/2)\sqrt{\mu/\varepsilon}$, $\beta\approx\omega\sqrt{\mu\varepsilon}$ |
| General lossy medium | $p$ comparable to 1 | Use the full expressions above |
| Good conductor | $p\gg1$ | $\alpha\approx\beta\approx\sqrt{\omega\mu\sigma/2}$, $\eta\approx(1+j)\sqrt{\omega\mu/(2\sigma)}$ |

In a good conductor, $\delta_s\approx\sqrt{2/(\omega\mu\sigma)}$. Quadrupling the frequency halves the skin depth if the material parameters stay fixed and the good-conductor approximation remains valid.

## Polarization at a fixed point

Let $E_x=A\cos(\omega t+\phi_x)$ and $E_y=B\cos(\omega t+\phi_y)$ with $A,B\ge0$. Define $\Delta\phi=\phi_y-\phi_x$. Trace the tip of the electric field vector over one cycle.

![Linear, circular and elliptical traces at one location. Dots mark t equals zero and arrows show increasing time.](../figures/polarization.svg)

| Condition for a nonzero field | Polarization | Geometric test |
| --- | --- | --- |
| One component vanishes, or $\Delta\phi=0,\pi$ modulo $2\pi$ | Linear | Tip stays on a line |
| $A=B>0$ and $\Delta\phi=\pm\pi/2$ modulo $2\pi$ | Circular | Magnitude stays constant as direction rotates |
| All other nondegenerate cases | Elliptical | Major and minor axes differ |

In-phase components give a line at angle $\arctan(B/A)$ to the $+x$ axis. Opposite phases give slope $-B/A$. A phase difference of $90^\circ$ with unequal amplitudes gives an ellipse.

## Handedness needs a propagation direction

Let $\hat{\mathbf s}$ be the actual direction of travel. With the notebook’s convention,

$$
\mathbf E(t)=\operatorname{Re}\widetilde{\mathbf E}\cos\omega t
-\operatorname{Im}\widetilde{\mathbf E}\sin\omega t.
$$

At $t=0$ the field is its real part, and its initial rate of change points along the negative imaginary part. Compute

$$
h=\hat{\mathbf s}\cdot\left[
\operatorname{Re}\widetilde{\mathbf E}\times
(-\operatorname{Im}\widetilde{\mathbf E})\right].
$$

Here $h>0$ means right-handed and $h<0$ means left-handed. A nonzero field with $h=0$ is linear. Writing out the time evolution avoids ambiguity when a different text adopts the opposite viewing direction.

**Check.** Let $\widetilde{\mathbf E}=E_0(\hat{\mathbf x}-j\hat{\mathbf y})e^{-j\beta z}$ with $E_0>0$. At $z=0$ the field turns from $+\hat{\mathbf x}$ toward $+\hat{\mathbf y}$. Their cross product points along $+z$, the direction of travel, giving right-hand circular polarization. Reversing the spatial exponent reverses the propagation direction and the handedness label.

---

[← Plane Waves and Energy Flow](05-plane-waves.md) · [Contents](../README.md) · [Reflection and Transmission at Normal Incidence →](07-reflection.md)
