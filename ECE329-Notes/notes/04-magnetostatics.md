# 04 · Magnetic Fields, Flux and Inductance

[Contents](../README.md) · Notebook pp. 5–7, 12 · [Formula sheet](../review/formulas.md)

Steady currents produce circulating magnetic fields. Choose an Amperian loop that follows the field where it is constant and crosses it at right angles elsewhere. Use the right-hand rule before assigning a sign to the current.

## Three useful Amperian loops

In steady state $\partial_t\mathbf D=0$, so $\oint_C\mathbf H\cdot d\boldsymbol\ell=I_{\mathrm{enc}}$. Assume a uniform medium with no other applied field.

| Current distribution | Loop equation | Magnetic field |
| --- | --- | --- |
| Infinite wire carrying $I$ along $+z$ | $2\pi rH_\phi=I$ | $\mathbf H=\hat{\boldsymbol\phi}I/(2\pi r)$ |
| Infinite sheet at $x=0$ with $\mathbf K=K_0\hat{\mathbf z}$ | $2H_y(x>0)\ell=K_0\ell$ | $\mathbf H=\hat{\mathbf y}(K_0/2)\operatorname{sgn}(x)$ for $x\ne0$ |
| Ideal long solenoid with $n$ turns per meter | $H_z\ell=n\ell I$ | $H_z=nI$ inside for the indicated positive winding sense, nearly zero outside |

**Current slab.** A uniform current $\mathbf J=J_0\hat{\mathbf z}$ fills $-w/2\le x\le w/2$. Put the long sides of a rectangular loop at $\pm x$. When $0<x<w/2$, the enclosed current is $2x\ell J_0$. Once $x>w/2$, the loop encloses $w\ell J_0$.

$$
\mathbf H(x)=\hat{\mathbf y}J_0
\begin{cases}
-w/2,&x<-w/2,\\
x,&-w/2\le x\le w/2,\\
w/2,&x>w/2 .
\end{cases}
$$

The shape matches the [charged slab in Chapter 2](02-electrostatics.md). The electric displacement is normal to the charged slab, whereas $\mathbf H$ is tangential to the current slab. Inside, $(\nabla\times\mathbf H)_z=\partial_x H_y=J_0$ checks both the sign and the slope.

## Magnetization

$$
\mathbf B=\mu_0(\mathbf H+\mathbf M),\qquad
\mathbf M=\chi_m\mathbf H,\qquad
\mu=\mu_0(1+\chi_m).
$$

The last two relations assume a linear isotropic material. $\mathbf M$ denotes magnetization (A/m) and $\mu$ denotes permeability (H/m). Diamagnetic materials have $\chi_m<0$. Paramagnetic materials typically have a small positive $\chi_m$. Ferromagnets can show a strong, nonlinear response and hysteresis.

The notebook combines polarization and magnetization on page 7. Substitute $\mathbf D=\varepsilon_0\mathbf E+\mathbf P$ and $\mathbf H=\mathbf B/\mu_0-\mathbf M$ into the Ampère–Maxwell law to find

$$
\frac{1}{\mu_0}\nabla\times\mathbf B
=\underbrace{\mathbf J_f+\partial_t\mathbf P+\nabla\times\mathbf M}_{\text{material currents}}
+\varepsilon_0\partial_t\mathbf E.
$$

Using $\mathbf H$ and $\mathbf D$ absorbs the two bound-current contributions into the field definitions.

## Flux, induced emf and inductance

For a fixed coil, each turn encloses flux $\Phi=\int_S\mathbf B\cdot d\mathbf a$ in webers. If all $N$ turns link the same flux, the flux linkage is $\Psi=N\Phi$. For a linear inductor with fixed geometry,

$$
L=\frac{\Psi}{I},\quad
\mathcal E=-\frac{d\Psi}{dt},\quad
v_L=L\frac{dI}{dt},\quad
W_m=\frac12 LI^2,\quad w_m=\frac12\mathbf B\cdot\mathbf H.
$$

The minus sign in the induced emf expresses Lenz’s law. The induced emf opposes the change in flux. The terminal voltage $v_L$ uses the passive sign convention and describes the voltage drop required to sustain the change in current.

**Notebook example · Long solenoid.** Let $\ell$ be the length, $A$ the cross-sectional area and $N=n\ell$ the total number of turns. Since $B=\mu nI$ and $\Phi=BA$,

$$
L=\frac{N\mu nIA}{I}=\boxed{\mu n^2 A\ell=\frac{\mu N^2 A}{\ell}}.
$$

Stretching the coil at fixed $N$ lowers its inductance. Increasing its length at fixed turns per meter adds turns and raises the inductance.

## Coaxial and parallel-plate lines

Primes denote per-unit-length capacitance $C'$ (F/m), inductance $L'$ (H/m) and leakage conductance $G'$ (S/m). Assume perfect conductors and a uniform filling medium. The parallel plates have width $w\gg d$ and gap $d$. The two facing conductor surfaces of the coax have radii $a<b$.

| Geometry | Factor $g$ | $C'=\varepsilon g$ | $G'=\sigma g$ | $L'=\mu/g$ |
| --- | --- | --- | --- | --- |
| Parallel plates | $w/d$ | $\varepsilon w/d$ | $\sigma w/d$ | $\mu d/w$ |
| Coax | $2\pi/\ln(b/a)$ | $2\pi\varepsilon/\ln(b/a)$ | $2\pi\sigma/\ln(b/a)$ | $\mu\ln(b/a)/(2\pi)$ |

**Why the logarithm?** For line charge $q'$, the coax fields are $E_r=q'/(2\pi\varepsilon r)$ and $H_\phi=I/(2\pi r)$. Integrate across the gap.

$$
V=\int_a^b E_r\,dr=\frac{q'}{2\pi\varepsilon}\ln\frac ba,\qquad
\Phi'=\int_a^b\mu H_\phi\,dr=\frac{\mu I}{2\pi}\ln\frac ba.
$$

Then $C'=q'/V$ and $L'=\Phi'/I$. For parallel plates, the same argument uses $E=V/d$ and $H=I/w$.

Both structures satisfy $L'C'=\mu\varepsilon$. Lossless lines made with the same medium can share a wave speed while having different characteristic impedances $Z_0=\sqrt{L'/C'}$. This distinction becomes important in [Chapter 8](08-transients.md).

---

[← Conduction, Polarization and Capacitance](03-materials.md) · [Contents](../README.md) · [Plane Waves and Energy Flow →](05-plane-waves.md)
