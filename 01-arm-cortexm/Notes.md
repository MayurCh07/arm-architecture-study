# Notes

## CMSIS (Cortex Microcontroller Software Interface Standard)

What is CMSIS?

CMSIS is a standard software layer created by ARM that provides a common interface to Cortex-M processors.

```
Application
    ↓
HAL / LL (Optional)
    ↓
CMSIS
    ↓
Cortex-M Core
```

CMSIS allows developers to access core processor features in a vendor-independent way.

Examples:
- NVIC_EnableIRQ();
- SysTick_Config();

These APIs work similarly across STM32, NXP, Kinetis, EFM32, and other Cortex-M devices.

Typical Project Structure

```
Drivers/
├── CMSIS/
├── STM32F4xx_HAL_Driver/
└── ...
```

## Main CMSIS Components

### Core

Contains Cortex-M core definitions and functionality:

- NVIC
- SysTick
- SCB
- MPU
- Core Registers
- Exception Handling

Common files:
- core_cm4.h
- core_cm7.h

### Device

Contains device-specific definitions.

Example:
- stm32f401xe.h

Provides access to:
- GPIOA
- GPIOB
- RCC
- USART1

This enables code such as:

```c
GPIOC->ODR |= (1 << 13);
```

instead of using raw memory addresses.

## Why CMSIS Matters

CMSIS helps in understanding:

- Cortex-M execution model
- Vector table concepts
- Interrupt architecture
- NVIC
- SysTick
- Exception handling
- MPU
- Core registers