Welcome to the eRTK wiki!

I developed a real time kernel about 25 Years ago for the at that time popular CPUs Zilog Z80/Z180 and Hitachi HD64180.
It provided dynamic priorities, round robin for tasks with same priority and the standard functionalities like semaphores and event flags and a full interrupt driven support for the Z180 peripherals.  
Now i began to port it for Atmel AVR ATMega and similar MCUs.
It seems possible to support the ATxmega family too.

My plan is to make it configurable for the AVRs first, then going on to other popular chips.
Until now i am testing on ATMega2560 with 256k Flash, porting to the others seem only to adapt program counter size 24/16Bit and the several timer/conter derivates.

Technical Details:

The operating principle is simple: Highest priority task always runs.

And if there are more than one with highest priority and ready to run then they are switched to active one by one in the round robin principle.

If the highest priority task gets work done it gives control back to scheduler and the next highest priority task gets the cpu.

A system timer interrupt gives control to the scheduler at a given rate of 1000Hz, timer granularity is 1ms.

There is a configurably back trace to see what system load appeared in the last hundred milliseconds. 

An system overload detector is configurable too, if one wants to guarantee that the embedded system always has some spare cpu cycles.

The scheduler holds a chain of task control blocks "tcds" which are forward and backwards chained by pointers.

If a task gets ready for running it will be chain in this at a place chosen by its priority. Highest priority task is first in chain, idle task is always the last one.

Within the task control blocks there are some further informations like a task timer for getting it suspended for an amount of time.
