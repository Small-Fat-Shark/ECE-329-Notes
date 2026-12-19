# 09 · Cascaded Lines and Junctions

[Contents](../README.md) · Notebook p. 13 · [Formula sheet](../review/formulas.md)

Treat every junction as a separate scattering problem. Use the characteristic impedance of the line from which the wave arrives as the reference. The other side may contain a single line, multiple branches or a resistor network.

## Two lines joined directly

At an ideal junction with no series or shunt elements, voltage and current are continuous. Let $Z_1$ be the characteristic impedance on the left and $Z_2$ on the right, both real and positive. The subscript $12$ means incidence from line 1 toward line 2.

$$
\begin{aligned}
\Gamma_{12}&=\frac{Z_2-Z_1}{Z_2+Z_1},&
\tau_{12}&=1+\Gamma_{12}=\frac{2Z_2}{Z_1+Z_2},\\
\Gamma_{21}&=-\Gamma_{12},&
\tau_{21}&=1+\Gamma_{21}=\frac{2Z_1}{Z_1+Z_2}.
\end{aligned}
$$

If steps $a$ and $b$ arrive simultaneously from the left and right, respectively, superpose their outgoing contributions.

```math
\begin{pmatrix}
V_{\leftarrow} \\
V_{\rightarrow}
\end{pmatrix}
= \begin{pmatrix}
\Gamma_{12} & \tau_{21} \\
\tau_{12} & \Gamma_{21}
\end{pmatrix}
\begin{pmatrix}
a \\
b
\end{pmatrix}.
```

The junction voltage must be the same on both sides. Check that $a+V_{\leftarrow}=b+V_{\rightarrow}$.

## Notebook example · The first 24 μs on a two-section line

Page 13 uses a $99u(t)\,\mathrm V$ source and $R_g=50\,\Omega$. Section 1 has $Z_1=25\,\Omega$, length 1200 m and speed $c/2$. Section 2 has $Z_2=50\,\Omega$, length 1200 m and speed $c$. The one-way delays are $T_1=8\,\mu\mathrm s$ and $T_2=4\,\mu\mathrm s$.

> **Reading the original drawing.** The 50 Ω label near the termination is ambiguous. The handwritten $\Gamma_L=-1/3$ and the first return step of $-44/3$ V imply $R_L=Z_2(1+\Gamma_L)/(1-\Gamma_L)=25\,\Omega$. The calculation uses this inferred value. A 50 Ω load would match section 2 and eliminate all echoes from the load.

$$
\Gamma_g=\Gamma_{12}=\frac13,\qquad
\Gamma_{21}=\Gamma_L=-\frac13,\qquad
\tau_{12}=\frac43,\quad\tau_{21}=\frac23.
$$

![Two-section bounce diagram. Time increases downward and waves reach the junction simultaneously at 24 microseconds.](../figures/junction.svg)

| Time | Location | Incoming change | Outgoing voltage steps |
| --- | --- | --- | --- |
| 0 μs | Source | Switch closes | Right 33 V |
| 8 μs | Junction | From left 33 V | Left 11 V, right 44 V |
| 12 μs | Load | From left 44 V | Left $-44/3$ V |
| 16 μs | Source | From right 11 V | Right $11/3$ V |
| 16 μs | Junction | From right $-44/3$ V | Left $-88/9$ V, right $44/9$ V |
| 20 μs | Load | From left $44/9$ V | Left $-44/27$ V |
| 24 μs | Source | From right $-88/9$ V | Right $-88/27$ V |
| 24 μs | Junction | Both directions | Left $11/81$ V, right $440/81$ V |

**Finishing the simultaneous event.** At 24 μs, $a=11/3$ and $b=-44/27$ in volts. Applying the matrix gives

$$
V_{\leftarrow}=\frac{11}{9}-\frac{88}{81}=\frac{11}{81},\qquad
V_{\rightarrow}=\frac{44}{9}+\frac{44}{81}=\frac{440}{81}.
$$

Both sides give a junction voltage change of $308/81$ V. For the actual load voltage, include the incident and reflected steps together. The first change is $44(1-1/3)=88/3$ V. At 20 μs the load gains another $(44/9)(1-1/3)=88/27$ V.

## Notebook example · One line splits into two

All three lines have impedance $Z_0$. Before any distant echoes return, the two outgoing branches look like $Z_0/2$ in parallel at the input.

$$
\Gamma=\frac{Z_0/2-Z_0}{Z_0/2+Z_0}=-\frac13,\qquad
\tau=1+\Gamma=\frac23.
$$

Both branches see the same voltage, $2/3$ of the incident voltage. Each branch takes half the **net** input current, or $2/3$ of the incident current. The power fractions check as $1/9+4/9+4/9=1$.

## Junction with resistors

The sketch in the top right of page 13 has a shunt $R_1$ at the input node. The other path contains $R_2$ in series with the output line $Z_2$. For incidence from the left only,

$$
R_{\mathrm{eq}}=R_1\parallel(R_2+Z_2),\qquad
\Gamma=\frac{R_{\mathrm{eq}}-Z_1}{R_{\mathrm{eq}}+Z_1},\qquad
\tau_{12}=(1+\Gamma)\frac{Z_2}{R_2+Z_2}.
$$

The factor $1+\Gamma$ gives the input node voltage ratio. The output still sees a voltage divider. The power accepted at the input includes power dissipated in the resistors.

---

[← Transmission Lines and Step Response](08-transients.md) · [Contents](../README.md) · [Input Impedance, Standing Waves and Power →](10-standing-waves.md)
