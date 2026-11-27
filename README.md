\# STM32F401RE Bare-Metal Timer Interrupt and GPIO



\## 1. Project Overview



This project demonstrates \*\*timer interrupt programming using the TIM2 peripheral on the STM32F401RE microcontroller\*\*, implemented through bare-metal register-level programming in C.



The main objective is to understand how hardware timers generate periodic interrupts and how the processor executes an Interrupt Service Routine (ISR) without requiring continuous polling.



This project builds on my previous STM32 external interrupt (EXTI0) implementation.



In my previous project, I explored external interrupts triggered by GPIO events. Here, I move towards internal peripheral interrupts using the STM32 timer.



\## 2. Hardware and Development Environment



\- \*\*Microcontroller:\*\* STM32F401RE

\- \*\*Development Board:\*\* NUCLEO-F401RE

\- \*\*IDE:\*\* STM32CubeIDE

\- \*\*Programming Language:\*\* C

\- \*\*Programming Approach:\*\* Bare-metal register-level programming

\- \*\*Libraries:\*\* No HAL peripheral drivers or CMSIS peripheral driver structures



\## 3. Project Functionality



The project uses the TIM2 peripheral to generate periodic update interrupts.



\- PA5 is configured as a GPIO output and connected to the onboard LED.

\- TIM2 is configured with a prescaler of 83.

\- The timer auto-reload value (ARR) is configured to 499999.

\- The timer update interrupt is enabled through the DIER register.

\- The TIM2 interrupt is enabled in the NVIC.

\- When the timer reaches its auto-reload value, an update interrupt is generated.

\- The interrupt handler clears the update interrupt flag and invokes a registered callback function.

\- The callback toggles the onboard LED connected to PA5.



With the configured 84 MHz TIM2 clock, the timer counter runs at 1 MHz. Therefore, an update interrupt occurs every 500 ms.



The LED changes state every 500 ms, producing a complete ON-OFF cycle approximately every second.



\## 4. Timer Configuration



| Parameter | Configuration |

|---|---|

| Timer peripheral | TIM2 |

| Timer input clock | 84 MHz |

| Prescaler (PSC) | 83 |

| Counter frequency | 1 MHz |

| Auto-reload value (ARR) | 499999 |

| Update interrupt | Enabled |

| NVIC interrupt | TIM2 |

| Interrupt interval | 500 ms |



\## 5. Interrupt Execution Flow



1\. Configure the system clock to 84 MHz.

2\. Configure PA5 as a GPIO output.

3\. Enable the TIM2 peripheral clock through RCC.

4\. Configure the TIM2 prescaler.

5\. Generate an update event to load the prescaler value.

6\. Configure the auto-reload register.

7\. Enable the update interrupt in TIM2\_DIER.

8\. Enable the TIM2 interrupt in the NVIC.

9\. Register the callback function.

10\. Start TIM2 using the CR1 register.

11\. When the counter reaches the auto-reload value, TIM2 generates an update event.

12\. The processor executes `TIM2\_IRQHandler()`.

13\. The ISR clears the update interrupt flag and calls the registered callback.

14\. The callback toggles the PA5 LED.



\## 6. Important Registers Used



| Register | Purpose |

|---|---|

| RCC\_APB1ENR | Enables the TIM2 peripheral clock |

| TIM2\_PSC | Sets the timer prescaler |

| TIM2\_ARR | Sets the auto-reload value |

| TIM2\_EGR | Generates an update event to load configuration |

| TIM2\_DIER | Enables timer update interrupts |

| TIM2\_SR | Contains timer status and interrupt flags |

| TIM2\_CR1 | Controls timer operation |

| TIM2\_CNT | Holds the current counter value |

| NVIC\_ISER0 | Enables the TIM2 interrupt in the NVIC |

| GPIOA\_MODER | Configures PA5 as an output |

| GPIOA\_BSRR | Sets or resets the GPIO output |



\## 7. Callback-Based Interrupt Handling



One important part of this project is the use of a callback function.



Instead of placing all application-specific operations directly inside the timer interrupt handler, a callback function is registered.



\### Callback registration



```c

void My\_Timer\_Callback(void)

{

&#x20;   GPIO\_Toggle(GPIOA, 5);

}



Timer\_RegisterCallback(My\_Timer\_Callback);

```



\### Timer interrupt handler



```c

void TIM2\_IRQHandler(void)

{

&#x20;   TIM2\_SR \&= \~(1U << 0);



&#x20;   if (timer\_callback != 0)

&#x20;   {

&#x20;       timer\_callback();

&#x20;   }

}

```



The callback mechanism separates the timer interrupt handling from the application-specific action.



This provides a simple foundation for building reusable peripheral drivers.



\## 8. Project Structure



```text

timer\_interrupt\_gpio/

│

├── Inc/

│   ├── gpio.h

│   ├── timer.h

│   └── stm32f401\_baremetal.h

│

├── Src/

│   ├── main.c

│   ├── gpio.c

│   ├── timer.c

│   └── stm32f401\_baremetal.c

│

├── Startup/

│   └── startup\_stm32f401retx.s

│

├── STM32F401RETX\_FLASH.ld

├── STM32F401RETX\_RAM.ld

└── README.md

```



\## 9. Key Concepts Learned



Through this project, I gained practical understanding of:



\- Hardware timer operation and periodic update events.

\- Prescaler and auto-reload register configuration.

\- Timer peripheral clock enable through RCC.

\- Timer update interrupt generation.

\- Enabling peripheral interrupts through NVIC.

\- Interrupt Service Routine execution.

\- Timer status flags and interrupt flag clearing.

\- Callback function registration and execution.

\- Separating peripheral driver functionality from application logic.

\- Using timer interrupts instead of continuously polling a timer condition.



\## 10. Learning Progression and Future Improvements



This project is a continuation of my STM32 bare-metal learning journey.



\- \*\*Previous project:\*\* External GPIO interrupt using EXTI0.

\- \*\*Current project:\*\* Periodic timer interrupt using TIM2.



My goal is to understand how STM32 peripherals work internally and gradually develop reusable bare-metal drivers.



\### Planned improvements



\- Implement timer-based periodic task scheduling.

\- Explore multiple timer configurations.

\- Understand interrupt priorities and preemption.

\- Implement UART interrupt-driven communication.

\- Explore DMA and more advanced peripheral interactions.

\- Improve callback handling and interrupt safety.



\---



\*\*Project Status:\*\* Initial TIM2 interrupt and GPIO callback implementation completed.



\*\*Platform:\*\* STM32F401RE / NUCLEO-F401RE

