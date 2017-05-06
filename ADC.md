# ADC initialization Routine

```c
// Run Mode Clock Gating Control: base address 0x400F.E000
#define SYSCTL_RCGC2_R          (*((volatile unsigned long *)0x400FE108))
#define SYSCTL_RCGC0_R          (*((volatile unsigned long *)0x400FE100))

// GPIO PortE Registers: (APB) base address 0x4002.4000
#define GPIO_PORTE_DIR_R        (*((volatile unsigned long *)0x40024400))
#define GPIO_PORTE_AFSEL_R      (*((volatile unsigned long *)0x40024420))
#define GPIO_PORTE_DEN_R        (*((volatile unsigned long *)0x4002451C))
#define GPIO_PORTE_AMSEL_R      (*((volatile unsigned long *)0x40024528))

// ADC Registers: ADC0 base address 0x4003.8000	| ADC1 base address 0x4003.9000
#define ADC0_SSPRI_R            (*((volatile unsigned long *)0x40038020))
#define ADC0_ACTSS_R            (*((volatile unsigned long *)0x40038000))
#define ADC0_EMUX_R             (*((volatile unsigned long *)0x40038014))
#define ADC0_SSMUX3_R           (*((volatile unsigned long *)0x400380A0))
#define ADC0_SSCTL3_R           (*((volatile unsigned long *)0x400380A4))
#define ADC0_ACTSS_R            (*((volatile unsigned long *)0x40038000))
```







**SysTick** can be used to create periodic interrupts. Periodic interrupts are useful for data acquisition systems, low-bandwidth devices where real-time response is not necessary, when we wish to perform I/O functions in the background, or when we cannot generate interrupts directly.

>The example on this page illustrates how you can use a SysTick periodic interrupt to produce a square wave on PF2 (on for 1ms, and off for 1ms). A breakdown of the registers used in the example is listed below.

# Address definitions

```c
// GPIO Port Registers
#define GPIO_PORTF_DATA_R       (*((volatile unsigned long *)0x400253FC))
#define GPIO_PORTF_DIR_R        (*((volatile unsigned long *)0x40025400))
#define GPIO_PORTF_AFSEL_R      (*((volatile unsigned long *)0x40025420))
#define GPIO_PORTF_DEN_R        (*((volatile unsigned long *)0x4002551C))
#define GPIO_PORTF_AMSEL_R      (*((volatile unsigned long *)0x40025528))
#define GPIO_PORTF_PCTL_R       (*((volatile unsigned long *)0x4002552C))

// Systick & NVIC Registers
#define NVIC_SYS_PRI3_R         (*((volatile unsigned long *)0xE000ED20))  // Sys. Handlers 12 to 15 Priority
#define NVIC_ST_CTRL_R          (*((volatile unsigned long *)0xE000E010))
#define NVIC_ST_RELOAD_R        (*((volatile unsigned long *)0xE000E014))
#define NVIC_ST_CURRENT_R       (*((volatile unsigned long *)0xE000E018))
	
// Clock Gating Register
#define SYSCTL_RCGC2_R          (*((volatile unsigned long *)0x400FE108))
```

**GPIO PORTF (APB) Base Address:** 0x4002.5000
* Port Configuration Offsets (pg 657)

 * **GPIODATA:** 0x3FC - Allows all 8 pins to be written to
 * **GPIODIR:** 0x400 - Direction
 * **GPIOAFSEL:** 0x420 - Alternate Function Select
 * **GPIODEN:** 0x51C - Digital Enable
 * **GPIOAMSEL:** 0x528 - Analog Mode Select
 * **GPIOPCTL:** 0x52C - Port Control

**Core Peripherals Base Address:** 0xE000.E000

 * System Control Block Registers (pg 134)
  * **SYSPRI3:** 0xD20 - System Handler Priority 3

 * System Timer (SysTick) Registers (pg 132)
  * **STCTRL:** 0x010 - SysTick Control and Status Register
  * **STRELOAD:** 0x014 - SysTick Reload Value Register
  * **STCURRENT:** 0x018 - SysTick Current Value Register

**System Control Registers Base Address:** 0x400F.E000

 * System Control Legacy Registers (pg 234)
  * **RCGC2:** 0x108