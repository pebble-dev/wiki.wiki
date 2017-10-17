# GPIO A

Pin | Mode   | Type | Speed  | PuPd     | AF | Purpose 
----|--------|------|--------|----------|----|---------
A0  | INPUT  | PP   | 2MHZ   | NONE     | 0  | 
A1  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
A2  | ANALOG | PP   | 2MHZ   | NONE     | 0  | Ambient Sensor (measure)
A3  | OUTPUT | PP   | 2MHZ   | PULLDOWN | 0  | Ambient Sensor (source)
A4  | OUTPUT | PP   | 50MHZ  | NONE     | 0  | 
A5  | AF     | PP   | 50MHZ  | NONE     | 5  | Sensors (SPI1 SCK)
A6  | AF     | PP   | 50MHZ  | NONE     | 5  | Sensors (SPI1 MISO)
A7  | AF     | PP   | 50MHZ  | NONE     | 5  | Sensors (SPI1 MOSI)
A8  | AF     | PP   | 2MHZ   | NONE     | 0  | 
A9  | AF     | PP   | 25MHZ  | PULLUP   | 7  | Bluetooth (USART1 TX)
A10 | AF     | PP   | 2MHZ   | PULLUP   | 7  | Bluetooth (USART1 RX)
A11 | AF     | PP   | 2MHZ   | NONE     | 7  | Bluetooth (USART1 CTS)
A12 | OUTPUT | PP   | 25MHZ  | NONE     | 7  | Bluetooth (USART1 RTS)
A13 | AF     | PP   | 100MHZ | PULLUP   | 0  | 
A14 | AF     | PP   | 2MHZ   | PULLDOWN | 0  | 
A15 | AF     | PP   | 2MHZ   | PULLUP   | 0  | 

# GPIO B

Pin | Mode   | Type | Speed  | PuPd     | AF | Purpose 
----|--------|------|--------|----------|----|---------
B0  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
B1  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
B2  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
B3  | AF     | PP   | 100MHZ | NONE     | 0  | 
B4  | AF     | PP   | 2MHZ   | PULLUP   | 0  | 
B5  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
B6  | AF     | OD   | 50MHZ  | NONE     | 4  | PMIC (I2C1 SCL)
B7  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC NL)
B8  | AF     | PP   | 100MHZ | PULLDOWN | 3  | 
B9  | AF     | OD   | 50MHZ  | NONE     | 4  | PMIC (I2C1 SDA)
B10 | AF     | PP   | 100MHZ | NONE     | 5  | Microphone (I2S CK)
B11 | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
B12 | OUTPUT | PP   | 25MHZ  | NONE     | 0  | Bluetooth (nSHUTD)
B13 | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
B14 | AF     | PP   | 100MHZ | PULLDOWN | 9  | Backlight (TIM12)
B15 | AF     | PP   | 100MHZ | NONE     | 5  | Microphone (I2S SD)

# GPIO C

Pin | Mode   | Type | Speed  | PuPd     | AF | Purpose 
----|--------|------|--------|----------|----|---------
C0  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
C1  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
C2  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
C3  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
C4  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
C5  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
C6  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
C7  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
C8  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
C9  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
C10 | AF     | PP   | 50MHZ  | NONE     | 7  | Debug (USART3 TX)
C11 | AF     | PP   | 50MHZ  | NONE     | 7  | Debug (USART3 RX)
C12 | INPUT  | PP   | 2MHZ   | NONE     | 0  | 
C13 | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
C14 | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
C15 | ANALOG | PP   | 2MHZ   | NONE     | 0  | 

# GPIO D

Pin | Mode   | Type | Speed  | PuPd     | AF | Purpose 
----|--------|------|--------|----------|----|---------
D0  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D2)
D1  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D3)
D2  | OUTPUT | PP   | 100MHZ | NONE     | 0  | 
D3  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC CLK)
D4  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC NOE)
D5  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC NWE)
D6  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC NWAIT)
D7  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC NE1)
D8  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D13)
D9  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D14)
D10 | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D15)
D11 | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC A16)
D12 | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC A17)
D13 | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC A18)
D14 | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D0)
D15 | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D1)

# GPIO E

Pin | Mode   | Type | Speed  | PuPd     | AF | Purpose 
----|--------|------|--------|----------|----|---------
E0  | INPUT  | PP   | 2MHZ   | NONE     | 0  | 
E1  | AF     | OD   | 50MHZ  | NONE     | 8  | Smartstrap (UART8 TX)
E2  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC A23)
E3  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC A19)
E4  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC A20)
E5  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC A21)
E6  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC A22)
E7  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D4)
E8  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D5)
E9  | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D6)
E10 | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D7)
E11 | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D8)
E12 | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D9)
E13 | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D10)
E14 | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D11)
E15 | AF     | PP   | 100MHZ | NONE     | 12 | NOR Flash (FMC D12)

# GPIO F

Pin | Mode   | Type | Speed  | PuPd     | AF | Purpose 
----|--------|------|--------|----------|----|---------
F0  | OUTPUT | PP   | 2MHZ   | NONE     | 4  | Magnetometer (I2C2 SDA)
F1  | OUTPUT | PP   | 2MHZ   | NONE     | 4  | Magnetometer (I2C2 SCL)
F2  | OUTPUT | OD   | 50MHZ  | NONE     | 0  | 
F3  | OUTPUT | OD   | 50MHZ  | NONE     | 0  | 
F4  | OUTPUT | PP   | 2MHZ   | NONE     | 0  | Vibrate
F5  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
F6  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
F7  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
F8  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
F9  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
F10 | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
F11 | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
F12 | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
F13 | OUTPUT | PP   | 2MHZ   | NONE     | 0  | 
F14 | INPUT  | PP   | 2MHZ   | NONE     | 0  | 
F15 | ANALOG | PP   | 2MHZ   | NONE     | 0  | 

# GPIO G

Pin | Mode   | Type | Speed  | PuPd     | AF | Purpose 
----|--------|------|--------|----------|----|---------
G0  | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
G1  | INPUT  | PP   | 2MHZ   | PULLUP   | 0  | Buttons (select)
G2  | INPUT  | PP   | 2MHZ   | PULLUP   | 0  | Buttons (down)
G3  | INPUT  | PP   | 2MHZ   | PULLUP   | 0  | Buttons (up)
G4  | INPUT  | PP   | 2MHZ   | NONE     | 0  | Buttons (back)
G5  | INPUT  | PP   | 2MHZ   | NONE     | 0  | 
G6  | INPUT  | PP   | 2MHZ   | NONE     | 0  | 
G7  | INPUT  | PP   | 2MHZ   | PULLUP   | 0  | 
G8  | OUTPUT | PP   | 25MHZ  | NONE     | 0  | Display (chip select)
G9  | INPUT  | PP   | 2MHZ   | NONE     | 0  | Display (done output)
G10 | INPUT  | PP   | 2MHZ   | NONE     | 0  | Display (intn output)
G11 | ANALOG | PP   | 2MHZ   | NONE     | 0  | 
G12 | ANALOG | PP   | 25MHZ  | NONE     | 5  | Display (SPI6 MISO)
G13 | AF     | PP   | 25MHZ  | NONE     | 5  | Display (SPI6 SCK)
G14 | AF     | PP   | 25MHZ  | NONE     | 5  | Display (SPI6 MOSI)
G15 | OUTPUT | OD   | 25MHZ  | NONE     | 0  | Display (reset)