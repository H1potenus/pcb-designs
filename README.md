# PCB Design Practice

Five small analog and power-electronics boards, each taken from idea to **simulation (Proteus)**, **schematic** and **two-layer PCB layout (KiCad)**.

![PWM motor controller, 3D view](01-pwm-motor-controller/images/pcb_3d.png)

| # | Project | Key parts | What it shows |
|---|---|---|---|
| 01 | [555 PWM Motor Speed Controller](01-pwm-motor-controller) | ICM7555, IRF3205 | Astable 555 with diode steering, low-side MOSFET switching, flyback protection |
| 02 | [555 PWM LED Dimmer](02-pwm-led-dimmer) | ICM7555, IRF3205, 4× LED | Same PWM core driving an LED array |
| 03 | [Schmitt Trigger (Comparator with Hysteresis)](03-schmitt-trigger) | LM741 | Positive feedback, two switching thresholds, noise immunity |
| 04 | [Analog Temperature Controller](04-analog-temperature-controller) | LM35, LM741, IRLZ44N | Sensor + comparator + adjustable set point, switches a fan motor |
| 05 | [5 V Buck Converter](05-buck-converter) | LM2576-5, 100 µH | Switching step-down regulator, 7–40 V in → 5 V out |

## Tools

- **KiCad** – schematic capture, PCB layout, 3D view
- **Proteus** – circuit simulation (oscilloscope, voltmeters, motor/LED behaviour)

## Repository layout

```
0X-project-name/
├── kicad/      KiCad project (.kicad_pro, .kicad_sch, .kicad_pcb)
├── proteus/    Proteus simulation (.pdsprj)
├── images/     schematic, PCB layout and 3D render
└── README.md   how the circuit works
```

Open the `.kicad_pro` file with KiCad 8 or newer, and the `.pdsprj` file with Proteus 8.
