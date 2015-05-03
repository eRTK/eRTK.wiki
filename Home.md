Welcome to the eRTK wiki!

I developed a real time kernel about 25 Years ago for the at that time popular CPUs Zilog Z80/Z180 and Hitachi HD64180.
It provided dynamic priorities, round robin for tasks with same priority and the standard functionalities like semaphores and event flags and a full interrupt driven support for the Z180 peripherals.  
Now i began to port it for Atmel AVR ATMega and similar MCUs.
It seems possible to support the ATxmega family too.

My plan is to make it configurable for the AVRs first, then going on to other popular chips.
Until now i am testing on ATMega2560 with 256k Flash, porting to the others seem only to adapt program counter size 24/16Bit and the several timer/conter derivates.

