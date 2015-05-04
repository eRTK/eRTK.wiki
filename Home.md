**Welcome to the eRTK wiki!**

The purpose of Embedded RealTime Kernel eRTK is giving real time capabilities to Micros when normal tasking with cooperative processing in a large main loop and tens or hundreds of state machines isn't "good enough".
With a (e)RTK one can give priorities to tasks.
Important actions like control of an electrical/mechanical process in real time is higher in importance than storing data to an SD Card storage or drawing the graphical elements on a display. 
There are some real time kernels available but if You don't want them for several reasons you might take a look at eRTK because of its very small needs of ressources and its transparent concept.

**History:**

I developed a real time kernel about 25 Years ago for the at that time popular CPUs Zilog Z80/Z180 and Hitachi HD64180.
It was used in an electronic balance for weighing waste containers on lorries. It had to control hydraulic units and steering motors in real time and also to do some communication protocols to periperals like RFID units or intelligent data storage units in real time. A user interface needed to be served too. 
It provided dynamic priorities, round robin for tasks with same priority and the standard functionalities like semaphores and event flags and a full interrupt driven support for the Z180 peripherals.  
In 2015 i begun to port it for Atmel AVR ATMega and similar MCUs.
It seems possible to support the ATxmega family too.

**Goals:**

My plan is to make it configurable for the AVRs first, then going on to other popular chips if needed.
Until now i am testing on ATMega2560 with 256k Flash, porting to the others seem only to adapt program counter size 24/16Bit and the several timer/conter derivates.

**Technical Details:**

The operating principle is simple: Highest priority task always runs.

And if there are more than one with highest priority and ready to run then they are switched to active one by one in the round robin principle.

If the highest priority task gets work done it gives control back to scheduler and the next highest priority task gets the cpu.

A system timer interrupt gives control to the scheduler at a given rate of 1000Hz, timer granularity is 1ms.

The scheduler holds a chain of task control blocks "tcds" which are forward and backwards chained by pointers.

If a task gets ready for running it will be chain in this at a place chosen by its priority. Highest priority task is first in chain, idle task is always the last one.

Within the task control blocks there are some further informations like a task timer for getting it suspended for an amount of time.

There is a configurably back trace to see what system load appeared in the last hundreds milliseconds. 

An system overload detector is configurable too, if one wants to guarantee that the embedded system always has some spare cpu cycles.
Alternatively the power saving funktions and sleep modes can be used in production code.

The most code is written in plain C for AVR GCC, Atmel Studio can be used.
Some code in assembly language is embedded and needs to be adapted when porting to other MCU types.

**Performance and Ressources:**

At a system clock rate of 16MHz on an ATMega256 i get a system load of less than 1% for eRTK.
* Flash usage: less than 4k
* RAM usage: some ten bytes, 256 bytes per task and trace memory if used
* EEPROM usage: 0

Sample with two Tasks (256 Bytes stack) and 256 words trace buffer on ATMega256

Program Memory Usage 	:	3488 bytes   1,3 % Full

Data Memory Usage 	:	1364 bytes   16,7 % Full
