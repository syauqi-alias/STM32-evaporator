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

See [`Evaporator_project_parts_list.csv.xlsx`](Evaporator_project_parts_list.csv.xlsx) for the full table with notes, including each pin's I/O structure (FT / TT).

| Function | STM32 pin | Peripheral |
|----------|-----------|------------|
| Motor 1 STEP / DIR / EN | PA8 / PA9 / PA10 | TIM1_CH1 / GPIO / GPIO |
| Motor 2 STEP / DIR / EN | PC6 / PC7 / PB9 | TIM8_CH1 / GPIO / GPIO |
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
- **TMC2100 configuration:** CFG0–CFG5 are set in hardware with jumpers or solder pads (GND / open / VIO). The boards are the **5V variant**: VCC_IO and VCC share the +5V pin, so the logic runs at 5 V (a high needs ≥ 3.5 V). Feed it from the ~5.15 V rail, not the 5.5 V PSU output.
- **Driver logic levels:** STEP, DIR and EN use **open-drain** outputs with **4.7 kΩ pull-ups** to the ~5.15 V rail, with the internal pull-ups/pull-downs off. All six pins (PA8, PA9, PA10, PC6, PC7, PB9) are 5 V tolerant (FT). Driver 2 EN moved from PB10, which is TT_a (3.6 V only). The EN pull-ups keep the drivers disabled during MCU reset. A high level on PA9/PA10 enables UCPD dead-battery pull-downs on PB6/PB4, so set `UCPD1_DBDIS = 1` in firmware.
- **ITV1030-211BS5:** 24 VDC supply, 0–5 V setpoint input (~6.5 kΩ), 1–5 V pressure monitor output (1 V = 0, 5 V = 0.5 MPa). The DAC only outputs 0–3.3 V, so a non-inverting op-amp stage with a gain of ×1.51 (Rf 5.1k / Rg 10k) on the 5.5 V rail scales it to 0–5 V (TLV2471 or TLV2371, TBC). Disable the DAC output buffer. A 47–100 Ω isolation resistor in series with the output (feedback taken before it) keeps the op-amp stable with the cable capacitance; correct the resulting ~1.5 % DC error in firmware using the monitor. The monitor output is scaled to 0.59–2.96 V with a 47k/68k divider, which keeps the load above SMC's 100 kΩ minimum. Wiring: brown = +24 V, white = setpoint, blue = GND, black = monitor.
- **Limit switches:** Each switch pulls to GND and has its own EXTI line. Every switch gets the same network: a 10 kΩ pull-up to +3V3 on the switch side, a 10 kΩ series resistor to the pin, and 100 nF from the pin to GND. The press is seen after about 1.2 ms and the release after about 2.4 ms. The series resistor limits the contact current when the switch shorts the capacitor, and limits ESD current into the pin. Turn the internal pull-up/pull-down off, and keep a 10–20 ms firmware debounce/lockout after each EXTI. TBC: wire the switches normally closed (NC), so a broken wire reads as "limit hit"; check the switch contact rating, because the pull-up only gives ~0.33 mA wetting current (silver contacts may need a 1 kΩ pull-up).
- **LCD I2C (DFRobot DFR0154):** The PCA8574 backpack runs on 5 V, so SDA/SCL need ≥ 3.6 V for a high. Place footprints for 4.7 kΩ pull-ups to the ~5.15 V rail on PC8/PC9 (FT_f, 5 V tolerant), and fit them only if the backpack has none: measure SDA/SCL to VCC (2–10 kΩ = present). STM32 internal pull-ups off; 400 kHz max.
- **Power:** The external PSU has 24 V and adjustable 5 V outputs. 24 V feeds the motors and the ITV1000. The 5 V output is set to 5.5 V and powers the op-amp directly. A Schottky diode (1N5819 / SS14) drops it to about 5.15 V for the Nucleo's E5V input (spec 4.75–5.25 V), the TMC2100 logic and the pull-ups. The Nucleo's 5 V rail supplies the LCD, SSR and MAX31856 (whose outputs must be 3.3 V level, because PB14/PB1/PB2 are TT_a). All grounds are common.

## Repository structure

```
├── Evaporator_project_parts_list.csv.xlsx  # Component pin list & MCU pin assignment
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
