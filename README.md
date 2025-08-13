# 0812笔记总结

### ARM ST  
* ARM(Advanced RISC Machines)高级精简指令集微处理器，是一个内核，并不是我们通常看到的包装后的芯片；其实ARM是一个全球领先的32位嵌入式RISC芯片内核设计公司，RISC-精简指令集计算机特点是所有指令的格式都是一样的，所有指令的指令周期也是一样的；ARM本身并不生产和销售芯片，全球顶级的芯片制造公司例如Actel,TI,Fujitsu,NXP等均购买ARM的内核，结合各自的技术优势进行生产的实践。也就是说，ARM只出售芯片的技术授权，它负责的是芯片内核的架构设计。
* ST 意法半导体，全球领先的半导体设计与制作企业。stm32使用的是ARM公司的32-bit ARM Cortex MUCs
* STM32F405RGT6  STM32H723ZET6(主频更高)
### stm32f405
* 数据手册
* 总线：
![图片1](1.png)
主系统由32位多层AHB总线矩阵构成，总线矩阵用于主控总线之间的访问仲裁管理。仲裁采取循环调度算法。总线矩阵可实现以下部分互联：  
八条主控总线：Cortex-M4内核I总线，D总线和S总线；DMA1存储器总线，DMA2存储器总线；DMA2外设总线；以太网DMA总线；USB OTG HS DMA总线  
七条被控总线：内部FLASH ICode总线；内部FLASH DCode总线；主要内部SRAM1；辅助内部SRAM2；辅助内部SRAM3；AHB1外设和AHB2外设；FSMC
* 时钟：时钟系统是CPU的脉搏，STM32F4的时钟系统比较复杂，有很多个时钟源
在STM32F4中，有5个重要的时钟源，为HSI、HSE、LSI、LSE、PLL。其中PLL实际是分为两个时钟源，分别是主PLL和专用PLL  
从时钟频率来分可以分为高速时钟源和低速时钟源，在这5个中 HSI、HSE、PLL是高速时钟，LSI、LSE是低速时钟；从来源可以分为外部时钟源和内部时钟源，其中HSE、LSE是外部时钟源，其他是内部时钟源  
对于STM32F4的时钟系统初始化时在system_stm32f4xx.c中的SystemInit()函数中完成的  

* keil 内核公司提供的开发软件，支持度高
### cubeMX keil 创建工程的基本流程
### GPIO 蜂鸣器  
（详细见代码实现）