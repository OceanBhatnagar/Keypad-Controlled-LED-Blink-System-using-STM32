<div align="center">

# Keypad-Controlled LED Blink System (STM32)

**Bare-metal STM32F410RB firmware using direct register manipulation to scan a 4x4 matrix keypad and drive progressive multi-LED blink patterns.**

![MCU](https://img.shields.io/badge/MCU-STM32F410RB_Nucleo-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![Language](https://img.shields.io/badge/Language-Bare--Metal_C-00599C?style=for-the-badge&logo=c&logoColor=white)
![IDE](https://img.shields.io/badge/IDE-STM32CubeIDE-2B5B84?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

[Overview](#overview) • [Hardware Demo](#hardware-demo) • [Architecture](#architecture) • [Pinout & Registers](#pinout--registers) • [Key Mapping](#key-to-led-mapping) • [Setup & Flash](#setup--flash)

</div>

---

## Overview

This project implements a bare-metal **4x4 matrix keypad-controlled LED blink system** on an **STM32 Nucleo (STM32F410RB)** board without using STM32 HAL or CMSIS peripheral wrappers. All peripheral clock enables, GPIO mode selections, internal pull-up resistors, input reads, and output drives in [`main.c`](main.c) are configured directly via memory-mapped `uint32_t volatile *const` register pointers.

Active-low row scanning detects button presses on the matrix keypad and triggers cumulative blink sequences across **5 breadboard LEDs** (`1` through `5` LEDs lit in sequence) plus a dedicated **all-LEDs-off** key action.

### At-a-Glance Specifications

| Parameter | Specification (from [`main.c`](main.c) & Board Setup) |
| :--- | :--- |
| **Target Board / MCU** | STM32 Nucleo-F410RB (`STM32F410RB`) |
| **Programming Style** | Bare-metal C (`<stdint.h>`, direct register pointers, no HAL) |
| **Peripheral Clocks Enabled** | `GPIOA` (bit 0) & `GPIOB` (bit 1) via `RCC_AHB1ENR` (`0x40023830`) |
| **Keypad Interface** | 4x4 Matrix Keypad — 4 row outputs (`PB10`, `PB9`, `PB5`, `PB6`), 4 column inputs with internal pull-ups (`PA0`, `PA1`, `PA4`, `PB0`) |
| **LED Outputs** | 5 LEDs on `GPIOA` (`PA9`, `PA5`, `PA10`, `PA7`, `PA6`) |
| **Debounce & Blink Timing** | Software busy-wait loops (`300,000` iterations in `delay()`, `600,000` iterations hold) |
| **Toolchain** | STM32CubeIDE |

---

## Hardware Demo

<div align="center">
  <img src="Project%20Photograph/Project%20Photograph.jpg" alt="STM32 Nucleo-F410RB connected to 4x4 matrix keypad and 5 illuminated breadboard LEDs" width="480" />
  <br />
  <sub><em>Hardware prototype on breadboard: pressing key 5 (Row 2, Column 2) illuminates all 5 LEDs.</em></sub>
</div>

---

## Architecture

The firmware initializes `GPIOA` and `GPIOB` clocks, configures keypad row and LED pins as push-pull outputs, enables internal pull-ups on the keypad column inputs, and continuously scans rows by pulling target rows `LOW` and polling `GPIOA_IDR`.

```mermaid
flowchart TB
    Start(["Reset / main()"]) --> Clock["Enable GPIOA & GPIOB Clocks (RCC 0x40023830 bits 0..1)"]
    Clock --> Mode["Clear & Set MODER: 4 Rows + 5 LEDs Output, 4 Cols Input"]
    Mode --> Pullup["Enable Internal Pull-Ups on Cols (PA0, PA1, PA4, PB0)"]
    Pullup --> RowsHigh["Drive All Keypad Rows HIGH (PB10, PB9, PB5, PB6)"]

    RowsHigh --> ScanR1["Pull Row 1 LOW (PB10 = 0)"]
    ScanR1 --> CheckR1{"Column LOW on PA0 / PA1 / PA4?"}
    CheckR1 -- "PA0 = 0" --> L1["delay() -> Blink 1 LED (PA9)"]
    CheckR1 -- "PA1 = 0" --> L2["delay() -> Blink 2 LEDs (PA9, PA5)"]
    CheckR1 -- "PA4 = 0" --> L3["delay() -> Blink 3 LEDs (PA9, PA5, PA10)"]
    CheckR1 -- "None" --> ScanR2["Pull Row 2 LOW (PB9 = 0)"]

    L1 --> ScanR2
    L2 --> ScanR2
    L3 --> ScanR2

    ScanR2 --> CheckR2{"Column LOW on PA0 / PA1?"}
    CheckR2 -- "PA0 = 0" --> L4["delay() -> Blink 4 LEDs (PA9, PA5, PA10, PA7)"]
    CheckR2 -- "PA1 = 0" --> L5["delay() -> Blink 5 LEDs (PA9, PA5, PA10, PA7, PA6)"]
    CheckR2 -- "None" --> ScanOff["Pull Row PB6 LOW (PB6 = 0)"]

    L4 --> ScanOff
    L5 --> ScanOff

    ScanOff --> CheckOff{"PA0 = 0?"}
    CheckOff -- "Yes" --> AllOff["delay() -> Clear All 5 LEDs"]
    CheckOff -- "No" --> RowsHigh
    AllOff --> RowsHigh
```

---

## Pinout & Registers

### Memory-Mapped Registers Used in [`main.c`](main.c)

| Pointer Name in `main.c` | Register | Address | Purpose |
| :--- | :--- | :--- | :--- |
| `RCC` | `RCC_AHB1ENR` | `0x40023830` | Enables `GPIOA` (`1<<0`) and `GPIOB` (`1<<1`) clocks |
| `GPIOA_MODE` | `GPIOA_MODER` | `0x40020000` | Sets `PA5`, `PA6`, `PA7`, `PA9`, `PA10` as outputs; `PA0`, `PA1`, `PA4` as inputs |
| `GPIOA_PULLUP` | `GPIOA_PUPDR` | `0x4002000C` | Enables internal pull-up resistors (`01`) on `PA0`, `PA1`, `PA4` |
| `IDRA` | `GPIOA_IDR` | `0x40020010` | Reads active-low column states (`PA0`, `PA1`, `PA4`) |
| `ODR_A` | `GPIOA_ODR` | `0x40020014` | Drives the 5 LED output pins HIGH/LOW |
| `GPIOB_MODE` | `GPIOB_MODER` | `0x40020400` | Sets `PB5`, `PB6`, `PB9`, `PB10` as outputs; `PB0` as input |
| `GPIOB_PULLUP` | `GPIOB_PUPDR` | `0x4002040C` | Enables internal pull-up resistor (`01`) on `PB0` |
| `ODR_B` | `GPIOB_ODR` | `0x40020414` | Drives keypad row pins HIGH/LOW during matrix scan |

### GPIO Pin Allocation

| Subsystem | Pin | Direction | Pull Config | Role in Firmware |
| :--- | :--- | :--- | :--- | :--- |
| **Keypad Row 1** | `PB10` | Output | — | Driven `LOW` first in scan loop (`R1`) |
| **Keypad Row 2** | `PB9` | Output | — | Driven `LOW` second in scan loop (`R2`) |
| **Keypad Row 3** | `PB5` | Output | — | Initialized HIGH (`ODR_B`), reserved for Row 3 expansion |
| **Keypad Row 4** | `PB6` | Output | — | Driven `LOW` for All-LED-Off check |
| **Keypad Col 1** | `PA0` | Input | Pull-Up | Polled via `IDRA & (1<<0)` |
| **Keypad Col 2** | `PA1` | Input | Pull-Up | Polled via `IDRA & (1<<1)` |
| **Keypad Col 3** | `PA4` | Input | Pull-Up | Polled via `IDRA & (1<<4)` |
| **Keypad Col 4** | `PB0` | Input | Pull-Up | Configured as input with pull-up, reserved for Col 4 expansion |
| **LED 1** | `PA9` | Output | — | 1st LED in cumulative blink sequence |
| **LED 2** | `PA5` | Output | — | 2nd LED in cumulative blink sequence |
| **LED 3** | `PA10` | Output | — | 3rd LED in cumulative blink sequence |
| **LED 4** | `PA7` | Output | — | 4th LED in cumulative blink sequence |
| **LED 5** | `PA6` | Output | — | 5th LED in cumulative blink sequence |

---

## Key-to-LED Mapping

| Active Row (`LOW`) | Active Column (`LOW`) | Action | Active LEDs Driven (`ODR_A`) |
| :--- | :--- | :--- | :--- |
| `PB10` (`R1`) | `PA0` (`C1`) | Blink **1 LED** | `PA9` |
| `PB10` (`R1`) | `PA1` (`C2`) | Blink **2 LEDs** | `PA9`, `PA5` |
| `PB10` (`R1`) | `PA4` (`C3`) | Blink **3 LEDs** | `PA9`, `PA5`, `PA10` |
| `PB9` (`R2`) | `PA0` (`C1`) | Blink **4 LEDs** | `PA9`, `PA5`, `PA10`, `PA7` |
| `PB9` (`R2`) | `PA1` (`C2`) | Blink **5 LEDs** | `PA9`, `PA5`, `PA10`, `PA7`, `PA6` |
| `PB6` (`R4`) | `PA0` (`C1`) | **All LEDs OFF** | Clears `PA9`, `PA5`, `PA10`, `PA7`, `PA6` |

---

## Repository Structure

```text
Keypad-Controlled-LED-Blink-System-using-STM32/
├── Project Photograph/
│   └── Project Photograph.jpg   # Hardware prototype on Nucleo-F410RB & breadboard
├── .gitignore                   # STM32CubeIDE build & workspace ignore rules
├── LICENSE                      # MIT License
├── main.c                       # Bare-metal STM32F410RB keypad scan & LED control firmware
└── README.md                    # Project documentation
```

---

## Setup & Flash

### Hardware Wiring
1. Connect the 4 keypad row lines to `PB10`, `PB9`, `PB5`, and `PB6` on the **STM32 Nucleo-F410RB**.
2. Connect the 4 keypad column lines to `PA0`, `PA1`, `PA4`, and `PB0` (internal pull-ups are enabled in software; no external pull-ups required).
3. Wire 5 LEDs (with appropriate current-limiting resistors to `GND`) to `PA9`, `PA5`, `PA10`, `PA7`, and `PA6`.

### Building & Flashing with STM32CubeIDE
1. Open **STM32CubeIDE** and create a new **STM32 Project** targeting `STM32F410RB` (`Targeted Project Type: Empty` or standard C project).
2. Replace the generated `Src/main.c` contents with [`main.c`](main.c) from this repository.
3. Connect the Nucleo board over USB (on-board **ST-LINK**).
4. Click **Project → Build Project**, then **Run → Debug** (or **Run**) to flash the firmware onto the MCU.

---

## Engineering Highlights & Roadmap

### Highlights
- **Zero-HAL Bare-Metal Control**: Direct manipulation of `RCC_AHB1ENR`, `GPIOx_MODER`, `GPIOx_PUPDR`, `GPIOx_IDR`, and `GPIOx_ODR` builds a clear understanding of STM32F4 memory-mapped I/O.
- **Internal Pull-Up Utilization**: Eliminates external pull-up resistors on keypad column inputs via `GPIOA_PUPDR` and `GPIOB_PUPDR`.

### Planned Enhancements
- **Row Isolation During Scan**: Set `PB10` back `HIGH` before driving `PB9` `LOW` (and `PB9` back `HIGH` before `PB6`) to prevent simultaneous multi-row low states within a single loop pass.
- **Full 16-Key Matrix Decoding**: Add polling for `PB0` (`GPIOB_IDR`) and scanning for `PB5` (`R3`) to map all 16 keys of the 4x4 keypad.
- **Hardware Timer Delays**: Replace blocking `for` loops with `SysTick` or an STM32 `TIM` peripheral for deterministic, non-blocking blink intervals.

---

<div align="center">
  <sub>Built by <strong>Ocean Bhatnagar</strong> • Licensed under the <a href="LICENSE">MIT License</a></sub>
</div>
