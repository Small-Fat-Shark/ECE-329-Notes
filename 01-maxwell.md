# 01 · Maxwell’s Equations and Boundary Conditions

[Contents](../README.md) · Notebook pp. 1–2, 7, 9 · [Formula sheet](../review/formulas.md)

A sheet of electric charge changes the normal component of $\mathbf D$. A sheet of current changes the tangential component of $\mathbf H$. Both results follow from the same calculation if you choose the right integration surface or loop.

## The four fields

| Symbol | Quantity | SI unit | Role |
| --- | --- | --- | --- |
| $\mathbf E$ | Electric field | V/m | Force per unit stationary test charge |
| $\mathbf D$ | Electric flux density | C/m² | Electric flux counts enclosed free charge |
| $\mathbf H$ | Magnetic field intensity | A/m | Circulation measures free and displacement currents |
| $\mathbf B$ | Magnetic flux density | T or Wb/m² | Changing flux induces an electromotive force |

For simple linear, isotropic media, $\mathbf D=\varepsilon\mathbf E$ and $\mathbf B=\mu\mathbf H$. The macroscopic equations below use **free** volume charge density $\rho_f$ and free current density $\mathbf J_f$. Polarization and magnetization are included in $\mathbf D$ and $\mathbf H$.

## Two flux laws and two circulation laws

Let $\partial V$ be the outward-oriented surface of a volume $V$. For a fixed open surface $S$ with boundary $C=\partial S$, point your right thumb along the normal. Your fingers curl along the positive direction of $C$.

**Gauss’s laws** apply to a closed surface.

$$
\begin{aligned}
\iint_{\partial V}\mathbf D\cdot d\mathbf a
&=\iiint_V\rho_f\,dV=Q_{f,\mathrm{enc}},\\
\iint_{\partial V}\mathbf B\cdot d\mathbf a&=0.
\end{aligned}
$$

**Faraday’s law** and the **Ampère–Maxwell law** apply to a closed loop.

$$
\begin{aligned}
\oint_C\mathbf E\cdot d\boldsymbol\ell
&=-\frac{d}{dt}\iint_S\mathbf B\cdot d\mathbf a,\\
\oint_C\mathbf H\cdot d\boldsymbol\ell
&=\iint_S\mathbf J_f\cdot d\mathbf a+
\frac{d}{dt}\iint_S\mathbf D\cdot d\mathbf a.
\end{aligned}
$$

**Why include displacement current?** Draw a circle around the wire charging a capacitor. One surface bounded by the circle cuts through the wire and measures conduction current $I$. A second surface bows between the plates, where the changing electric flux contributes $dQ/dt$. Because $I=dQ/dt$, the same loop gives the same magnetic circulation for either surface.

## From integral to differential form

The divergence theorem turns outward flux into a volume integral. Stokes’ theorem turns circulation into the flux of a curl.

$$
\begin{aligned}
\iint_{\partial V}\mathbf A\cdot d\mathbf a
&=\iiint_V \nabla\cdot\mathbf A\,dV,\\
\oint_C\mathbf A\cdot d\boldsymbol\ell
&=\iint_S(\nabla\times\mathbf A)\cdot d\mathbf a.
\end{aligned}
$$

Apply these identities to arbitrary small volumes and surfaces. Where the fields are smooth, the integrands must agree.

$$
\boxed{\begin{aligned}
\nabla\cdot\mathbf D&=\rho_f,&\nabla\cdot\mathbf B&=0,\\
\nabla\times\mathbf E&=-\partial_t\mathbf B,&
\nabla\times\mathbf H&=\mathbf J_f+\partial_t\mathbf D .
\end{aligned}}
$$

**Check the sign with charge conservation.** Take the divergence of the last equation. Since the divergence of a curl vanishes, $\nabla\cdot\mathbf J_f=-\partial_t\rho_f$. A net outward current reduces the enclosed charge.

## What can jump at an interface?

Choose $\hat{\mathbf n}$ **from medium 1 into medium 2** and write $\Delta\mathbf A=\mathbf A_2-\mathbf A_1$. The notebook labels the two sides $-$ and $+$, respectively. The free surface charge $\rho_s$ has units C/m². The free sheet current $\mathbf K_f$, also written $\mathbf J_s$, has units A/m.

![A Gaussian pillbox and an integration loop straddling the same interface, with the normal pointing from medium 1 to medium 2](../figures/boundary.svg)

| Construction | Jump condition | Consequence in the absence of sheet sources |
| --- | --- | --- |
| Pillbox | $\hat{\mathbf n}\cdot\Delta\mathbf D=\rho_s$ | $D_n$ is continuous |
| Pillbox | $\hat{\mathbf n}\cdot\Delta\mathbf B=0$ | $B_n$ is continuous |
| Loop | $\hat{\mathbf n}\times\Delta\mathbf E=\mathbf 0$ | $E_t$ is continuous |
| Loop | $\hat{\mathbf n}\times\Delta\mathbf H=\mathbf K_f$ | $H_t$ is continuous |

**Pillbox.** Let the height approach zero. The curved side contributes vanishing flux, and the opposite normals on the two caps give $A(D_{2n}-D_{1n})=A\rho_s$.

**Loop.** Shrink the height of a rectangular loop across the interface. For bounded fields, the changing magnetic flux vanishes with the loop area, leaving $\ell(E_{2t}-E_{1t})=0$. A sheet current can still thread the loop and produce a jump in tangential $\mathbf H$.

**Application.** With $\rho_s=0$, normal displacement continuity gives $\varepsilon_2 E_{2n}=\varepsilon_1 E_{1n}$. Doubling the permittivity halves the normal electric field. [Chapter 3](03-materials.md) uses this result to find the voltage of a layered capacitor.

## Direction and force

In right-handed coordinates $\hat{\mathbf x}\times\hat{\mathbf y}=\hat{\mathbf z}$. Cyclic permutations keep the sign. Swapping two factors reverses it. A charge $q$ with velocity $\mathbf v$ experiences the Lorentz force

$$
\mathbf F=q(\mathbf E+\mathbf v\times\mathbf B).
$$

For $\mathbf v=v\hat{\mathbf x}$ and $\mathbf B=B\hat{\mathbf z}$ with $v,B>0$, the magnetic force on a positive charge points along $-\hat{\mathbf y}$. It does no work because it is perpendicular to the velocity.

<details>
<summary>Cartesian cross product, divergence and curl</summary>

$$
\begin{aligned}
(\mathbf A\times\mathbf B)_x&=A_yB_z-A_zB_y,\\
(\mathbf A\times\mathbf B)_y&=A_zB_x-A_xB_z,\\
(\mathbf A\times\mathbf B)_z&=A_xB_y-A_yB_x.
\end{aligned}
$$

$$
\nabla=\hat{\mathbf x}\partial_x+\hat{\mathbf y}\partial_y+\hat{\mathbf z}\partial_z,\qquad
\nabla\cdot\mathbf A=\partial_x A_x+\partial_y A_y+\partial_z A_z.
$$

For the curl, replace the left vector in the cross product with $\nabla$ and apply each derivative to its partner. For example, $(\nabla\times\mathbf A)_y=\partial_z A_x-\partial_x A_z$.

</details>

---

[Contents](../README.md) · [Electrostatics and Electric Potential →](02-electrostatics.md)
