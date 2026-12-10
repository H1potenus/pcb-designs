# 555 PWM LED Dimmer

The same PWM core as the [motor controller](../01-pwm-motor-controller), built as an LED dimmer card: the potentiometer sets the brightness of four LEDs.

| 3D view | PCB layout |
|---|---|
| ![3D](images/pcb_3d.png) | ![Layout](images/pcb_layout.png) |

![Schematic](images/schematic.png)

## How it works

- **U1 (ICM7555)** generates a ~1.4 kHz PWM signal; **RV1** with the steering diodes **D1/D2** sets the duty cycle.
- **Q1 (IRF3205)** switches the LED array (**D4–D7**) on the low side; **R4** limits the LED current.
- The frequency is far above what the eye can see, so a higher duty cycle simply looks brighter.

## Parts

ICM7555 · IRF3205 · 100 kΩ pot · 2× 1N4148 · 1N5819 · 4× 3 mm LED · 1 kΩ, 2× 100 Ω, 100 kΩ · 2× 10 nF

## Files

- `kicad/` – schematic and PCB
- `proteus/pwm_led_dimmer.pdsprj` – simulation
