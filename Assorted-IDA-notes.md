Assorted notes from the reversing of Pebble Time firmware  (ginge)
Pebble time
tin_tin_dvt 4.3

Cortex M4 STMF429

IDA Settings
CPU: ARM
Type: Arm 7M
Address base for ROM: 0x08004000
Address base for File: 0x08004000
(silk) Code offset: 0x080041D0    (browse to it and press c, or put it in the file offset box)
(snowy_dvt) Code offset: 0x080041C0


Interesting addresses.
RCC = 0x40023800
RCC_GPIOS? = 0x30
RCC_APB1ENR = 0x40
USART1_BASE 0x40011000  (loc 0x8060aaa and others in IDA. No reference to USART2 and 3)

seems to be clocked at 100MHZ according to TIM2 setup