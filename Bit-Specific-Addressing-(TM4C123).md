`// PortF Bit-specific Address definitions (7|200, 6|100, 5|80, 4|40, 3|20, 2|10, 1|08, 0|04) expressed as 4*2^b (bitspecific addressing)
#define LED_BLUE								(*((volatile unsigned long *)0x40025010))			//PF2 - offset 0x010 
#define LED_RED									(*((volatile unsigned long *)0x40025008))			//PF1 - offset 0x008 
#define LED_GREEN								(*((volatile unsigned long *)0x40025020))			//PF3 - offset 0x020 
#define SW1											(*((volatile unsigned long *)0x40025040))			//PF4 - offset 0x040 
#define SW2											(*((volatile unsigned long *)0x40025004))			//PF0 - offset 0x004
	`