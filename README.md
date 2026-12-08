# STM32 Evaporator Controller

A custom carrier PCB for an evaporator control system, built around the **STM32 NUCLEO-G474RE** development board. The board plugs onto the Nucleo's Morpho/Arduino headers. It connects the stepper drivers, pressure regulator, heater SSR, limit switches, display and thermocouple amplifier.

> **Status:** Early design stage. The pin assignment is done; schematic capture and PCB layout are in progress.

## System overview

```
                            ┌─────────────────────┐
  2× TMC2100 ◄─STEP/DIR/EN──┤                     ├──I2C──► 20×4 LCD
  (stepper motors)          │                     │
                            │   NUCLEO-G474RE     ├──SPI──► MAX31856 (thermocouple)
  4× limit switches ──EXTI─►┤   (STM32G474RET6)   │
                            │                     ├──GPIO─► 2-ch SSR (heater)
  ITV1000 ◄─DAC (+op-amp)───┤                     │
  ITV1000 ──ADC (divider)──►┤                     │
                            └─────────────────────┘
```

| # | Component | Function | Interface |
|---|-----------|----------|-----------|
| 1–2 | Watterott SilentStepStick **TMC2100** ×2 | Stepper motor drivers (24 V) | STEP (timer), DIR, EN |
| – | Sanyo Denki **103H5205-0440** ×2 | 42 mm 1.8° stepper motors | Driven by the TMC2100s |
| 3 | SMC **ITV1030-211BS5** | Electro-pneumatic pressure regulator, 0.005–0.5 MPa | DAC setpoint (0–5 V), ADC monitor (1–5 V) |
| 4 | 2-channel **SSR** | Heater / load switching | GPIO / timer |
| 5 | Microswitch ×4 | Limit / home switches | GPIO with EXTI |
| 6 | **20×4 LCD** (I2C) | User display | I2C |
| 7 | **MAX31856** | Thermocouple-to-digital converter | SPI + DRDY + FAULT |

## Pin assignment

See [`Evaporator_project_parts_list.csv`](Evaporator_project_parts_list.csv) for the full table with notes.

| Function | STM32 pin | Peripheral |
|----------|-----------|------------|
| Motor 1 STEP / DIR / EN | PA8 / PA9 / PA10 | TIM1_CH1 / GPIO / GPIO |
| Motor 2 STEP / DIR / EN | PC6 / PC7 / PB10 | TIM8_CH1 / GPIO / GPIO |
| ITV1000 setpoint | PA4 | DAC1_OUT1 → op-amp |
| ITV1000 monitor | PA0 | ADC1_IN1 ← divider |
| SSR CH1 / CH2 | PB4 / PB5 | TIM3_CH1 / TIM3_CH2 |
| Limit SW1–SW4 | PC10 / PC11 / PC12 / PA15 | EXTI10 / 11 / 12 / 15 |
| LCD SCL / SDA | PC8 / PC9 | I2C3 |
| MAX31856 SCK / SDI / SDO / CS | PB13 / PB15 / PB14 / PB12 | SPI2 + GPIO |
| MAX31856 DRDY / FAULT | PB1 / PB2 | EXTI1 / EXTI2 |

**Reserved by the Nucleo (do not use):** PA2/PA3 (ST-LINK VCP), PA5 (LED LD2), PC13 (user button), PA13/PA14/PB3 (SWD), PC14/PC15/PF0/PF1 (crystals), PB8 (BOOT0).

## Design notes

- **Stepper wiring:** The 103H5205-0440 is a 6-wire unipolar motor driven in bipolar mode. Use connector pins 2–3 (coil A) and 5–4 (coil B), and leave the centre taps (pins 1 and 6) unconnected. Limit the driver current to about 0.85 A.
- **TMC2100 configuration:** CFG0–CFG5 are set in hardware with jumpers or solder pads (GND / open / VIO). VIO = 3.3 V. Each EN pin has a 10 kΩ pull-up so the drivers stay disabled during MCU reset.
- **ITV1030-211BS5:** 24 VDC supply, 0–5 V setpoint input (~6.5 kΩ), 1–5 V pressure monitor output (1 V = 0, 5 V = 0.5 MPa). The DAC only outputs 0–3.3 V, so a non-inverting op-amp stage with a gain of ×1.52 scales it to 0–5 V. The monitor output is scaled to 0.59–2.96 V with a 47k/68k divider, which keeps the load above SMC's 100 kΩ minimum. Wiring: brown = +24 V, white = setpoint, blue = GND, black = monitor.
- **Limit switches:** These switch to GND with pull-ups and an RC debounce filter. Each switch has its own EXTI line.
- **Power:** 24 V external supply for the motors and the ITV1000. The Nucleo provides 5 V (LCD, SSR, MAX31856) and 3.3 V (driver logic). All grounds are common.

## Repository structure

```
├── Evaporator_project_parts_list.csv   # Component pin list & MCU pin assignment
├── datasheet/                          # Stepper motor and TMC2100 datasheets
├── mb1367_bdp/                         # ST reference design for NUCLEO-64 (MB1367), Altium + KiCad import
└── stm32-evaporator/                   # KiCad project (schematic & PCB)
    └── footprint/NUCLEO-G474RE/        # Project-local symbol & footprint library
```

## Getting started

1. Install [KiCad 10](https://www.kicad.org/) or later.
2. Clone the repository and open `stm32-evaporator/stm32-evaporator.kicad_pro`.
3. The NUCLEO-G474RE symbol and footprint libraries load automatically through the project-local `sym-lib-table` and `fp-lib-table`.

## Roadmap

- [x] Component list and MCU pin assignment
- [x] Confirm ITV part number (ITV1030-211BS5)
- [ ] Confirm SSR, LCD and MAX31856 module part numbers
- [ ] Schematic capture
- [ ] PCB layout
- [ ] Firmware (STM32CubeIDE / HAL)

## References

- [NUCLEO-G474RE user manual (UM2505)](https://www.st.com/resource/en/user_manual/um2505-stm32g4-nucleo64-boards-mb1367-stmicroelectronics.pdf)
- [STM32G474RE datasheet](https://www.st.com/resource/en/datasheet/stm32g474re.pdf)
- [TMC2100 SilentStepStick](datasheet/SilentStepStick-TMC2100_v20.pdf)
- [Sanyo Denki 103H5205-0440](datasheet/103H5205-0440.pdf)
- [MAX31856 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX31856.pdf)

The `mb1367_bdp/` files are © STMicroelectronics and are covered by the [ST Open Platform License Agreement](https://www.st.com/opla).

## License

[MIT](LICENSE) © 2026 Syauqi Alias
