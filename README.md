# Two-Stage CMOS Operational Amplifier — 180 nm

Design, hand analysis and full characterization of a two-stage Miller-compensated op-amp in a
180 nm CMOS process, built in Cadence Virtuoso with Spectre.

**ESE 5720 — Analog Integrated Circuits, University of Pennsylvania (Fall 2026)**
Teodora Marinova · Taarana Jammula

---

## Result

The optimized design meets all eight specifications inside a 3 mW budget, with a **17× margin on
gain-bandwidth** and a **12× margin on 3-dB bandwidth**.

| Specification | Requirement | Baseline design | Optimized design |
|---|---|---|---|
| DC gain | ≥ 60 dB | 71.18 dB | **62.80 dB** |
| Gain-bandwidth product | ≥ 20 MHz | 19.56 MHz ✗ | **342.7 MHz** |
| 3-dB bandwidth | ≥ 20 kHz | 5.84 kHz ✗ | **238.4 kHz** |
| Phase margin | ≥ 60° | 60.01° | **62.55°** |
| Slew rate | ≥ 25 V/µs | 23.5 V/µs ✗ | **70.2 V/µs** |
| CMRR | ≥ 60 dB | 66.42 dB | **70.15 dB** |
| Input common-mode range | ≥ 0.9 V | 1.017 V | **0.954 V** |
| Power | ≤ 3 mW | 1.01 mW | **2.86 mW** |

All figures are simulated on the 180 nm GPDK process at $V_{DD}$ = 1.8 V driving a 10 pF load.

![Optimized design schematic](figures/opamp_C/opamp_C.png)

*Final design: PMOS input pair, NMOS second stage, and an NMOS nulling transistor biased in
triode in series with the 1.45 pF compensation capacitor.*

![Open-loop gain and phase](figures/opamp_C/opamp_C_ac_plot.png)

*Open-loop response: 62.80 dB DC gain, 342.7 MHz unity-gain frequency, 62.55° phase margin.*

---

## The engineering problem

The specification set looks like eight independent targets. It isn't. For a dominant-pole
amplifier,

$$f_{3dB} = \frac{GB}{A_v}$$

and at the minimum values $60\ \text{dB} \times 20\ \text{kHz} = 20\ \text{MHz}$ — exactly the
gain-bandwidth floor. **Gain above the specification is a liability, not margin.** Every extra dB
of DC gain divides the 3-dB bandwidth by the same factor.

The baseline design demonstrates this directly. Sized by the textbook procedure, it came in with
71 dB of gain — 11 dB *better* than required — and missed the 3-dB bandwidth by a factor of 3.4
as a direct consequence. Recognizing that coupling is what drove every decision in the
optimization.

---

## Approach

### 1. Baseline (Part A)

Sized using the design procedure from Allen & Holberg, *CMOS Analog Circuit Design*, working from
the specifications to device dimensions in nine steps: compensation capacitor from the phase
margin, tail current from the slew rate, $W/L$ ratios from the ICMR budget and gain-bandwidth,
then the output stage from the pole placement and the mirror balance condition

$$\frac{S_6}{S_4} = \frac{2S_7}{S_5}$$

Fully characterized across six testbenches. Five of eight specifications met.

### 2. Optimization (Part B)

Three changes, each addressing one structural limit:

**Nulling resistor.** The compensation capacitor creates a right-half-plane zero at
$z_1 = g_{m6}/C_c$, which boosts magnitude while lagging phase — the worst combination near
crossover. A resistance in series with $C_c$ moves it into the left half plane and places it on
the output pole, where the two cancel:

$$R_z = \frac{1}{g_{m6}} + \frac{1}{p_2 C_c}$$

Implemented as an NMOS biased in triode, not a passive resistor. This removed the constraint
tying $g_{m6}$ to $g_{m1}$ and freed $C_c$ to shrink.

**Device-type swap.** PMOS input pair, NMOS second stage. Since
$\mu_n/\mu_p \approx 4.7$, an NMOS output device delivers the same transconductance at a fraction
of the width — and therefore a fraction of the gate capacitance that had been setting the output
pole and holding $C_c$ at 2.5 pF. The compensation capacitor fell to 1.45 pF, and since
$GB = g_{m1}/C_c$, this accounts for most of the bandwidth gain.

**Full power budget.** 2.86 mW of the 3 mW limit, with the split between stages chosen to trade
phase margin against input range.

---

## What the simulation taught that the model didn't

The handout's first-order parameters are accurate in some places and badly off in others, and the
project is largely an exercise in knowing which is which.

| Quantity | First-order model | Simulation | Error |
|---|---|---|---|
| Power | 1.03 mW | 1.01 mW | **2%** |
| CMRR | 67.8 dB | 66.42 dB | **1.3 dB** |
| Phase margin (with $C_{gs6}$) | 59.5° | 60.01° | **0.5°** |
| DC gain | 61.7 dB | 71.18 dB | **9.5 dB** |
| $g_{m1}$ | 565.5 µS | 425.4 µS | **25%** |

The model is reliable where it only has to count currents through mirror ratios, and loses
accuracy wherever a device parameter enters — $\lambda = 0.1/L$ understates output resistance by
roughly 1.9× per stage, and the square law overestimates transconductance by 25–48% at short
channel lengths.

Re-evaluating the same design equations at the **simulated operating point** instead of the
square-law values predicted the optimized design to within 0.1 dB of gain, 1% of unity-gain
frequency, 1.3° of phase margin and 2.6 dB of CMRR. That hybrid approach — textbook equations,
extracted small-signal parameters — is the method the project actually validates.

---

## Measurement methodology

| Testbench | Analysis | Metric |
|---|---|---|
| `tb_dc` | DC operating point | Saturation check, branch currents, $P = V_{DD}I_{DD}$ |
| `tb_ac` | AC, 1 Hz → 10 GHz | $A_v$, $f_{3dB}$, GBW, PM = 180° + ∠ at 0 dB |
| `tb_icmr` | AC vs. swept $V_{cm}$ at 10 Hz | Range over which $A_{vd} \geq$ 60 dB |
| `tb_cmrr` | AC, differential and common drive | $\text{CMRR} = A_{vd} - A_{cm}$ at DC |
| `tb_slew` | Transient, unity-gain buffer | 10%–90% slope, worse of both edges |

Slew rate is reported as the **slower** edge. ICMR is defined as the span over which differential
gain holds above the 60 dB specification, which couples it to the gain margin — a subtlety that
cost the baseline design most of its input range.

### Simulated results, optimized design

| | |
|---|---|
| ![DC operating point](figures/opamp_C/opamp_C_dc_annotated_schem.png) | ![ICMR sweep](figures/opamp_C/opamp_C_icmr_plot.png) |
| Annotated DC operating point — all devices in saturation, 1.591 mA total | Differential gain vs. $V_{cm}$ — 0.954 V above the 60 dB threshold |
| ![CMRR](figures/opamp_C/opamp_C_cmrr_plot.png) | ![Slew rate](figures/opamp_C/opamp_C_slew_plot.png) |
| Differential and common-mode gain — 70.15 dB rejection at DC | Unity-gain buffer step response — 70.2 V/µs on the limiting edge |

---

## Repository contents

```
.                       Cadence library (OpenAccess), repo root
├── opamp_A/            Baseline two-stage, L = 0.54 µm, Cc = 3 pF
├── opamp_B/            Intermediate optimization, nulling resistor, Cc = 2.5 pF
├── opamp_C/            Final design, PMOS input / NMOS output, Cc = 1.45 pF
├── opamp_A_tb_*/       Baseline testbenches: dc, ac, icmr, cmrr_dm, cmrr_cm, slew
├── opamp_C_tb_*/       Optimized testbenches, same six
└── figures/
    ├── opamp_A/        Baseline schematics and simulation results
    ├── opamp_B/        Intermediate design figures
    └── opamp_C/        Optimized design figures
```

**Process:** 180 nm GPDK · $\mu_nC_{ox}$ = 400 µA/V², $\mu_pC_{ox}$ = 85 µA/V²,
$|V_{t0}|$ = 0.45 V, $C_{ox}$ = 8.42 fF/µm²
**Constraints:** $V_{DD}$ = 1.8 V, $C_L$ = 10 pF, $C_c \leq$ 5 pF, $I_{ref} \leq$ 60 µA,
$P \leq$ 3 mW

---

## Tools

Cadence Virtuoso IC618 · Spectre · 180 nm GPDK · ADE L

## References

- P. E. Allen and D. R. Holberg, *CMOS Analog Circuit Design*, 3rd ed. — design procedure,
  nulling resistor
- T. C. Carusone, D. Johns and K. Martin, *Analog Integrated Circuit Design*, 2nd ed. — device
  equations, output-stage topology
- B. Razavi, *Design of Analog CMOS Integrated Circuits*, 2nd ed. — current-mirror pole-zero pair
- 
