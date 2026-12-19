# ECE 329 · Fields, Waves & Transmission Lines

English study notes based on a 15-page handwritten notebook. Start with [Maxwell’s equations](notes/01-maxwell.md), jump to the [formula sheet](review/formulas.md), or try the [practice problems](review/practice.md) before opening the solutions.

**Why does a 99 V step produce only 33 V at the midpoint of a cable?** The first wave sees a 25 Ω line in series with a 50 Ω source. The load can influence the midpoint only after its reflection gets there, 12 μs after switch-on.

![A 99 V source launches 33 V. Reflections raise the midpoint voltage in steps toward 49.5 V.](figures/bounce.svg)

[Work through the example](notes/08-transients.md) · [Open the offline reflection lab](lab/bounce.html) · [Find the original notebook page](review/page-map.md)

## Reading guide

| Chapter | Question to answer | Notebook |
| --- | --- | --- |
| 01 · [Maxwell’s equations](notes/01-maxwell.md) | Which components can jump across a boundary? | 1–2, 7, 9 |
| 02 · [Electrostatics](notes/02-electrostatics.md) | When should I use a Gaussian surface or solve for potential? | 1–3 |
| 03 · [Materials and capacitance](notes/03-materials.md) | Why does one dielectric layer drop twice the voltage of the other? | 3–5, 7 |
| 04 · [Magnetic fields and inductance](notes/04-magnetostatics.md) | How does geometry determine inductance per meter? | 5–7, 12 |
| 05 · [Plane waves and energy flow](notes/05-plane-waves.md) | Which way does a pulse travel, and who supplies its energy? | 7–9 |
| 06 · [Loss and polarization](notes/06-loss-polarization.md) | How quickly does a wave decay, and which way does its field rotate? | 9–11 |
| 07 · [Normal incidence](notes/07-reflection.md) | How can the transmitted field exceed the incident field? | 11 |
| 08 · [Step response](notes/08-transients.md) | When does a reflected step reach a probe? | 12 |
| 09 · [Cascades and junctions](notes/09-junctions.md) | What happens when two waves reach one junction together? | 13 |
| 10 · [Standing waves and power](notes/10-standing-waves.md) | How do I find the impedance at a new reference plane? | 13–15 |
| 11 · [Impedance matching](notes/11-matching.md) | Where should I connect a stub, and how long should it be? | 14–15 |

## Ways to study

- **Follow one idea across the course.** Start with [field continuity](notes/01-maxwell.md), use it to derive [reflection at a dielectric](notes/07-reflection.md), then repeat the argument for [two cables](notes/09-junctions.md). The same two equations give both reflection coefficients.
- **Review before a quiz.** Try [12 problems with collapsible solutions](review/practice.md). Use the [formula sheet](review/formulas.md) to check the assumptions behind a formula before substituting numbers.
- **Explore the transient.** Open `lab/bounce.html` locally in a browser. Move the probe, then compare a short circuit, matched load, 50 Ω load and open circuit. The diagram and voltage trace share the same arrival times.

## Conventions

| Quantity | Convention |
| --- | --- |
| Sinusoidal signals | Peak phasors with time dependence $e^{j\omega t}$. Average power includes a factor of $1/2$. |
| Field direction | A wave traveling along $+z$ has spatial factor $e^{-j\beta z}$. |
| Line coordinates | $z$ runs from generator to load. $d=\ell-z$ runs from load toward generator. Positive current always points toward the load. |
| Material and line parameters | $\eta$ is intrinsic impedance. $Z_0$ is characteristic impedance. Primes on $L',C',G'$ mean per unit length. |
| Reflection | $\Gamma$ is a field or voltage ratio. Reflected power fraction is $\lvert\Gamma\rvert^2$ for the lossless cases covered here. |

## Source and offline use

The [page map](review/page-map.md) links each original page to its main topics. The notes reorganize the handwriting by subject, spell out intermediate steps and label additional examples. Page 13 has an ambiguous load label. [Chapter 9](notes/09-junctions.md) explains the inference and the alternative reading.

The Markdown chapters and figures can be read directly on GitHub. The local study pack also includes `index.html` for offline reading with typeset equations and `original/ECE-329.pdf` for page-by-page comparison. Both are excluded from Git tracking. The reflection lab is self-contained and works offline.

These are personal study notes. The practice questions and added examples are for self-study.
