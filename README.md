# Convertor

A growing collection of DC-DC power converter material. For each converter, the repository provides a transient analysis derivation and an interactive simulation page. Buck, boost and flyback are covered so far, and more converters will be added over time.

Every simulation page is a single self-contained HTML file: no installation, no build step, no external libraries. Open a file in any modern browser and it runs locally.

## Contents

| File | What it is |
|------|-----------|
| [`Buck and Boost Converters_ Physical Understanding and Derivation 1.html`](./Buck%20and%20Boost%20Converters_%20Physical%20Understanding%20and%20Derivation%201.html) | An interactive page that builds the buck and boost converters from the behaviour of a single inductor, with live circuits, waveforms and self-check questions. |
| [`buck_converter_analyzer_with_capacitor_current.html`](./buck_converter_analyzer_with_capacitor_current.html) | A buck converter design calculator and transient simulator (averaged and switching models) with output voltage, inductor current and capacitor current plots. |
| [`Flyback Converter Analyzer 1.html`](./Flyback%20Converter%20Analyzer%201.html) | A switch-level simulator of an isolated flyback stage with an interactive schematic, design-from-specs calculator and scope-style waveforms. |
| [`Buck_Converter_Derivation.pdf`](./Buck_Converter_Derivation.pdf) | Derivation notes (5 pages): the averaged second-order model of the buck converter and its step response. |
| [`Flyback_Converter_Textbook_Style.pdf`](./Flyback_Converter_Textbook_Style.pdf) | Derivation notes (10 pages): the CCM flyback converter's second-order model, its Laplace-domain form and the inverse-Laplace response. |

---

## 1. Buck and Boost Converters — Physical Understanding and Derivation

An interactive power electronics page with an embedded simulation laboratory. Each converter is explained physically first — by following current and energy through both switching states — and then derived formally.

**Chapters**

1. The physics of the inductor (energy storage, volt-second balance, the capacitor as its dual)
2. Buck converter: physical operation
3. Buck converter: derivation
4. Boost converter: physical operation
5. Boost converter: derivation
6. Buck and boost compared
7. Laboratory: live circuits
8. Laboratory: waveforms
9. Exploring the duty cycle
10. Assumptions and limitations
11. Learning objectives
- R. Formula reference sheet

**Interactive features:** an inductor voltage/current explorer, animated live circuits for both switch states, waveform laboratory, a duty-cycle explorer, hover tooltips on terms, and "check your understanding" questions.

---

## 2. Buck Converter Analyzer

A design and transient-analysis tool for an open-loop, fixed-duty buck converter.

**Design calculator** — from Vin, Vo, Io, switching frequency, and inductor/voltage ripple targets it computes:

- Duty ratio `D = Vo / Vin`
- Inductor ripple `ΔIL = Io · r`
- Inductance `L = Vin · D · (1 − D) / (fs · ΔIL)`
- Capacitance `C = ΔIL / (8 · fs · ΔVo)`
- Equivalent load `R = Vo / Io` and peak inductor current

**Simulation** (RK4 numerical integration)

- **Averaged model** — continuous-time state equations:
  ```
  diL/dt = (D·Vin − Vo) / L
  dVo/dt = (iL − Vo/R) / C
  iC     = iL − Vo/R
  ```
- **Switching model** — Vin during ON, 0 V during OFF, ideal diode freewheeling with zero-current clamping (captures DCM).

**Outputs**

- Live schematic annotated with operating-point values
- Steady-state target, peak voltage, overshoot, peak time and settling time (1 / 2 / 5 % band)
- Plots of output voltage, inductor current and capacitor current with scroll-to-zoom, drag-to-pan and double-click reset
- Analytical second-order comparison: ωn, ζ, ωd, τ, analytical peak time and overshoot
- **Live mode** — re-simulates automatically as inputs change

---

## 3. Flyback Converter Analyzer

A switch-level simulation of an isolated flyback converter.

- **Interactive schematic** — primary side (Vin, MOSFET Q1, gate driver, RCD clamp, leakage inductance Lk), transformer T1 (magnetizing inductance Lm, turns ratio Np:Ns) and the galvanically isolated secondary. Hover any part to read its values; click it to edit them.
- **Switching model** — resolves every interval: on-time, leakage reset into the clamp, energy transfer and the discontinuous ring. An **averaged model** is also available.
- **Design from specifications** — enter input voltage, target output voltage, load, settling time, maximum overshoot, switching frequency and starting duty cycle; components are calculated, applied to the simulation and checked against the targets.
- **Metrics** — output voltage, conduction mode (CCM/DCM), efficiency and peak drain voltage.
- **Waveforms** — scope-style traces; click a waveform to see which parts conduct at that instant.
- **Analysis** — averaged second-order model and a side-by-side comparison of simulation against the model.

---

## 4. Derivation notes (PDF)

Companion documents that derive the analytical models the simulators compare against.

**Buck Converter: Averaged Second-Order Model** — `Buck_Converter_Derivation.pdf`

- Averages the inductor voltage over ON and OFF intervals: `vL,avg = D·Vin − Vo`
- Builds the averaged state equations for `iL` and `Vo` (CCM, ideal components, resistive load)
- Reduces them to standard second-order form (ωn, ζ) and derives the step response

**Flyback Converter: Complete Second-Order Derivation** — `Flyback_Converter_Textbook_Style.pdf`

- Averaged CCM model of the ideal flyback with turns ratio `n = Np/Ns`
- Second-order differential equation and its Laplace-domain expression
- Standard second-order parameters, partial-fraction expansion and the inverse-Laplace output-voltage response to a DC input step (underdamped case)

---

## Getting started

```bash
git clone https://github.com/AMOGH1711/convertor.git
cd convertor
```

Then open any `.html` file in Chrome, Edge, Firefox or Safari. No server or internet connection is needed. The `.pdf` derivation notes open in any PDF viewer or directly on GitHub.

## Assumptions and scope

- Converters are analysed open-loop (fixed duty cycle, no feedback controller).
- Components are ideal unless a tool states otherwise: no ESR, DCR or semiconductor losses in the buck tools.
- Analytical formulas assume continuous conduction mode (CCM) and a resistive load.
- Calculated values are starting points — always verify saturation current, ripple current ratings, ESR and thermal limits for real hardware.

## Tech

Plain HTML, CSS and JavaScript with `<canvas>` and inline SVG. No frameworks, dependencies or build tooling.
