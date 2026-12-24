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

<p align="center">
  <img src="docs/images/architecture_roadmap.png" alt="System Architecture & Engineering Stack" width="100%" />
</p>


### Runtime Execution Flow


- HAL_Init & SystemClock_Config (64 MHz PLL) → MX_GPIO_Init, MX_I2C1_Init, MX_I2C2_Init
- MX_GPIO_Init, MX_I2C1_Init, MX_I2C2_Init → lcd_init() & ds1307_init()
- lcd_init() & ds1307_init() → current_date.year == 0?
- current_date.year == 0? -- "Yes (Power Loss / Fresh RTC)" → Display 'Setting Time...', write 12:30:00 & 16/01/26
- Display 'Setting Time...', write 12:30:00 & 16/01/26 → Poll DS1307 Time & Date
- current_date.year == 0? -- "No (Valid RTC)" → Poll DS1307 Time & Date
- Poll DS1307 Time & Date → Format hh:mm:ss & dd/mm/yy ('ER' if > 99)
- Format hh:mm:ss & dd/mm/yy ('ER' if > 99) → Update LCD Row 0 & Row 1, HAL_Delay(1000)
- Update LCD Row 0 & Row 1, HAL_Delay(1000) → Poll DS1307 Time & Date



For deep-dive protocol details (clock dividers, PCF8574 control bitmasks, and HD44780 timing), see [docs/ARCHITECTURE.md](#reference-architecture).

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

Additional wiring, pull-up, and bring-up guidance is documented in [docs/HARDWARE.md](#reference-hardware).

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


<a id="reference-architecture"></a>
<details>
<summary>Engineering reference — Architecture</summary>

# Firmware & BSP Architecture

This document details the software layering, clock tree, and I2C protocol implementation used in the STM32F410RB DS1307 RTC and 16x2 LCD driver project.

---

## 1. Layered Software Architecture


- Application Layer (CODE/Src/main.c) → RTC BSP Driver (CODE/BSP/Src/rtc.c, rtc.h)
- Application Layer (CODE/Src/main.c) → LCD BSP Driver (CODE/BSP/Src/lcd.c, lcd.h)
- RTC BSP Driver (CODE/BSP/Src/rtc.c, rtc.h) → STM32F4xx HAL I2C & GPIO (stm32f4xx_hal_msp.c)
- LCD BSP Driver (CODE/BSP/Src/lcd.c, lcd.h) → STM32F4xx HAL I2C & GPIO (stm32f4xx_hal_msp.c)
- STM32F4xx HAL I2C & GPIO (stm32f4xx_hal_msp.c) → I2C2 Peripheral - PB10/PB11 (100 kHz)
- STM32F4xx HAL I2C & GPIO (stm32f4xx_hal_msp.c) → I2C1 Peripheral - PB8/PB9 (400 kHz)
- I2C2 Peripheral - PB10/PB11 (100 kHz) → DS1307 RTC (0x68)
- I2C1 Peripheral - PB8/PB9 (400 kHz) → PCF8574 + 16x2 LCD (0x27)



### Separation of Concerns
- **Application Layer (`CODE/Src/main.c`)**: Initializes clocks, GPIO, and I2C peripherals; runs power-loss detection (`current_date.year == 0`); formats `RTC_time_t` and `RTC_date_t` structs into `hh:mm:ss` and `dd/mm/yy` ASCII strings; and refreshes the LCD every `1000 ms`.
- **RTC BSP (`CODE/BSP/Src/rtc.c`, `CODE/BSP/Inc/rtc.h`)**: Abstracts DS1307 register addressing (`0x00`–`0x06`), Clock Halt (`CH`) bit management, 12h/24h mode flag bits, and Binary-Coded Decimal (BCD) conversion.
- **LCD BSP (`CODE/BSP/Src/lcd.c`, `CODE/BSP/Inc/lcd.h`)**: Implements HD44780 4-bit initialization, DDRAM cursor addressing, and PCF8574 nibble-strobe framing.
- **MSP & Startup (`CODE/Src/stm32f4xx_hal_msp.c`, `CODE/Src/stm32f4xx_it.c`)**: Configures alternate-function open-drain pins (`AF4`), pull-up settings, peripheral clock gating, and Cortex-M4 exception/SysTick handlers.

---

## 2. System Clock Tree (`SystemClock_Config`)

Configured in `CODE/Src/main.c` using the internal 16 MHz HSI oscillator and PLL:

| Clock Domain | Configuration | Resulting Frequency |
| :--- | :--- | :--- |
| **Oscillator Source** | `RCC_OSCILLATORTYPE_HSI` (`HSI` ON) | 16 MHz |
| **PLL Input / VCO** | `PLLM = 8`, `PLLN = 64` | VCO = 128 MHz |
| **PLL Output (`PLLCLK`)** | `PLLP = RCC_PLLP_DIV2` | 64 MHz |
| **SYSCLK** | `RCC_SYSCLKSOURCE_PLLCLK` | 64 MHz |
| **AHB (`HCLK`)** | `RCC_SYSCLK_DIV4` | 16 MHz |
| **APB1 (`PCLK1`)** | `RCC_HCLK_DIV2` | 8 MHz |
| **APB2 (`PCLK2`)** | `RCC_HCLK_DIV1` | 16 MHz |
| **Voltage Scale / Flash** | `PWR_REGULATOR_VOLTAGE_SCALE1` / `FLASH_LATENCY_0` | — |

---

## 3. PCF8574 4-Bit HD44780 Protocol (`lcd.c`)

Because the PCF8574 is an 8-bit I2C I/O expander driving an HD44780 LCD in 4-bit mode, each 8-bit LCD byte is split into two nibbles (`data_u = byte & 0xF0` and `data_l = (byte << 4) & 0xF0`) and sent as a 4-byte I2C burst over `hi2c1` (`SLAVE_ADDRESS_LCD << 1` = `0x4E`):

| Transfer Phase | Command (`RS = 0`) | Data (`RS = 1`) | Control Bits (`P3..P0`) |
| :--- | :--- | :--- | :--- |
| Upper nibble, Enable HIGH | `data_u \| 0x0C` | `data_u \| 0x0D` | Backlight=1, EN=1, RW=0, RS=0/1 |
| Upper nibble, Enable LOW | `data_u \| 0x08` | `data_u \| 0x09` | Backlight=1, EN=0, RW=0, RS=0/1 |
| Lower nibble, Enable HIGH | `data_l \| 0x0C` | `data_l \| 0x0D` | Backlight=1, EN=1, RW=0, RS=0/1 |
| Lower nibble, Enable LOW | `data_l \| 0x08` | `data_l \| 0x09` | Backlight=1, EN=0, RW=0, RS=0/1 |

### Initialization Sequence (`lcd_init`)
1. Power-on settle delay: `50 ms`
2. 8-bit wake-up retries: `0x30` (+ `5 ms`), `0x30` (+ `1 ms`), `0x30` (+ `10 ms`)
3. Switch to 4-bit mode: `0x20` (+ `10 ms`)
4. `LCD_CMD_FUNCTION_SET` (`0x28`): 4-bit interface, 2 lines, 5x8 font
5. `LCD_CMD_DISPLAY_OFF` (`0x08`) -> `LCD_CMD_CLEAR_DISPLAY` (`0x01`, + `2 ms`) -> `LCD_CMD_ENTRY_MODE_SET` (`0x06`) -> `LCD_CMD_DISPLAY_ON` (`0x0C`)

---

## 4. DS1307 Register & BCD Layer (`rtc.c`)

### Register Map (`rtc.h`)

| Macro | Register Address | Contents / Bit Notes |
| :--- | :--- | :--- |
| `ADDR_SEC` | `0x00` | Bit 7 = `CH` (Clock Halt; `0` = running), Bits 6:0 = BCD Seconds (`00`–`59`) |
| `ADDR_MIN` | `0x01` | BCD Minutes (`00`–`59`) |
| `ADDR_HRS` | `0x02` | Bit 6 = `12/24` mode, Bit 5 = `AM/PM` (in 12h mode) or 20h bit, BCD Hours |
| `ADDR_DAY` | `0x03` | Day of week (`1`–`7`) |
| `ADDR_DATE` | `0x04` | BCD Date (`01`–`31`) |
| `ADDR_MONTH` | `0x05` | BCD Month (`01`–`12`) |
| `ADDR_YEAR` | `0x06` | BCD Year (`00`–`99`) |

### Boot, Power-Loss & Error Handling Flow


- "STM32F410RB (main.c)" → "16x2 LCD (I2C1 @ 0x27)" — lcd_init()
- "STM32F410RB (main.c)" → "DS1307 (I2C2 @ 0x68)" — ds1307_init() [IsDeviceReady + clear CH bit if set]
- "STM32F410RB (main.c)" → "DS1307 (I2C2 @ 0x68)" — ds1307_get_current_date(&current_date)
- alt current_date.year == 0
- "STM32F410RB (main.c)" → "16x2 LCD (I2C1 @ 0x27)" — Display "Setting Time..." (1000 ms)
- "STM32F410RB (main.c)" → "DS1307 (I2C2 @ 0x68)" — ds1307_set_current_time(12:30:00, 24h)
- "STM32F410RB (main.c)" → "DS1307 (I2C2 @ 0x68)" — ds1307_set_current_date(day=6, 16/01/26)
- "STM32F410RB (main.c)" → "16x2 LCD (I2C1 @ 0x27)" — lcd_clear()
- end
- loop Every 1000 ms
- "STM32F410RB (main.c)" → "DS1307 (I2C2 @ 0x68)" — ds1307_get_current_time() & ds1307_get_current_date()
- "STM32F410RB (main.c)" → "16x2 LCD (I2C1 @ 0x27)" — Row 0 "Time: hh:mm:ss" / Row 1 "Date: dd/mm/yy"
- end



- **I2C Fault Detection**: `ds1307_read()` uses a `100 ms` HAL timeout and returns `0xFF` (`255`) if the DS1307 fails to ACK. In `main.c`, `number_string()` checks `num > 99` and renders `"ER"` in the affected `hh`, `mm`, `ss`, `dd`, `mm`, or `yy` field rather than freezing or showing garbage digits.


</details>


<a id="reference-hardware"></a>
<details>
<summary>Engineering reference — Hardware</summary>

# Hardware & Pinout Reference

This document summarizes the microcontroller pin assignments, I2C bus parameters, and hardware wiring for the **NUCLEO-F410RB** (`STM32F410RBTx`, `LQFP64`), **DS1307 RTC** module, and **PCF8574-based 16x2 I2C LCD**.

---

## 1. Bill of Materials

| Component | Details | Role |
| :--- | :--- | :--- |
| **MCU Board** | STMicroelectronics NUCLEO-F410RB (`STM32F410RBTx`, LQFP64) | Host controller running STM32 HAL + custom BSP drivers |
| **Real-Time Clock** | DS1307 I2C RTC module (battery-backed, 7-bit address `0x68`) | Maintains seconds, minutes, hours, day, date, month, year |
| **Display** | 16x2 HD44780 LCD with PCF8574 I2C backpack (7-bit address `0x27`) | Displays formatted time (`hh:mm:ss`) and date (`dd/mm/yy`) |
| **Prototyping** | Breadboard and jumper wires | Interconnects power rails and I2C1/I2C2 buses |

---

## 2. STM32F410RB Pinout & Peripheral Mapping

Derived directly from `CODE/Inc/main.h`, `CODE/Src/main.c`, `CODE/Src/stm32f4xx_hal_msp.c`, and `STM32 PINOUT CONFIGUTATION.png`:

| STM32 Pin | Signal / Label | Peripheral / Mode | Pull Config | Speed / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `PB8` | `I2C1_SCL` | `GPIO_AF4_I2C1`, Open-Drain (`AF_OD`) | `GPIO_NOPULL` | `VERY_HIGH`; LCD SCL (400 kHz) |
| `PB9` | `I2C1_SDA` | `GPIO_AF4_I2C1`, Open-Drain (`AF_OD`) | `GPIO_NOPULL` | `VERY_HIGH`; LCD SDA (400 kHz) |
| `PB10` | `I2C2_SCL` | `GPIO_AF4_I2C2`, Open-Drain (`AF_OD`) | `GPIO_PULLUP` | `VERY_HIGH`; DS1307 SCL (100 kHz) |
| `PB11` | `I2C2_SDA` | `GPIO_AF4_I2C2`, Open-Drain (`AF_OD`) | `GPIO_PULLUP` | `VERY_HIGH`; DS1307 SDA (100 kHz) |
| `PC13` | `B1_Pin` | `GPIO_MODE_IT_FALLING` | `GPIO_NOPULL` | On-board Blue Push Button |
| `PA5` | `LD2_Pin` | `GPIO_MODE_OUTPUT_PP` | `GPIO_NOPULL` | `LOW`; On-board Green LED |
| `PA2` | `USART_TX_Pin` | `GPIO_AF7_USART2`, `AF_PP` | `GPIO_NOPULL` | `VERY_HIGH`; ST-LINK VCP TX |
| `PA3` | `USART_RX_Pin` | `GPIO_AF7_USART2`, `AF_PP` | `GPIO_NOPULL` | `VERY_HIGH`; ST-LINK VCP RX |
| `PA13` / `PA14` / `PB3` | `TMS` / `TCK` / `SWO` | Debug (SWD) | — | ST-LINK programming & trace |

---

## 3. Dual-I2C Bus Electrical & Protocol Summary

| Parameter | I2C1 (LCD Bus) | I2C2 (RTC Bus) |
| :--- | :--- | :--- |
| **HAL Handle** | `hi2c1` (`I2CPIN1` in `lcd.h`) | `hi2c2` (in `rtc.h`) |
| **Target Device** | PCF8574 + 16x2 LCD | DS1307 RTC |
| **7-bit Address** | `0x27` (`SLAVE_ADDRESS_LCD`) | `0x68` |
| **HAL 8-bit Address** | `0x4E` (`0x27 << 1`) | `0xD0` (`0x68 << 1`) |
| **Bus Speed** | `400000` Hz (400 kHz Fast Mode) | `100000` Hz (100 kHz Standard Mode) |
| **Duty Cycle** | `I2C_DUTYCYCLE_2` | `I2C_DUTYCYCLE_2` |
| **Internal Pull-Ups** | Disabled (`GPIO_NOPULL` — relies on module/external pull-ups) | Enabled (`GPIO_PULLUP` on `PB10`/`PB11`) |

---

## 4. Wiring Checklist & Bring-Up Notes

1. **Common Ground**: Tie `GND` of the NUCLEO-F410RB, DS1307 module, and PCF8574 LCD backpack together on the breadboard ground rail.
2. **Power Rails**: Both the DS1307 and standard PCF8574 16x2 LCD backpacks typically operate from `5V` (`VCC`), while STM32 I2C pins are configured open-drain (`GPIO_MODE_AF_OD`). Verify your module's I2C pull-up rail voltage and Nucleo pin 5V tolerance before powering on.
3. **Pull-Up Resistors**:
   - `I2C1` (`PB8`/`PB9`) has `GPIO_NOPULL` configured in `stm32f4xx_hal_msp.c`, so the PCF8574 backpack's on-board pull-up resistors (or external pull-ups) must be present on `SCL`/`SDA`.
   - `I2C2` (`PB10`/`PB11`) enables internal `GPIO_PULLUP`, though external 4.7 kΩ–10 kΩ pull-ups on the DS1307 module provide cleaner rising edges.
4. **LCD Contrast**: If the backlight turns on but no characters appear, adjust the blue potentiometer on the PCF8574 backpack.
5. **Address Verification**: If your PCF8574 backpack uses a PCF8574A chip or modified `A0`–`A2` solder jumpers (e.g. `0x3F` instead of `0x27`), update `SLAVE_ADDRESS_LCD` in `CODE/BSP/Inc/lcd.h`.


</details>
