# Firmware & BSP Architecture

This document details the software layering, clock tree, and I2C protocol implementation used in the STM32F410RB DS1307 RTC and 16x2 LCD driver project.

---

## 1. Layered Software Architecture

```mermaid
flowchart TB
    APP["Application Layer (CODE/Src/main.c)"]
    RTC_BSP["RTC BSP Driver (CODE/BSP/Src/rtc.c, rtc.h)"]
    LCD_BSP["LCD BSP Driver (CODE/BSP/Src/lcd.c, lcd.h)"]
    HAL["STM32F4xx HAL I2C & GPIO (stm32f4xx_hal_msp.c)"]
    HW_I2C2["I2C2 Peripheral - PB10/PB11 (100 kHz)"]
    HW_I2C1["I2C1 Peripheral - PB8/PB9 (400 kHz)"]
    DS1307["DS1307 RTC (0x68)"]
    PCF8574["PCF8574 + 16x2 LCD (0x27)"]

    APP --> RTC_BSP
    APP --> LCD_BSP
    RTC_BSP --> HAL
    LCD_BSP --> HAL
    HAL --> HW_I2C2
    HAL --> HW_I2C1
    HW_I2C2 --> DS1307
    HW_I2C1 --> PCF8574
```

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

```mermaid
sequenceDiagram
    participant MCU as "STM32F410RB (main.c)"
    participant RTC as "DS1307 (I2C2 @ 0x68)"
    participant LCD as "16x2 LCD (I2C1 @ 0x27)"

    MCU->>LCD: lcd_init()
    MCU->>RTC: ds1307_init() [IsDeviceReady + clear CH bit if set]
    MCU->>RTC: ds1307_get_current_date(&current_date)
    alt current_date.year == 0
        MCU->>LCD: Display "Setting Time..." (1000 ms)
        MCU->>RTC: ds1307_set_current_time(12:30:00, 24h)
        MCU->>RTC: ds1307_set_current_date(day=6, 16/01/26)
        MCU->>LCD: lcd_clear()
    end
    loop Every 1000 ms
        MCU->>RTC: ds1307_get_current_time() & ds1307_get_current_date()
        MCU->>LCD: Row 0 "Time: hh:mm:ss" / Row 1 "Date: dd/mm/yy"
    end
```

- **I2C Fault Detection**: `ds1307_read()` uses a `100 ms` HAL timeout and returns `0xFF` (`255`) if the DS1307 fails to ACK. In `main.c`, `number_string()` checks `num > 99` and renders `"ER"` in the affected `hh`, `mm`, `ss`, `dd`, `mm`, or `yy` field rather than freezing or showing garbage digits.
