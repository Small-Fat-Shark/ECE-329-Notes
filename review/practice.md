# Practice Problems and Solutions

[Contents](../README.md) · Notebook pp. 1–15 · [Formula sheet](formulas.md)

These 12 additional problems use the methods in the notebook. Work each one on paper before opening its solution. Unless stated otherwise, take lines to be lossless, use peak phasors and take $c=3.00\times10^8\,\mathrm{m/s}$.

## Fields and materials

### 01 · Dielectric boundary

At a charge-free interface, $\varepsilon_1=2\varepsilon_0$ and $\varepsilon_2=5\varepsilon_0$. The normal is $+\hat{\mathbf z}$. If $\mathbf E_1=3\hat{\mathbf x}+10\hat{\mathbf z}$ V/m, find $\mathbf E_2$.

<details>
<summary>Solution · Separate the components</summary>

Tangential $E_x$ stays at 3 V/m. Normal $D_z$ is continuous, so $E_{2z}=(2/5)10=4$ V/m. The result is $\boxed{\mathbf E_2=3\hat{\mathbf x}+4\hat{\mathbf z}\ \mathrm{V/m}}$. [Review boundary conditions](../notes/01-maxwell.md).

</details>

### 02 · Charged slab

An infinite slab of thickness 6 cm has uniform $\rho_v=4\,\mu\mathrm{C/m^3}$. Find $D_x$ at $x=-1$ cm and $x=+5$ cm, measuring from the midplane.

<details>
<summary>Solution · Count the enclosed charge</summary>

Inside, $D_x=\rho_v x=-4\times10^{-8}\,\mathrm{C/m^2}$. Outside on the positive side, $D_x=\rho_v w/2=1.2\times10^{-7}\,\mathrm{C/m^2}$. The answers are **−40 and +120 nC/m²**. [Review the slab](../notes/02-electrostatics.md).

</details>

### 03 · Voltage division in a capacitor

Two stacked layers have equal thicknesses of 1 mm. Their relative permittivities are 2 and 6. A 12 V source drives the plates. Find the two voltage drop magnitudes and $C/A$.

<details>
<summary>Solution · Put the two layers in series</summary>

Normal $D$ is common, so the field magnitudes have ratio $3:1$. Equal thicknesses give drops of **9 V and 3 V**, respectively. The capacitance per area is $\varepsilon_0/(0.001/2+0.001/6)\approx13.28\,\mathrm{nF/m^2}$. [Review layered dielectrics](../notes/03-materials.md).

</details>

### 04 · Relaxation and collision times

A uniform conductor has $\varepsilon=4\varepsilon_0$ and $\sigma=2\times10^{-6}$ S/m. How long until its free volume charge falls to 10% of its initial value? Can you infer the Drude collision time from these data alone?

<details>
<summary>Solution · Identify the time constant</summary>

$\tau_q=\varepsilon/\sigma\approx17.7\,\mu\mathrm s$. Solving $0.1=e^{-t/\tau_q}$ gives $t=\tau_q\ln10\approx\boxed{40.8\,\mu\mathrm s}$. The conductivity also depends on carrier density, mass and charge, so these data alone cannot fix $\tau_m$. [Review relaxation](../notes/03-materials.md).

</details>

### 05 · Coaxial geometry

The outer radius of a vacuum coax changes from $2a$ to $4a$ at fixed inner radius $a$. What happens to $C'$, $L'$, $v_p$ and $Z_0$?

<details>
<summary>Solution · Track the logarithm</summary>

$\ln4=2\ln2$, so $C'$ halves and $L'$ doubles. Their product is unchanged, so the speed stays at $c$. Their ratio increases fourfold, so **$Z_0$ doubles**. [Review coax](../notes/04-magnetostatics.md).

</details>

## Waves

### 06 · Field direction and energy flux

In vacuum, $\mathbf E=6\hat{\mathbf y}\cos(\omega t+\beta z)$ V/m with $\beta>0$. Give the magnetic field and average Poynting vector.

<details>
<summary>Solution · Follow constant phase</summary>

The wave travels along $-\hat{\mathbf z}$. Since $(-\hat{\mathbf z})\times\hat{\mathbf y}=\hat{\mathbf x}$, the magnetic field is $\mathbf H=(6/\eta_0)\hat{\mathbf x}\cos(\omega t+\beta z)$ A/m. The average flux is $-(36/2\eta_0)\hat{\mathbf z}\approx-0.0477\hat{\mathbf z}$ W/m². [Review energy flow](../notes/05-plane-waves.md).

</details>

### 07 · Loss and skin depth

In a uniform material, field amplitude drops to one half after 2 cm. Find $\alpha$, the skin depth and the fraction of the initial average power density remaining after 4 cm.

<details>
<summary>Solution · Square the amplitude ratio for power</summary>

$e^{-0.02\alpha}=1/2$ gives $\alpha=\ln2/0.02\approx34.66$ Np/m and $\delta_s=1/\alpha\approx2.89$ cm. At 4 cm, field amplitude is $1/4$ of its original value and the power fraction is **$1/16$**. [Review attenuation](../notes/06-loss-polarization.md).

</details>

### 08 · Polarization

Classify $\widetilde{\mathbf E}=(2\hat{\mathbf x}+j\hat{\mathbf y})e^{-j\beta z}$ using the notebook’s convention. What changes if the factor 2 becomes 1?

<details>
<summary>Solution · Trace the first quarter cycle</summary>

At $z=0$, $E_x=2\cos\omega t$ and $E_y=-\sin\omega t$. The tip turns from $+x$ toward $-y$ while traveling along $+z$. The result is **left-hand elliptical** polarization. Equal amplitudes make it left-hand circular. [Review handedness](../notes/06-loss-polarization.md).

</details>

### 09 · Field ratio versus power ratio

A plane wave goes from $\eta_1=300\,\Omega$ to $\eta_2=100\,\Omega$ at normal incidence. Find $\Gamma_E$, $\tau_E$, $R$ and $T$.

<details>
<summary>Solution · Include the impedance ratio</summary>

$\Gamma_E=-1/2$ and $\tau_E=1/2$. Then $R=1/4$, $T=(300/100)(1/2)^2=3/4$. The reflected electric field reverses sign, and the transmitted wave carries **75%** of the incident power. [Review normal incidence](../notes/07-reflection.md).

</details>

## Transmission lines

### 10 · Move the probe

Use the 99 V circuit on page 12, but move the probe to 300 m from the source. Find the first four arrival times and the corresponding voltages.

<details>
<summary>Solution · Keep the two paths separate</summary>

$t_z=300/150=2\,\mu\mathrm s$ and $T=8\,\mu\mathrm s$. Forward arrivals are at $2,18,\ldots$ μs and backward arrivals at $14,30,\ldots$ μs. The ordered readings are **33, 44, 47.667 and 48.889 V** at **2, 14, 18 and 30 μs**. [Check in the lab](../lab/bounce.html).

</details>

### 11 · Equal split

A 50 Ω line feeds two 50 Ω matched branches. A 12 V step arrives at the split. Find the reflected step, each branch voltage and the sum of the outgoing power fractions.

<details>
<summary>Solution · Use the parallel equivalent</summary>

The junction sees 25 Ω, giving $\Gamma=-1/3$. The reflected step is **−4 V**. Each branch sees **8 V**. Since all three characteristic impedances are equal, the power check is $(4/12)^2+2(8/12)^2=1$. [Review junctions](../notes/09-junctions.md).

</details>

### 12 · Two different quarter-wave sections

A 50 Ω line drives a 200 Ω load. Find the VSWR, the power fraction delivered to the load and the impedance seen a quarter wavelength back on the same line. What characteristic impedance would a separate quarter-wave transformer need for a match?

<details>
<summary>Solution · Distinguish the main line from the transformer</summary>

$\Gamma_L=150/250=0.6$, so **VSWR = 4** and **64%** of incident power is delivered. A quarter wavelength on the 50 Ω line transforms the load to $50^2/200=12.5\,\Omega$. The matching section must instead have $Z_t=\sqrt{50\cdot200}=100\,\Omega$, which gives $100^2/200=50\,\Omega$. [Review VSWR](../notes/10-standing-waves.md) · [Review matching](../notes/11-matching.md).

</details>

---

[← Formula Sheet](formulas.md) · [Contents](../README.md)
