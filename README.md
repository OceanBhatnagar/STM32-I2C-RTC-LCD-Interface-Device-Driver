<div align="center">

# STM32 I2C RTC & 16x2 LCD BSP Driver

**Custom STM32F410RB Board Support Package (BSP) drivers for a DS1307 Real-Time Clock and PCF8574-backed 16x2 LCD over isolated dual I2C buses.**

![MCU](https://img.shields.io/badge/MCU-STM32F410RB-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![HAL](https://img.shields.io/badge/Framework-STM32Cube_HAL-1B598E?style=for-the-badge)
![Buses](https://img.shields.io/badge/Buses-I2C1_400kHz_%7C_I2C2_100kHz-008080?style=for-the-badge)
![Peripherals](https://img.shields.io/badge/Devices-DS1307_RTC_%2B_16x2_LCD-2E7D32?style=for-the-badge)
![IDE](https://img.shields.io/badge/IDE-STM32CubeIDE-0F4C81?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)

[Overview](#overview) • [Hardware Setup](#hardware-setup) • [Architecture](#architecture) • [Pinout & Registers](#pinout--registers) • [Repository Structure](#repository-structure) • [Build & Flash](#build--flash)

</div>

---

## Overview

This repository implements bare-metal-friendly **Board Support Package (BSP)** device drivers on top of **STM32Cube HAL** for the **STM32F410RB** (`NUCLEO-F410RB`). Rather than sharing a single bus, the firmware isolates the two peripherals onto dedicated hardware I2C controllers—**`I2C1`** at `400 kHz` for the **PCF8574 + HD44780 16x2 LCD** and **`I2C2`** at `100 kHz` for the **DS1307 RTC**—with automatic power-loss detection, BCD conversion, and error-resilient display formatting.

### At-a-Glance Specifications

| Parameter | Specification |
| :--- | :--- |
| **Target MCU / Board** | `STM32F410RBTx` (`LQFP64`) on STMicroelectronics `NUCLEO-F410RB` |
| **System Clock (`SYSCLK`)** | `64 MHz` via HSI (`16 MHz`) + PLL (`PLLM=8, PLLN=64, PLLP=DIV2`); `HCLK=16 MHz`, `PCLK1=8 MHz` |
| **Display Interface (`I2C1`)** | `PB8` (`SCL`) / `PB9` (`SDA`), `400 kHz` Fast Mode, 7-bit address `0x27` (`0x4E` shifted) |
| **RTC Interface (`I2C2`)** | `PB10` (`SCL`) / `PB11` (`SDA`), `100 kHz` Standard Mode, 7-bit address `0x68` (`0xD0` shifted) |
| **LCD Protocol** | HD44780 4-bit nibble mode via PCF8574 I/O expander (`RS`, `RW`, `EN`, Backlight control) |
| **RTC Features** | `CH` (Clock Halt) bit recovery, BCD ↔ binary conversion, 12h/24h time & calendar structs |
| **Power-Loss Fallback** | Auto-initializes RTC to `12:30:00` (`24h`) and `16/01/26` (day `6`) if `year == 0` |
| **Fault Indication** | I2C read timeout (`100 ms`) returns `0xFF`, rendered as `"ER"` on the LCD |

---

## Hardware Setup

<div align="center">

| Bench Prototype (`NUCLEO-F410RB` + Breadboard + `DS1307` + `16x2 LCD`) | Live `16x2` LCD Output (`hh:mm:ss` & `dd/mm/yy`) |
| :---: | :---: |
| <img src="PROJECT%20PHOTOGRAPH.jpeg" alt="NUCLEO-F410RB connected to DS1307 RTC and 16x2 I2C LCD on breadboard" width="440"/> | <img src="RTC%20LCD%20PHOTOGRAPH.jpeg" alt="16x2 I2C LCD displaying live RTC time and date" width="260"/> |

</div>

---

## Architecture

The application separates board-specific HAL initialization (`CODE/Src/`) from reusable peripheral logic (`CODE/BSP/`).

```mermaid
flowchart LR
    MAIN["main.c (Poll & Format Loop)"] -->|"ds1307_get_current_time / date"| RTC["rtc.c / rtc.h (BCD + Registers)"]
    MAIN -->|"lcd_put_cursor / lcd_send_string"| LCD["lcd.c / lcd.h (4-Bit Nibble Framing)"]
    RTC -->|"hi2c2 (100 ms timeout)"| I2C2["I2C2 Controller (PB10/PB11 @ 100 kHz)"]
    LCD -->|"hi2c1 (4-byte burst)"| I2C1["I2C1 Controller (PB8/PB9 @ 400 kHz)"]
    I2C2 <-->|"0x68 (0xD0)"| DS["DS1307 RTC Module"]
    I2C1 -->|"0x27 (0x4E)"| EXP["PCF8574 + 16x2 LCD"]
```

### Runtime Execution Flow

```mermaid
flowchart TD
    BOOT["HAL_Init & SystemClock_Config (64 MHz PLL)"] --> INIT["MX_GPIO_Init, MX_I2C1_Init, MX_I2C2_Init"]
    INIT --> DEV["lcd_init() & ds1307_init()"]
    DEV --> CHK{"current_date.year == 0?"}
    CHK -- "Yes (Power Loss / Fresh RTC)" --> SET["Display 'Setting Time...', write 12:30:00 & 16/01/26"]
    SET --> LOOP
    CHK -- "No (Valid RTC)" --> LOOP["Poll DS1307 Time & Date"]
    LOOP --> FMT["Format hh:mm:ss & dd/mm/yy ('ER' if > 99)"]
    FMT --> DISP["Update LCD Row 0 & Row 1, HAL_Delay(1000)"]
    DISP --> LOOP
```

For deep-dive protocol details (clock dividers, PCF8574 control bitmasks, and HD44780 timing), see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Pinout & Registers

<div align="center">
<img src="STM32%20PINOUT%20CONFIGUTATION.png" alt="STM32F410RBTx LQFP64 CubeMX Pinout Configuration" width="520"/>
</div>

### STM32F410RB Peripheral Pin Mapping

| Pin | Function | Configuration (`stm32f4xx_hal_msp.c` / `main.c`) | Connected Target |
| :--- | :--- | :--- | :--- |
| `PB8` | `I2C1_SCL` | `AF4_I2C1`, Open-Drain, `GPIO_NOPULL`, `400 kHz` | PCF8574 LCD Backpack `SCL` |
| `PB9` | `I2C1_SDA` | `AF4_I2C1`, Open-Drain, `GPIO_NOPULL`, `400 kHz` | PCF8574 LCD Backpack `SDA` |
| `PB10` | `I2C2_SCL` | `AF4_I2C2`, Open-Drain, `GPIO_PULLUP`, `100 kHz` | DS1307 RTC `SCL` |
| `PB11` | `I2C2_SDA` | `AF4_I2C2`, Open-Drain, `GPIO_PULLUP`, `100 kHz` | DS1307 RTC `SDA` |
| `PC13` | `B1_Pin` | `GPIO_MODE_IT_FALLING`, `GPIO_NOPULL` | Nucleo Blue Push Button |
| `PA5` | `LD2_Pin` | `GPIO_MODE_OUTPUT_PP`, `GPIO_SPEED_FREQ_LOW` | Nucleo Green LED |
| `PA2` / `PA3` | `USART2` | `AF7_USART2` (`USART_TX` / `USART_RX`) | ST-LINK Virtual COM Port |

### Custom BSP Driver API Summary

| Driver | Header | Key Functions & Constants |
| :--- | :--- | :--- |
| **LCD BSP** | [`CODE/BSP/Inc/lcd.h`](CODE/BSP/Inc/lcd.h) | `SLAVE_ADDRESS_LCD` (`0x27`), `lcd_init()`, `lcd_send_cmd()`, `lcd_send_string()`, `lcd_clear()`, `lcd_put_cursor(row, col)`, `lcd_display_return_home()` |
| **RTC BSP** | [`CODE/BSP/Inc/rtc.h`](CODE/BSP/Inc/rtc.h) | `DS1307_I2C_ADDR` (`0x68 << 1`), `RTC_time_t`, `RTC_date_t`, `ds1307_init()`, `ds1307_set_current_time()`, `ds1307_get_current_time()`, `ds1307_set_current_date()`, `ds1307_get_current_date()` |

Additional wiring, pull-up, and bring-up guidance is documented in [docs/HARDWARE.md](docs/HARDWARE.md).

---

## Repository Structure

```text
STM32-I2C-RTC-LCD-Interface-Device-Driver/
├── .gitignore
├── LICENSE
├── README.md
├── PROJECT PHOTOGRAPH.jpeg             # Full NUCLEO-F410RB + breadboard setup
├── RTC LCD PHOTOGRAPH.jpeg             # Close-up of 16x2 LCD time/date output
├── STM32 PINOUT CONFIGUTATION.png      # STM32F410RBTx LQFP64 CubeMX pinout
├── docs/
│   ├── ARCHITECTURE.md                 # Clock tree, PCF8574 nibble protocol, DS1307 register map
│   └── HARDWARE.md                     # BOM, pin mapping, I2C electrical & bring-up notes
└── CODE/
    ├── BSP/
    │   ├── Inc/
    │   │   ├── lcd.h                   # 16x2 I2C LCD commands & API declarations
    │   │   └── rtc.h                   # DS1307 register addresses, structs & API declarations
    │   └── Src/
    │       ├── lcd.c                   # HD44780 4-bit initialization & PCF8574 I2C driver
    │       └── rtc.c                   # DS1307 I2C read/write, CH-bit & BCD driver
    ├── Inc/
    │   ├── main.h                      # Nucleo pin definitions & Error_Handler prototype
    │   ├── stm32f4xx_hal_conf.h        # STM32F4xx HAL module configuration
    │   └── stm32f4xx_it.h              # Interrupt handler prototypes
    └── Src/
        ├── main.c                      # Clock config, I2C1/I2C2 init, RTC check & display loop
        ├── stm32f4xx_hal_msp.c         # GPIO alternate-function & clock setup for I2C1/I2C2
        ├── stm32f4xx_it.c              # Cortex-M4 fault & SysTick handlers
        ├── syscalls.c                  # Newlib system call stubs
        ├── sysmem.c                    # Heap (_sbrk) memory management
        └── system_stm32f4xx.c          # CMSIS SystemInit & clock globals
```

---

## Build & Flash

This repository stores the portable application (`CODE/Inc`, `CODE/Src`) and custom BSP driver layer (`CODE/BSP/Inc`, `CODE/BSP/Src`) without IDE workspace project metadata.

### Importing into STM32CubeIDE
1. Open **STM32CubeIDE** and create a new STM32 project targeting **`STM32F410RBTx`** (or board **`NUCLEO-F410RB`**).
2. Copy the contents of `CODE/Inc/` and `CODE/Src/` into your project's `Core/Inc/` and `Core/Src/` directories (replacing the generated `main.c`, `main.h`, and `stm32f4xx_hal_msp.c`).
3. Copy `CODE/BSP/` into your project (for example under `Drivers/BSP/` or `Core/BSP/`) and add `CODE/BSP/Inc` to **Project Properties → C/C++ Build → Settings → MCU GCC Compiler → Include paths** (`-I`), ensuring `CODE/BSP/Src` is included in the build.
4. *(Optional)* Adjust hardware defaults before building:
   - LCD I2C address: `SLAVE_ADDRESS_LCD` in [`CODE/BSP/Inc/lcd.h`](CODE/BSP/Inc/lcd.h) (default `0x27`).
   - Initial fallback date/time: `default_time` / `default_date` in [`CODE/Src/main.c`](CODE/Src/main.c).
5. Build (`Ctrl+B`) and flash via the on-board **ST-LINK** debugger (`Run` / `Debug`).

---

## Engineering Highlights & Roadmap

### Highlights
- **Dedicated Dual-Bus Topology**: Separates `400 kHz` display burst traffic (`I2C1`) from `100 kHz` timekeeping reads (`I2C2`), preventing bus contention and differing pull-up/speed compromises.
- **Oscillator Recovery & Reset Detection**: `ds1307_init()` clears the DS1307 Clock Halt (`CH`, bit 7 of `0x00`) on first boot, and `main.c` automatically seeds a valid calendar if `year == 0`.
- **Non-Blocking Fault Visibility**: Bounded `100 ms` HAL I2C timeouts on RTC transactions propagate `0xFF` up to the string formatter, visibly displaying `"ER"` on the LCD instead of hanging in `HAL_MAX_DELAY`.

### Planned Enhancements
- [ ] Add `HAL_StatusTypeDef lcd_send_data(uint8_t data);` prototype to `lcd.h` and align `lcd.c` timeouts with `rtc.c`.
- [ ] Integrate `get_day()` from `main.c` onto the LCD display (or cycle date/weekday) and expose `USART2` serial time-setting commands.
- [ ] Add interrupt-driven time refresh using the Nucleo `PC13` user button (`B1_Pin`) for interactive clock adjustment.

---

<div align="center">

Engineered by **Ocean Bhatnagar** • Licensed under the [MIT License](LICENSE)

</div>
