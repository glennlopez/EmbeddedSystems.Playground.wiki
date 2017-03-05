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
  * SYSPRI3: 0xD20

 * System Timer (SysTick) Registers (pg 132)
  * STCTRL: 0x010

// Systick & NVIC Registers
#define NVIC_SYS_PRI3_R         (*((volatile unsigned long *)0xE000ED20))  // Sys. Handlers 12 to 15 Priority
#define NVIC_ST_CTRL_R          (*((volatile unsigned long *)0xE000E010))
#define NVIC_ST_RELOAD_R        (*((volatile unsigned long *)0xE000E014))
#define NVIC_ST_CURRENT_R       (*((volatile unsigned long *)0xE000E018))