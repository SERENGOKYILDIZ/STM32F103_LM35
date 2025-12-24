# STM32F103C6T6A LM35 Temperature Sensor Project

This project is an application that measures temperature using the LM35 temperature sensor with the STM32F103C6T6A microcontroller.

## 📋 Table of Contents

- [Overview](#overview)
- [Hardware Requirements](#hardware-requirements)
- [Connection Diagram](#connection-diagram)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Technical Details](#technical-details)
- [Development Environment](#development-environment)
- [License](#license)
- [Author](#author)

## 🔍 Overview

This project continuously measures temperature from the LM35 analog temperature sensor. High-precision measurements are performed using the ADC (Analog-to-Digital Converter) feature of the STM32F103C6T6A microcontroller.

### Key Features

- LM35 analog temperature sensor integration
- High-precision measurement using ADC
- Stable reading with noise filtering
- Average calculation with 20 valid samples
- Automatic temperature measurement at 500ms intervals
- STM32 HAL library usage
- Project structure configured with STM32CubeMX

## 🔧 Hardware Requirements

- **Microcontroller**: STM32F103C6T6A (ARM Cortex-M3, 32KB Flash, 10KB RAM)
- **Sensor**: LM35 Analog Temperature Sensor
- **Oscillator**: 8MHz external crystal oscillator (HSE)
- **Power Supply**: 3.3V
- **Programmer**: ST-Link or compatible programmer

## 🔌 Connection Diagram

### LM35 Connections

| LM35 Pin | STM32F103C6T6A Pin | Description |
|----------|---------------------|-------------|
| VCC      | 3.3V                | Power supply |
| GND      | GND                 | Ground |
| OUT      | PA0 (ADC1_IN0)      | Analog output (ADC input) |

### System Clock

- **HSE**: 8MHz external oscillator (PD0/PD1)
- **System Clock**: 16MHz (2x multiplication with PLL)
- **ADC Clock**: 8MHz (APB2 / 2)

## ⚙️ Features

### Temperature Measurement

- **Measurement Range**: -55°C to +150°C (according to LM35 specifications)
- **Resolution**: 12-bit ADC (0-4095)
- **Sensitivity**: 10mV/°C (LM35 output)
- **Measurement Frequency**: New measurement every 500ms
- **Filtering**: Average calculation with 20 valid samples
- **Noise Filter**: ADC values less than 20 are filtered out

### ADC Configuration

- **ADC**: ADC1
- **Channel**: Channel 0 (PA0)
- **Resolution**: 12-bit
- **Reference Voltage**: 3.3V
- **Sampling Time**: 239.5 cycles
- **Conversion Mode**: Continuous Conversion
- **Calibration**: ADC calibration is performed at startup

## 📁 Project Structure

```
STM32F103C6T6A_LM35/
├── Core/
│   ├── Inc/                    # Header files
│   │   ├── main.h
│   │   ├── stm32f1xx_hal_conf.h
│   │   └── stm32f1xx_it.h
│   └── Src/                    # Source files
│       ├── main.c              # Main application code
│       ├── stm32f1xx_hal_msp.c # MSP (MCU Support Package) configuration
│       ├── stm32f1xx_it.c      # Interrupt handlers
│       └── system_stm32f1xx.c  # System configuration
├── Drivers/                    # HAL and CMSIS drivers
│   ├── CMSIS/                  # CMSIS core files
│   └── STM32F1xx_HAL_Driver/   # STM32F1 HAL drivers
├── Debug/                      # Build outputs
├── STM32F103C6T6A_LM35.ioc     # STM32CubeMX configuration file
├── STM32F103C6TX_FLASH.ld      # Linker script
└── README.md                   # This file
```

## 🚀 Installation

### Requirements

1. **STM32CubeIDE** or compatible development environment
2. **STM32CubeMX** (for project configuration)
3. **STM32F1xx HAL Driver** (included in project)
4. **ST-Link** or compatible programmer

### Steps

1. Clone or download the project:
   ```bash
   git clone https://github.com/SERENGOKYILDIZ/STM32F103_LM35.git
   cd STM32F103_LM35
   ```

2. Open the project in STM32CubeIDE:
   - File → Import → Existing Projects into Workspace
   - Select the project folder

3. Make hardware connections (according to the connection diagram above)

4. Build and upload the project:
   - Project → Build All (Ctrl+B)
   - Run → Debug (F11)

## 💻 Usage

### Basic Usage

When the project is running, the system automatically:

1. Initializes ADC and GPIOs
2. Performs ADC calibration
3. Reads temperature from LM35 sensor every 500ms
4. Stores the measured temperature in the `temperature` variable (in °C)

### Code Structure

#### Main Functions

- `read_temp_stable()`: Stable temperature reading function from LM35 sensor
  - Collects 20 valid samples
  - Performs noise filtering (ADC value > 20)
  - Calculates average
  - Converts to temperature

#### Important Variables

```c
float temperature;        // Measured temperature (°C)
uint16_t last_valid_adc; // Last valid ADC value
```

## 🔬 Technical Details

### Temperature Calculation

The LM35 sensor produces analog voltage proportional to temperature:
- **Output**: 10mV/°C
- **Example**: 25°C → 250mV

The STM32 ADC operates at 12-bit resolution (0-4095):
- **Reference Voltage**: 3.3V
- **ADC Step**: 3.3V / 4095 ≈ 0.805mV

Temperature calculation formula:
```c
temperature = (avg_adc * 330.0f) / 4095.0f;
```

This formula:
1. Converts ADC value to voltage: `(avg_adc / 4095) * 3.3V`
2. Converts voltage to temperature: `(Voltage / 10mV) = Temperature (°C)`
3. Simplified form: `(avg_adc * 330) / 4095`

### Noise Filtering

The code filters noise and invalid readings by:
- Rejecting samples with ADC values less than 20
- Continuing the loop until at least 20 valid samples are collected
- Timeout protection: Loop terminates after 100 attempts

### System Clock Configuration

- **HSE**: 8MHz
- **PLL Multiplier**: 2x
- **PLL Output**: 16MHz
- **System Clock**: 16MHz
- **APB1 Prescaler**: /2 (8MHz)
- **APB2**: 16MHz
- **ADC Clock**: 8MHz (APB2 / 2)

## 🛠️ Development Environment

- **IDE**: STM32CubeIDE
- **Firmware Package**: STM32Cube FW_F1 V1.8.6
- **HAL Version**: STM32F1xx HAL Driver
- **Compiler**: ARM GCC
- **Debugger**: ST-Link

## 📝 Notes

- The temperature value is stored in the `temperature` variable but is not currently written to serial port or any other output
- You can add your preferred output method (UART, LCD, etc.)
- ADC calibration is performed automatically at startup
- Measurement range depends on LM35 sensor specifications (-55°C to +150°C)

## 🔄 Development Suggestions

- Print temperature value to serial monitor via UART
- LED or buzzer control at specific temperature thresholds
- Temperature history logging
- Add minimum/maximum temperature limits
- Multiple sensor support
- Visualization with I2C/SPI display
- Temperature alarm system

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Semi Eren Gökyıldız**

- Email: gokyildizsemieren@gmail.com
- GitHub: [SERENGOKYILDIZ](https://github.com/SERENGOKYILDIZ)
- LinkedIn: [Semi Eren Gökyıldız](https://www.linkedin.com/in/semi-eren-gokyildiz/)