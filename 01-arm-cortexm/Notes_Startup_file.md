# Startup File

"startup_stm32f401xc.s" is assembly file that runs before C "main()".

It has three main jobs:
- Set up the processor’s initial execution state.
- Initialize the parts of RAM that C code expects initialized.
- Tell the processor where to go for reset, faults, and interrupts.

Process is:
```
Power-on/reset
    → CPU reads the first two vector-table entries
    → Reset_Handler
    → SystemInit()
    → initialize .data and .bss
    → C runtime initialization
    → main()
```
## Hardware reset logic 
The initial SP & PC loading is performed by hardware reset logic;

* At reset, the Cortex-M core reads the first 32-bit word of the vector table to initialize SP.
* It reads the second 32-bit word to initialize PC (program counter).

```
Vector table entry 0: _estack
Vector table entry 1: Reset_Handler address
```
So, for a vector table located at Flash base 0x08000000:
```
SP <- Stack address from (0x08000000)
PC <- Reset handler address from (0x08000004)
```
Reset_Handler does not do it.

Its first instruction commonly sets/initializes stack data explicitly, and then startup initialization begins.

## Reset_Handler: getting ready for C
### Call SystemInit()
* The startup code calls SystemInit().
* The function is in system_stm32f4xx.c. 
* It handles early system-level setup, such as FPU access and optional vector-table relocation.

### Copy initialized variables into RAM
* The .data section contains global or static variables that have initial values.
* The initial value is stored in FLASH, the startup loop copies the initial bytes from FLASH to RAM.
* The linker script supplies the addresses:

_sidata: where the initial values are stored in FLASH

_sdata: start of the destination section in RAM

_edata: end of the destination section

### Zero uninitialized variables
* The .bss section contains global or static variables without explicit initial values. 
* C requires these variables to start at zero. 
* The loop writes zero through the .bss range:

```
FillZerobss:
  str  r3, [r2]
  adds r2, r2, #4

LoopFillZerobss:
  cmp r2, r4
  bcc FillZerobss
```
Without the .data copy and .bss clearing, C variables may begin with incorrect values after reset.

### Initialize the C runtime and call main()
```
/* Call static constructors */
    bl __libc_init_array
```
__libc_init_array runs C-library initialization routines.

It is mainly needed for:
* C++ global object constructors
* C/C++ initialization functions registered by the toolchain
* Embedded C runtime setup

In C-only projects, it often does almost nothing.
```
/* Call the application's entry point.*/
  bl  main   
```
The routine branches to main().

Project’s main() then configures the application and runs its loop.

## Default_Handler:

what happens for an unimplemented interrupt
```
    .section  .text.Default_Handler,"ax",%progbits
Default_Handler:
Infinite_Loop:
  b  Infinite_Loop
  .size  Default_Handler, .-Default_Handler
```
The default handler loops forever.

That behavior is useful for debugging: if an interrupt fires unexpectedly, the processor stops making normal progress instead of continuing with an unknown state. We can halt the debugger and inspect where it stopped.

## The interrupt vector table

```
   .section  .isr_vector,"a",%progbits
  .type  g_pfnVectors, %object
    
g_pfnVectors:
  .word  _estack
  .word  Reset_Handler
  .word  NMI_Handler
  .word  HardFault_Handler
  .word  MemManage_Handler
  .word  BusFault_Handler
  .word  UsageFault_Handler
  ...
  ...
  ...
.size  g_pfnVectors, .-g_pfnVectors
```
* In a section named .isr_vector. Each .word stores one 32-bit entry.
* The linker script places that section in FLASH and uses KEEP to ensure it is not discarded.

On reset, the processor reads:

- Entry 0: initial stack pointer (_estack)
- Entry 1: reset-handler address (Reset_Handler)

The following entries correspond to processor exceptions, such as NMI and HardFault, followed by peripheral interrupts.

The order matters: the hardware uses the interrupt number to select a position in the table. 

## Weak handlers and overrides
```
.weak      NMI_Handler
.thumb_set NMI_Handler,Default_Handler
  
.weak      HardFault_Handler
.thumb_set HardFault_Handler,Default_Handler
```
The file declares interrupt handler names as weak aliases of Default_Handler.

An alias is a second name for the same handler. “Weak” means the linker will use this default mapping unless another object file provides a normal, strong function with the same name.

That lets application code implement only the interrupts it needs. For instance, if you define a strong SysTick_Handler() in a C file, it replaces the weak SysTick_Handler alias in the startup assembly.