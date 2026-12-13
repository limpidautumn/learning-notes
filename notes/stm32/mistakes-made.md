# 又犯错了

这不是 STM32 的某个外设。

这里记录我在做 STM32 开发时犯的错误。

**2026-11-06T15:58:09+08:00**

用 HAL_UART_Transmit_DMA 时，忘记开 USART2 global interrupt (USART2_IRQn)，导致 huart2.state 始终处于 BUSY_TX。

**2026-12-12T22:30:07+08:00**

初始化定时器时，误将 ARR 配置为 0，导致 UEV 无法产生。同时启用了 auto-reload preload。后期调整 ARR，没有 PWM 输出。

> **RM0008 Rev 21 §15.4.12**
> 
> The counter is blocked while the auto-reload value is null.

参考: [RM0008 - ST](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), [RM0360 - ST](https://www.st.com/resource/en/reference_manual/rm0360-stm32f030x4x6x8xc-and-stm32f070x6xb-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), [Stack Overflow 66402254](https://stackoverflow.com/questions/66363735/stm32-timer-auto-reload-preload/66402254)
