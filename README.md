# STM32U073CBT6 目录说明

简体中文 | [English](./README_EN.md)

> **开发板**：U0C_LITE
> **主控**：STM32U073CBT6（LQFP48 封装）

## 一、板卡介绍

### 主控
- STM32U073CBT6，Cortex-M0+，56MHz 主频
- 128K Bytes Flash，40K Bytes RAM

### 时钟
- 工程默认 **MSI 48 MHz**（`MSIRANGE_11`，无 PLL）；板载 8 MHz HSE 晶振 ×1，工程未使能 HSE（`HSE_VALUE = 8000000`）

### 按键 & LED
- 用户 LED ×1（蓝色，PA0）
- 用户按键 ×1（USER_KEY，PC13）

### 接口
- 串口 USART1（TX PA9 / RX PA10）
- USB 接口 ×1（DM PA11 / DP PA12）
- LCD 接口 ×1（SPI 半双工驱动，彩色 IPS TFT）
- SPI Flash 接口 ×1（CLK PB13 / CS PB12 / MOSI PB14 / MISO PB15）

## 二、板级引脚映射（HDK/U0C_LITE-PinMap.md）

| 功能 | 引脚 | 说明 |
|------|------|------|
| LED（蓝） | **PA0** | 用户 LED |
| USER_KEY | **PC13** | 用户按键 |
| USART1 - TX | **PA9** | AF7 |
| USART1 - RX | **PA10** | AF7 |
| USB - DM / DP | PA11 / PA12 | — |
| SPI_LCD | PB7/PB6/PB4/PB5/PB3 + PA15 | PWR/RST/DC/SDA/SCL + CS |
| SPI_FLASH | PB13/PB12/PB14/PB15 | CLK/CS/MOSI/MISO |

## 三、顶层目录结构

| 路径 | 说明 |
|------|------|
| `SDK/` | 软件开发套件（Software Development Kit） |
| `SDK/Examples/` | 外设驱动例程（16 个外设分类，28 个独立外设驱动例程） |
| `SDK/Applications/` | 独立应用（LED / SPI_FLASH / SPI_LCD_1.47inch） |
| `SDK/hello_world/` | USART1 串口收发（printf 重定向 + 中断回显 + RGB LED 心跳） |
| `HDK/` | 硬件开发套件（原理图 / 引脚映射 / Altium 库） |
| `HDK/U0C_LITE-PinMap.md` | 板级引脚定义 |
| `README.md` / `README_EN.md` | 本说明文档（中文 / 英文） |

## 四、Examples 例程库（16 类 / 共 28 个独立外设驱动例程）

| 分类 | 例程名称 |
|------|----------|
| ADC | ADC_SingleConversion_TriggerSW_IT |
| ADC | ADC_SingleConversion_TriggerTimer_DMA |
| COMP | COMP_CompareGpioVsVrefInt_IT |
| COMP | COMP_CompareGpioVsVrefInt_OutputGpio |
| CORTEX | CORTEXM_SysTick |
| CRC | CRC_Example |
| DAC | DAC_SignalsGeneration |
| DMA | DMA_FLASHToRAM |
| FLASH | FLASH_FastProgram |
| GPIO | GPIO_EXTI |
| GPIO | GPIO_IOToggle |
| I2C | I2C_TwoBoards_ComIT |
| IWDG | IWDG_WindowMode |
| PWR | PWR_ModesSelection |
| PWR | PWR_SHUTDOWN |
| PWR | PWR_STOP2_RTC |
| RCC | RCC_LSEConfig |
| RCC | RCC_SwitchClock |
| RNG | RNG_Config |
| RTC | RTC_Alarm |
| TIM | TIM_ExtTriggerSynchro |
| TIM | TIM_PWMInput |
| TIM | TIM_PWMOutput |
| TIM | TIM_TimeBase |
| UART | LPUART_TwoBoards_ComIT |
| UART | LPUART_WakeUpFromStop |
| UART | UART_AutoBaudrate_Detection |
| UART | UART_HyperTerminal_IT |

> 分类统计：ADC(2)、COMP(2)、CORTEX(1)、CRC(1)、DAC(1)、DMA(1)、FLASH(1)、GPIO(2)、I2C(1)、IWDG(1)、PWR(3)、RCC(2)、RNG(1)、RTC(1)、TIM(4)、UART(4)

## 五、独立工程（共 4 个）

| 工程 | 说明 | 工程数 |
|------|------|:---:|
| `SDK/hello_world/` | USART1 串口收发（printf 重定向 + 中断回显 + RGB LED 心跳） | 1 |
| `SDK/Applications/LED/` | 独立工程：LED 参考工程 | 1 |
| `SDK/Applications/SPI_FLASH/` | 独立工程：SPI Flash 读写（W25Q + SFUD 驱动，SPI2） | 1 |
| `SDK/Applications/SPI_LCD_1.47inch/` | 独立工程：1.47 寸 SPI LCD（ST7789） | 1 |

> 工程总数：Examples **28** 个 + 独立工程 **4** 个 = **32** 个
