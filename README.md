# TINA-TI Circuit Design

Transistor circuit simulations built in **TINA-TI** (DesignSoft TINA 9.3, Texas Instruments edition). The repository holds three schematics covering the basics of discrete transistor work: a BJT amplifier, BJT output characteristics, and power-MOSFET characteristics.

**Author:** Md. Mahmud Hossain

---

## Circuits

| File | Circuit | Key device | What it shows |
|------|---------|------------|---------------|
| [`Hossain_269.TSC`](Hossain_269.TSC) | Common-emitter amplifier | BC548 (NPN BJT) | Small-signal voltage gain of a biased single-stage amplifier |
| [`Hossain__269.TSC`](Hossain__269.TSC) | BJT output characteristics | BC547 (NPN BJT) | Collector current I<sub>C</sub> vs. collector-emitter voltage V<sub>CE</sub> |
| [`Hossain___269.TSC`](Hossain___269.TSC) | MOSFET characteristics | IRF340 (N-channel power MOSFET) | Drain current I<sub>D</sub> vs. V<sub>DS</sub> and V<sub>GS</sub> |

### 1. Common-emitter amplifier (`Hossain_269.TSC`)

A classic single-transistor voltage amplifier.

- **Transistor:** BC548 NPN, TO-92
- **Supply:** 9 V battery
- **Biasing:** resistor network setting the DC operating point (Q-point)
- **Coupling / bypass:** three capacitors (input coupling, output coupling, emitter bypass)
- **Input:** signal generator (`Input`)
- **Output:** voltmeter probe (`Output`)

Run a **Transient** analysis to compare the input and output waveforms, or an **AC** analysis to see the gain and frequency response.

### 2. BJT output characteristics (`Hossain__269.TSC`)

A test circuit for plotting the family of output curves of an NPN transistor.

- **Transistor:** BC547 NPN, TO-92
- **Base drive:** current source (I<sub>B</sub>)
- **Collector supply:** 9 V source labelled `Vce`
- **Measurement:** ammeter in the collector path (I<sub>C</sub>)

Use a **DC transfer characteristic** sweep of `Vce`, with I<sub>B</sub> stepped as a parameter, to get the I<sub>C</sub>–V<sub>CE</sub> curves and see the cut-off, active and saturation regions.

### 3. MOSFET characteristics (`Hossain___269.TSC`)

A test circuit for an N-channel enhancement-mode power MOSFET.

- **Transistor:** IRF340, TO-204AA (SPICE Level-3 model)
- **Gate supply:** source labelled `VGS`
- **Drain supply:** source labelled `VDS`
- **Measurement:** ammeter in the drain path (I<sub>D</sub>)

Sweep `VDS` with `VGS` stepped to get the **output (drain) characteristics**, or sweep `VGS` at a fixed `VDS` to get the **transfer characteristic** and estimate the threshold voltage.

---

## Getting started

### Requirements

- [TINA-TI](https://www.ti.com/tool/TINA-TI) (free from Texas Instruments, Windows), or a full version of DesignSoft TINA 9.3 or later.

### Opening a circuit

1. Clone or download the repository:
   ```bash
   git clone https://github.com/mmhriad/Electronic-Circuit-Design.git
   ```
2. Open TINA-TI and choose **File → Open**.
3. Select one of the `.TSC` files.
4. Pick an analysis from the **Analysis** menu (DC, AC, or Transient) and run it.

> **Tip:** Component values can be changed by double-clicking any part in the schematic. Try changing the bias resistors in the amplifier and see how the Q-point and gain shift.

---

## Repository structure

```
Electronic-Circuit-Design/
├── Hossain_269.TSC     # BC548 common-emitter amplifier
├── Hossain__269.TSC    # BC547 output characteristics (Ic vs Vce)
├── Hossain___269.TSC   # IRF340 MOSFET characteristics (Id vs Vds/Vgs)
└── README.md
```

---

## Topics covered

- BJT biasing and DC operating point
- Small-signal amplification with a common-emitter stage
- BJT operating regions: cut-off, active, saturation
- MOSFET operating regions: cut-off, ohmic (triode), saturation
- Using DC sweeps, AC analysis, and transient analysis in TINA

---

## License

No license has been chosen yet. Until one is added, all rights are reserved by the author. If you want others to reuse these files, consider adding a license such as [MIT](https://choosealicense.com/licenses/mit/).
