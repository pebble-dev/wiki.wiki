# Snowy GPIO Configuration
Configuration extracted from the GPIO pins of a Pebble Time. Covers GPIO setup (input, pullup etc) to EXTI external interrupt configuration

Configuration has been determined from a combination of reversing and dumping real hardware  
This page is not yet complete, it is growing as we learn more.

    EXTI Configuration
    IMR;    /*!< EXTI Interrupt mask register,            Address offset: 0x00 */
    EMR;    /*!< EXTI Event mask register,                Address offset: 0x04 */
    RTSR;   /*!< EXTI Rising trigger selection register,  Address offset: 0x08 */
    FTSR;   /*!< EXTI Falling trigger selection register, Address offset: 0x0C */
    SWIER;  /*!< EXTI Software interrupt event register,  Address offset: 0x10 */
    PR;     /*!< EXTI Pending register,                   Address offset: 0x14 */

###IMR:  
0x0040121e

External interrupt enabled on Lines:

    Line1, Line2, Line3, Line4, Line9, Line12

This means buttons use Line1-4  
Line9 - reset

###EMR:  
0x00000000 

###RTSR:  
0x0040401e  
Pins triggered on a rising edge

    Line1, Line2, Line3, Line4, Line15

###FTSR:  
0x0000161e

Pins triggered on a falling edge

    Line1, Line2, Line3, Line4, Line9, Line10, Line12

###SWIER:  
0x00000000

###PR:  
0x00400000

## GPIO Configuration

    typedef struct
    {
      __IO uint32_t MODER;    /*!< GPIO port mode register,               Address offset: 0x00      */
      __IO uint32_t OTYPER;   /*!< GPIO port output type register,        Address offset: 0x04      */
      __IO uint32_t OSPEEDR;  /*!< GPIO port output speed register,       Address offset: 0x08      */
      __IO uint32_t PUPDR;    /*!< GPIO port pull-up/pull-down register,  Address offset: 0x0C      */
      __IO uint32_t IDR;      /*!< GPIO port input data register,         Address offset: 0x10      */
      __IO uint32_t ODR;      /*!< GPIO port output data register,        Address offset: 0x14      */
      __IO uint16_t BSRRL;    /*!< GPIO port bit set/reset low register,  Address offset: 0x18      */
      __IO uint16_t BSRRH;    /*!< GPIO port bit set/reset high register, Address offset: 0x1A      */
      __IO uint32_t LCKR;     /*!< GPIO port configuration lock register, Address offset: 0x1C      */
      __IO uint32_t AFR[2];   /*!< GPIO alternate function registers,     Address offset: 0x20-0x24 */
    } GPIO_TypeDef;


###GPIOA GPIOA_BASE 0x40020000  
0x03fea97c 0x00000000 0x0000aa00 0x00000080 0x0000ffff 0x00000010 0x00000000 0x00000000 0x55500000 0x00000000

    PIN     | Mode       | Type | Speed | Pull |
    GPIO_ 0 | IN         | PP   | 2MHZ  | None |
    GPIO_ 1 | Analog     | PP   | 2MHZ  | None |
    GPIO_ 2 | Analog     | PP   | 2MHZ  | None |
    GPIO_ 3 | OUT        | PP   | 2MHZ  | P-Dn |
    GPIO_ 4 | OUT        | PP   | 50MHZ | None |
    GPIO_ 5 | AF         | PP   | 50MHZ | None |
    GPIO_ 6 | AF         | PP   | 50MHZ | None |
    GPIO_ 7 | AF         | PP   | 50MHZ | None |
    GPIO_ 8 | AF         | PP   | 2MHZ  | None |
    GPIO_ 9 | Analog     | PP   | 2MHZ  | None |
    GPIO_10 | Analog     | PP   | 2MHZ  | None |
    GPIO_11 | Analog     | PP   | 2MHZ  | None |
    GPIO_12 | Analog     | PP   | 2MHZ  | None |
    GPIO_13 | IN         | PP   | 2MHZ  | None |
    GPIO_14 | IN         | PP   | 2MHZ  | None |

###GPIOB GPIOB_BASE 0x40020400  
0x9febec3f 0x00000240 0xf038e000 0x00000000 0x0000ffff 0x00000000 0x00000000 0x00000000 0xc4000000 0x59000540

    PIN     | Mode       | Type | Speed  | Pull |
    GPIO_ 0 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 1 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 2 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 3 | IN         | PP   | 2MHZ   | None |
    GPIO_ 4 | IN         | PP   | 2MHZ   | None |
    GPIO_ 5 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 6 | AF         | OD   | 50MHZ  | None |
    GPIO_ 7 | Analog     | PP   | 100MHZ | None |
    GPIO_ 8 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 9 | AF         | OD   | 50MHZ  | None |
    GPIO_10 | AF         | PP   | 100MHZ | None |
    GPIO_11 | Analog     | PP   | 2MHZ   | None |
    GPIO_12 | Analog     | PP   | 2MHZ   | None |
    GPIO_13 | Analog     | PP   | 2MHZ   | None |
    GPIO_14 | OUT        | PP   | 100MHZ | None |

###GPIOC GPIOC_BASE 0x40020800  
0xfcafffff 0x00000000 0x00a00000 0x00000000 0x0000ffff 0x00000000 0x00000000 0x00000000 0x00000000 0x00007700

    PIN     | Mode       | Type | Speed  | Pull |
    GPIO_ 0 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 1 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 2 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 3 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 4 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 5 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 6 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 7 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 8 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 9 | Analog     | PP   | 2MHZ   | None |
    GPIO_10 | AF         | PP   | 50MHZ  | None |
    GPIO_11 | AF         | PP   | 50MHZ  | None |
    GPIO_12 | IN         | PP   | 2MHZ   | None |
    GPIO_13 | Analog     | PP   | 2MHZ   | None |
    GPIO_14 | Analog     | PP   | 2MHZ   | None |

###GPIOD GPIOD_BASE 0x40020C00  
GDB>x/10 0x40020C00  
0xffffbfdf 0x00000000 0xffffffff 0x00000000 0x0000ffff 0x00000004 0x00000000 0x00000000 0xccccc0cc 0xcccccccc

    PIN     | Mode       | Type | Speed  | Pull |
    GPIO_ 0 | Analog     | PP   | 100MHZ | None |
    GPIO_ 1 | Analog     | PP   | 100MHZ | None |
    GPIO_ 2 | OUT        | PP   | 100MHZ | None |
    GPIO_ 3 | Analog     | PP   | 100MHZ | None |
    GPIO_ 4 | Analog     | PP   | 100MHZ | None |
    GPIO_ 5 | Analog     | PP   | 100MHZ | None |
    GPIO_ 6 | Analog     | PP   | 100MHZ | None |
    GPIO_ 7 | AF         | PP   | 100MHZ | None |
    GPIO_ 8 | Analog     | PP   | 100MHZ | None |
    GPIO_ 9 | Analog     | PP   | 100MHZ | None |
    GPIO_10 | Analog     | PP   | 100MHZ | None |
    GPIO_11 | Analog     | PP   | 100MHZ | None |
    GPIO_12 | Analog     | PP   | 100MHZ | None |
    GPIO_13 | Analog     | PP   | 100MHZ | None |
    GPIO_14 | Analog     | PP   | 100MHZ | None |

###GPIOE GPIOE_BASE 0x40021000  
GDB>x/10 0x40021000  
0xffffffff 0x00000000 0xfffffff0 0x00000000 0x0000ffff 0x00000000 0x00000000 0x00000000 0xcccccc00 0xcccccccc

    PIN     | Mode       | Type | Speed  | Pull |
    GPIO_ 0 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 1 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 2 | Analog     | PP   | 100MHZ | None |
    GPIO_ 3 | Analog     | PP   | 100MHZ | None |
    GPIO_ 4 | Analog     | PP   | 100MHZ | None |
    GPIO_ 5 | Analog     | PP   | 100MHZ | None |
    GPIO_ 6 | Analog     | PP   | 100MHZ | None |
    GPIO_ 7 | Analog     | PP   | 100MHZ | None |
    GPIO_ 8 | Analog     | PP   | 100MHZ | None |
    GPIO_ 9 | Analog     | PP   | 100MHZ | None |
    GPIO_10 | Analog     | PP   | 100MHZ | None |
    GPIO_11 | Analog     | PP   | 100MHZ | None |
    GPIO_12 | Analog     | PP   | 100MHZ | None |
    GPIO_13 | Analog     | PP   | 100MHZ | None |
    GPIO_14 | Analog     | PP   | 100MHZ | None |

###GPIOF GPIOF_BASE 0x40021400  
GDB>x/10 0x40021400  
0xcffffd55 0x0000000c 0x080000a0 0x00000000 0x0000ffff 0x0000000c 0x00000000 0x00000000 0x00000000 0x00000000

    PIN     | Mode       | Type | Speed  | Pull |
    GPIO_ 0 | OUT        | PP   | 2MHZ   | None |
    GPIO_ 1 | OUT        | PP   | 2MHZ   | None |
    GPIO_ 2 | OUT        | OD   | 50MHZ  | None |
    GPIO_ 3 | OUT        | OD   | 50MHZ  | None |
    GPIO_ 4 | OUT        | PP   | 2MHZ   | None |
    GPIO_ 5 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 6 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 7 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 8 | Analog     | PP   | 2MHZ   | None |
    GPIO_ 9 | Analog     | PP   | 2MHZ   | None |
    GPIO_10 | Analog     | PP   | 2MHZ   | None |
    GPIO_11 | Analog     | PP   | 2MHZ   | None |
    GPIO_12 | Analog     | PP   | 2MHZ   | None |
    GPIO_13 | Analog     | PP   | 50MHZ  | None |
    GPIO_14 | IN         | PP   | 2MHZ   | None |

###GPIOG GPIOG_BASE 0x40021800  
0x6bc13c03 0x00008000 0x55010000 0x00004054 0x0000f9ff 0x00008100 0x00000000 0x00000000 0x00000000 0x05550000

    -----------------------------------------------------------
    PIN     | Mode       | Type | Speed  | Pull | In   | Out  |
    -----------------------------------------------------------
    GPIO_ 0 | Analog     | PP   | 2MHZ   | None | High | Low  |
    GPIO_ 1 | IN         | PP   | 2MHZ   | P-Up | High | Low  |
    GPIO_ 2 | IN         | PP   | 2MHZ   | P-Up | High | Low  |
    GPIO_ 3 | IN         | PP   | 2MHZ   | P-Up | High | Low  |
    GPIO_ 4 | IN         | PP   | 2MHZ   | None | High | Low  |
    GPIO_ 5 | Analog     | PP   | 2MHZ   | None | High | Low  |
    GPIO_ 6 | Analog     | PP   | 2MHZ   | None | High | Low  |
    GPIO_ 7 | IN         | PP   | 2MHZ   | P-Up | High | Low  |
    GPIO_ 8 | OUT        | PP   | 25MHZ  | None | High | High |
    GPIO_ 9 | IN         | PP   | 2MHZ   | None | Low  | Low  |
    GPIO_10 | IN         | PP   | 2MHZ   | None | Low  | Low  |
    GPIO_11 | Analog     | PP   | 2MHZ   | None | High | Low  |
    GPIO_12 | Analog     | PP   | 25MHZ  | None | High | Low  |
    GPIO_13 | AF         | PP   | 25MHZ  | None | High | Low  |
    GPIO_14 | AF         | PP   | 25MHZ  | None | High | Low  |
    GPIO_15 | OUT        | OD   | 25MHZ  | None | High | High |

