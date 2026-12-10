# Analog Temperature Controller

Turns a fan (DC motor) on when the temperature goes above an adjustable set point – no microcontroller, only analog parts.

| 3D view | PCB layout |
|---|---|
| ![3D](images/pcb_3d.png) | ![Layout](images/pcb_layout.png) |

![Schematic](images/schematic.png)

## How it works

1. **U1 (LM35)** outputs **10 mV/°C** (e.g. 250 mV at 25 °C).
2. **R1 – RV1 – R2** form a voltage divider that sets the **reference (set point)**; RV1 fine-tunes it.
3. **U2 (LM741)** compares the two: sensor on the + input, set point on the − input.
4. When the temperature is above the set point the op-amp output goes high and turns on **Q1 (IRLZ44N, logic-level MOSFET)**, which runs the motor.
5. **D1 (1N4007)** protects the MOSFET from the motor's back-EMF.

## Parts

LM35 · LM741 (socketed) · IRLZ44N · 1N4007 · 33 kΩ · 820 Ω · 1 kΩ trimmer · 2-pin terminals for power and motor

## Files

- `kicad/` – schematic and PCB
- `proteus/analog_temperature_controller.pdsprj` – simulation
