# halft

`halft` is a learning-oriented embedded library project built on top of CMSIS. It aims to implement common MCU interfaces such as UART, I2C, SPI, and PWM from the ground up.

If 42's `libft` helps you understand C and system programming by reimplementing parts of the C standard library, `halft` aims to help you build embedded fundamentals by directly working with MCU peripherals.

## Target

- MCU: STM32F767ZI
- Core: ARM Cortex-M7
- Vendor family: STM32F7
- Primary reference: STM32F7 reference manual and STM32F767ZI datasheet

The initial implementation targets STM32F767ZI specifically. Portability can be considered later, but the first priority is to understand and implement the peripherals correctly for this MCU.

## Goals

- Understand register-level programming with CMSIS
- Implement core peripheral drivers such as UART, I2C, SPI, and PWM
- Learn how to translate MCU datasheets and reference manuals into code
- Build low-level embedded code without depending on vendor HAL libraries
- Organize the result as a reusable interface library
- Use the library as a foundation for a future FreeRTOS port
- Run a simple HTTP server on top of the final system

## Project Direction

This project is not only about writing code that works. The main goal is to understand why each interface behaves the way it does.

The project will follow these principles where possible:

- Use CMSIS and MCU register definitions directly.
- Keep initialization, data transfer, status checks, and error handling clearly separated.
- Start with blocking implementations, then expand to interrupt-based and DMA-based versions.
- Separate board-specific or MCU-specific code from shared driver logic.
- Provide examples that show how each interface is expected to be used.

## Planned Interfaces

| Interface | Description | Status |
| --- | --- | --- |
| GPIO | Pin mode configuration, input, output, and toggle control | Planned |
| UART | Serial transmit/receive, printf integration, interrupt RX | Planned |
| I2C | Master transmit/receive, sensor and EEPROM communication | Planned |
| SPI | Master transmit/receive, display and flash communication | Planned |
| PWM | Timer-based PWM output | Planned |
| Timer | Delay, periodic interrupt, and counter features | Planned |
| ADC | Analog input reading | Planned |

## Expected Directory Structure

This is an initial design and may change as the project evolves.

```text
halft/
├── README.md
├── include/
│   └── halft/
│       ├── halft_gpio.h
│       ├── halft_uart.h
│       ├── halft_i2c.h
│       ├── halft_spi.h
│       └── halft_pwm.h
├── src/
│   ├── halft_gpio.c
│   ├── halft_uart.c
│   ├── halft_i2c.c
│   ├── halft_spi.c
│   └── halft_pwm.c
├── examples/
│   ├── uart_echo/
│   ├── i2c_scan/
│   ├── spi_loopback/
│   └── pwm_led/
└── docs/
    ├── cmsis.md
    ├── uart.md
    ├── i2c.md
    ├── spi.md
    └── pwm.md
```

## Basic Usage Example

The API is not finalized yet. The following example shows the kind of usage this project is aiming for.

```c
#include "halft/halft_uart.h"

int main(void)
{
    halft_uart_config_t config = {
        .baudrate = 115200,
        .data_bits = HALFT_UART_DATA_8_BITS,
        .stop_bits = HALFT_UART_STOP_1_BIT,
        .parity = HALFT_UART_PARITY_NONE,
    };

    halft_uart_init(HALFT_UART1, &config);
    halft_uart_write(HALFT_UART1, "Hello, halft!\r\n", 15);

    while (1)
    {
    }
}
```

## Learning Roadmap

1. Understand CMSIS and startup code structure
2. Control an LED with GPIO output
3. Implement UART transmit and receive
4. Add debug output through UART
5. Implement Timer and PWM features
6. Implement I2C master communication
7. Implement SPI master communication
8. Extend drivers with interrupt-based transfer
9. Extend drivers with DMA-based transfer
10. Organize examples and documentation

## Development Environment

The expected environment is:

- STM32F767ZI MCU
- ARM Cortex-M7 based development environment
- CMSIS Core and STM32F7 CMSIS Device headers
- GCC ARM Embedded or Clang-based ARM toolchain
- Makefile or CMake
- Debug tools such as OpenOCD, ST-Link, or J-Link

The exact development board is not fixed in this document yet. If a specific board is used, its pin map and hardware constraints should be documented separately.

## Long-Term Milestone

The final goal of this project is to build enough low-level infrastructure to run a small networked embedded system:

1. Implement basic peripheral drivers with CMSIS
2. Build board support code for STM32F767ZI
3. Port FreeRTOS
4. Add the required network interface support
5. Run a simple HTTP server

## Documentation Rules

Each interface should be documented as it is implemented.

Documentation should include:

- Purpose of the peripheral
- Summary of related registers
- Initialization sequence
- Description of main functions
- Simple usage example
- Common issues and debugging notes

## Current Status

This project is in the initial design stage.

The next step is to build the CMSIS-based project skeleton for STM32F767ZI, then implement GPIO first.

## License

The license has not been decided yet.
