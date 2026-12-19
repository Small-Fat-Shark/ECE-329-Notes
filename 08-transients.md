# 08 · Transmission Lines and Step Response

[Contents](../README.md) · Notebook p. 12 · [Formula sheet](../review/formulas.md)

A signal takes 8 μs to travel along the 1200 m line on page 12. Just after the source switches on, the midpoint and load have yet to respond. Treating the entire wire as a single circuit node would hide those delays.

## From fields to the telegrapher’s equations

For a parallel-plate line, let $V=Ed$ and $I=Hw$, with positive current toward the load. [Chapter 4](04-magnetostatics.md) gives $L'=\mu d/w$, $C'=\varepsilon w/d$ and $G'=\sigma w/d$. The notebook assumes ideal conductors and allows for dielectric leakage.

$$
\begin{aligned}
-\partial_z V&=L'\partial_t I,\\
-\partial_z I&=G'V+C'\partial_t V .
\end{aligned}
$$

Differentiate the first equation with respect to $z$, then eliminate $I$ using the second. The result is $\partial_z^2V=L'G'\partial_t V+L'C'\partial_t^2 V$. We now assume a **lossless line** with zero series resistance and $G'=0$.

$$
\partial_z^2 V=L'C'\partial_t^2 V,\qquad
\partial_z^2 I=L'C'\partial_t^2 I,\qquad
v_p=\frac{1}{\sqrt{L'C'}},\quad Z_0=\sqrt{\frac{L'}{C'}} .
$$

Place the source at $z=0$ and the load at $z=\ell$. The one-way delay is $T=\ell/v_p$. The traveling-wave solutions are

$$
\begin{aligned}
V(z,t)&=f(t-z/v_p)+g(t+z/v_p),\\
I(z,t)&=\frac{f(t-z/v_p)-g(t+z/v_p)}{Z_0}.
\end{aligned}
$$

A backward wave contributes opposite signs to voltage and current. Compare $V,I,Z_0$ with $E,H,\eta$ in the plane-wave equations.

## Launch and reflection

A Thévenin source applies $V_s u(t)$ through a resistance $R_g$ to a line terminated by $R_L$. Until a reflected wave returns, the source sees $Z_0$. The initial voltage step is

$$
A_0=\frac{Z_0}{R_g+Z_0}V_s.
$$

At the load, impose $V=R_L I$. An incremental wave arriving back at the generator sees $R_g$. This gives two voltage reflection coefficients.

$$
\Gamma_L=\frac{R_L-Z_0}{R_L+Z_0},\qquad
\Gamma_g=\frac{R_g-Z_0}{R_g+Z_0}.
$$

| Load | $\Gamma_L$ | Voltage change at the load | Current change at the load |
| --- | --- | --- | --- |
| Short circuit | $-1$ | $0$ | $2A/Z_0$ |
| Matched | $0$ | $A$ | $A/Z_0$ |
| Open circuit | $+1$ | $2A$ | $0$ |

Here $A$ is the incoming voltage step. The **launch factor** $Z_0/(R_g+Z_0)$ and **generator reflection coefficient** $\Gamma_g$ answer different questions. In the example below, both happen to be $1/3$.

## Notebook example · A 99 V step observed halfway along the line

The original circuit has $R_g=R_L=50\,\Omega$, $Z_0=25\,\Omega$, $\ell=1200\,\mathrm m$, $v_p=c/2\approx150\,\mathrm{m/\mu s}$ and a probe at $z=600\,\mathrm m$.

$$
T=8\,\mu\mathrm s,\quad t_z=z/v_p=4\,\mu\mathrm s,\quad
A_0=33\,\mathrm V,\quad \Gamma_g=\Gamma_L=\frac13 .
$$

![Bounce diagram and midpoint voltage. The 33 V launch crosses the probe at 4 microseconds and an 11 V echo crosses at 12 microseconds.](../figures/bounce.svg)

Start at the source and draw a diagonal toward the load, with time increasing downward. At each endpoint, multiply the incoming increment by that endpoint’s reflection coefficient. Add a voltage increment to the probe reading only when its path crosses the probe.

| Arrival time | Direction | Voltage increment | Probe voltage |
| --- | --- | --- | --- |
| Before 4 μs | No arrival | 0 | 0 V |
| 4 μs | Toward load | $+33$ V | 33 V |
| 12 μs | Toward source | $+11$ V | 44 V |
| 20 μs | Toward load | $+11/3$ V | $47\frac23$ V |
| 28 μs | Toward source | $+11/9$ V | $48\frac89$ V |
| 36 μs | Toward load | $+11/27$ V | About 49.296 V |

**Check the limit.** The increments form a geometric series with ratio $1/3$, so $33/(1-1/3)=49.5\,\mathrm V$. The DC divider gives the same result, $99R_L/(R_g+R_L)=49.5\,\mathrm V$. The first echo reaches the probe at $8+4=12\,\mu\mathrm s$ and the source at $16\,\mu\mathrm s$.

[Try the reflection lab](../lab/bounce.html) in a local browser. Set the load to 25 Ω and explain why only one step remains.

## A probe anywhere on the line

Write $r=\Gamma_g\Gamma_L$ and $t_z=z/v_p$. After $n$ round trips, the forward and backward steps cross the probe at $2nT+t_z$ and $(2n+2)T-t_z$. Let $u$ denote a unit step and use the post-arrival value $u(0)=1$.

$$
V(z,t)=A_0\sum_{n=0}^{\infty}r^n
\left[u(t-2nT-t_z)+\Gamma_L u(t-(2n+2)T+t_z)\right].
$$

For current, change the plus sign between the two terms to a minus sign and divide by $Z_0$. At the source or load, combine all events that arrive simultaneously. When $|r|<1$, the final voltage is $A_0(1+\Gamma_L)/(1-r)$.

---

[← Reflection and Transmission at Normal Incidence](07-reflection.md) · [Contents](../README.md) · [Cascaded Lines and Junctions →](09-junctions.md)
