# 02 · Electrostatics and Electric Potential

[Contents](../README.md) · Notebook pp. 1–3 · [Formula sheet](../review/formulas.md)

Can you draw a closed surface whose normal field is constant or zero on each piece? If so, start with Gauss’s law. If the boundary voltage is given instead, solving for a scalar potential often takes fewer steps.

## Point charges and distributed sources

Let $\mathbf r$ be the observation point and $\mathbf r'$ the source point. Set $\mathbf R=\mathbf r-\mathbf r'$ and $R=|\mathbf R|$. In an infinite uniform medium, Coulomb’s law gives

$$
\mathbf E(\mathbf r)=\frac{q}{4\pi\varepsilon}\frac{\mathbf R}{R^3}
=\frac{q}{4\pi\varepsilon R^2}\hat{\mathbf R}.
$$

The vector $\mathbf R$ carries a factor of length. Replacing it with a unit vector changes the denominator from $R^3$ to $R^2$. A positive charge produces a field pointing from source to observer.

For a localized distribution, choose $V(\infty)=0$. Replace $q$ by $\rho_f(\mathbf r')\,dV'$ and superpose the contributions.

$$
\begin{aligned}
V(\mathbf r)&=\frac{1}{4\pi\varepsilon}\iiint\frac{\rho_f(\mathbf r')}{R}\,dV',\\
\mathbf E(\mathbf r)&=\frac{1}{4\pi\varepsilon}
\iiint\frac{\rho_f(\mathbf r')\mathbf R}{R^3}\,dV'.
\end{aligned}
$$

Use $\rho_s\,dA'$ for a surface or $\rho_\ell\,d\ell'$ for a line. An infinite charged sheet produces a field that never decays, so its potential needs a finite reference point.

## Notebook example · Sheet versus slab

**Sheet at $x=0$.** Both sides have the same permittivity. Symmetry makes the field normal to the sheet and opposite on the two sides. A cylindrical Gaussian surface with cap area $A$ collects equal outward fluxes.

$$
2D_x(x>0)A=\rho_s A,\qquad
\mathbf E(x)=\hat{\mathbf x}\frac{\rho_s}{2\varepsilon}\operatorname{sgn}(x),\quad x\ne0 .
$$

The jump in $D_x$ equals $\rho_s$. For a conductor in electrostatic equilibrium, the interior field is zero, so the exterior normal field is $\rho_s/\varepsilon$. The missing factor of two comes from having only one cap with nonzero flux.

**Uniform slab.** The slab fills $-w/2\le x\le w/2$ with volume charge density $\rho_v$. Assume the same $\varepsilon$ everywhere. For $x>0$, place the caps at $\pm x$. The enclosed charge grows as $2xA\rho_v$ inside and reaches $wA\rho_v$ outside. Odd symmetry gives the other half.

$$
\mathbf E(x)=\hat{\mathbf x}\frac{\rho_v}{\varepsilon}
\begin{cases}
-w/2,&x<-w/2,\\
x,&-w/2\le x\le w/2,\\
w/2,&x>w/2.
\end{cases}
$$

![The field of the slab grows linearly inside and levels off outside. A sheet with the same total charge per area has an abrupt jump.](../figures/slab.svg)

**Checks.** The field vanishes at the center. With no extra surface charge, $D_x$ is continuous at both faces. Holding $\rho_v w=\rho_s$ while shrinking $w$ recovers the sheet result away from the origin.

## Potential and boundary data

In electrostatics, $\nabla\times\mathbf E=0$. In a simply connected region, $\mathbf E=-\nabla V$, so potential decreases along the field.

$$
V(b)-V(a)=-\int_a^b\mathbf E\cdot d\boldsymbol\ell,\qquad
\mathbf E=-\left(\hat{\mathbf x}\partial_x V+
\hat{\mathbf y}\partial_y V+\hat{\mathbf z}\partial_z V\right).
$$

Gauss’s law now reads $\nabla\cdot(\varepsilon\nabla V)=-\rho_f$. Pull $\varepsilon$ outside the divergence only where it is constant.

| Region | Governing equation | Additional data |
| --- | --- | --- |
| Uniform medium with known charge | Poisson’s equation $\nabla^2 V=-\rho_f/\varepsilon$ | Boundary values |
| Uniform charge-free region | Laplace’s equation $\nabla^2 V=0$ | Potential or normal derivative on the boundary |
| Several uniform layers | Solve in each layer | Match potential and apply the normal $\mathbf D$ jump at ordinary interfaces |

The notebook mentions the **Helmholtz decomposition**. Divergence and curl, together with suitable boundary or decay conditions, constrain a vector field. Even a nonzero uniform electric field has zero divergence and curl. The boundary data select the appropriate field. The Helmholtz *wave equation* in Chapter 6 serves a different purpose.

## Notebook example · Find the unknown coefficient

In a uniform, charge-free region, $V=x^2+y^2+kz^2$. Taking one second derivative per coordinate gives

$$
\nabla^2 V=2+2+2k=0\quad\Longrightarrow\quad\boxed{k=-2}.
$$

Then $\mathbf E=-2x\hat{\mathbf x}-2y\hat{\mathbf y}+4z\hat{\mathbf z}$. Its divergence is $-2-2+4=0$. This example shows how a field can vary with position even when the local volume charge density vanishes.

---

[← Maxwell’s Equations and Boundary Conditions](01-maxwell.md) · [Contents](../README.md) · [Conduction, Polarization and Capacitance →](03-materials.md)
