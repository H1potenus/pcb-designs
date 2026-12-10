# Schmitt Trigger – Comparator with Hysteresis

An op-amp comparator with **positive feedback**, which gives it two switching thresholds.
A slow or noisy input therefore produces a clean square wave instead of chattering around a single threshold.

| 3D view | PCB layout |
|---|---|
| ![3D](images/pcb_3d.png) | ![Layout](images/pcb_layout.png) |

![Schematic](images/schematic.png)

## How it works

- The input signal (10 V AC) goes to the **inverting** input of **U1 (LM741)**.
- **R1 / R2** feed half of the output back to the **non-inverting** input.
- With a ±10 V supply the output saturates near ±Vsat, so the thresholds are

  `V_TH = ± Vsat · R2 / (R1 + R2) ≈ ± Vsat / 2`

- The output switches low only when the input rises above `+V_TH`, and high again only when it falls below `−V_TH`.
  The gap between them (the hysteresis) is what rejects noise.

## Parts

LM741 · 2× 10 kΩ · screw terminals for ±10 V, GND and signal input

## Files

- `kicad/` – schematic and PCB
- `proteus/schmitt_trigger.pdsprj` – simulation with input/output waveforms
