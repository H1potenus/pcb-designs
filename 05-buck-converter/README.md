# 5 V Buck Converter (LM2576)

A switching step-down regulator: **7–40 V in → 5 V out**, up to 3 A.
Compared with a linear 7805, the extra voltage is not burned as heat, so efficiency stays high even with a large input-output difference.

| 3D view | PCB layout |
|---|---|
| ![3D](images/pcb_3d.png) | ![Layout](images/pcb_layout.png) |

![Schematic](images/schematic.png)

## How it works

1. **U1 (LM2576-5)** switches its internal transistor at ~52 kHz.
2. While the switch is ON, current flows through **L1 (100 µH)** to the load and stores energy in the inductor.
3. While it is OFF, the inductor keeps the current flowing through the Schottky diode **D1 (1N5822)**.
4. **C3 (1000 µF)** smooths the output; **C1 (100 µF)** decouples the input.
5. The **FB** pin senses the output and adjusts the duty cycle to keep it at 5 V.

PCB notes: the input capacitor, diode and inductor are placed close to the IC to keep the high-current switching loop short.

## Parts

LM2576T-5 (TO-220-5) · 100 µH toroid · 1N5822 · 100 µF · 1000 µF

## Files

- `kicad/` – schematic and PCB
- `proteus/buck_converter.pdsprj` – simulation
