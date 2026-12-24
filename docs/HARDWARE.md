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
