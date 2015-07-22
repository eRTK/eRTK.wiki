**Welcome to the eRTK wiki!**

The purpose of Embedded RealTime Kernel eRTK is giving real time capabilities to Micros when normal tasking with cooperative processing in a large main loop and tens or hundreds of state machines isn't "good enough".
With an (e)RTK one can give dynamic priorities to tasks.
Important actions like control of an electrical/mechanical process in real time is higher in importance than storing data to an SD Card storage or drawing the graphical elements on a display. 
There are some real time kernels available but if You don't want them for several reasons you might take a look at eRTK because of its very small needs of ressources and its transparent concept.

***

[Here the source documentation is found](http://ertk.github.io/eRTK/)

***


**History:**

I developed a real time kernel with dynamic task priorities in 1992 for the at that time popular CPUs Zilog Z80/Z180 and Hitachi HD64180.
It was used in an electronic balance for weighing waste containers on lorries. It had to control hydraulic units and steering motors in real time and also to do some communication protocols to periperals like RFID units or intelligent data storage units in real time. A user interface needed to be served too. 
It provided dynamic priorities, round robin for tasks with same priority and the standard functionalities like semaphores and event flags and a full interrupt driven support for the Z180 peripherals.  
In 2015 i begun to port it for Atmel AVR ATMega and similar MCUs.
It seems possible to support the ATxmega family too (ATxmega384 can be choosen, no tested on real chip yet).

***

**Goals:**

My plan is to make it configurable for the AVRs first, then going on to other popular chips if needed.
Until now i am testing on ATMega2560 with 256k Flash, porting to the others seems only to be an adopt of program counter size 24/16Bit and the several timer/counter derivates.
Now porting for ARM Cortex M0+ is realized on SAMD21 the other Cortex seem to be interesting too.

***

**Technical Details:**

The operating principle is simple: **Highest priority task always runs.**

**Scheduling Algorithm:**

Example:

If there are only two tasks declared with same prio>0 and both are willing to work continuous a time slice switching between them in system clock rate (1ms) will appear. 

task1 runs 1ms, task2 runs 1ms, task1 runs 1ms and so on.

If one of them does a blocking system call like eRTK_wait() it will suspend until the condition is met and the other task will continue to work. If the second does suspend too the next lower task priority will get cpu time, in this example only idle task exist so that will go running until a higher priority task will get ready again. The blocking conditions can be time conditions or release of a semaphore or i/o events like raise of a voltage or receive of a character by a uart or spi.

And if there are more than one task with highest priority and ready to run then they are switched to active one by one in the round robin principle in time slices by system clock frequency.

If the highest priority task gets work done it gives control back to scheduler and the next highest priority task gets the cpu.

A system timer interrupt gives control to the scheduler at a given rate of 1000Hz, timer granularity is 1ms.

Asynchronous events like voltage raise on a digital input or character received in an uart or some others can set suspended tasks to ready again without awaiting the next time slice when executing some system calls before.

The scheduler holds a chain of task control blocks "tcds" which are forward and backward chained by pointers.

If a task gets ready for running it will be chained in this at a place chosen by its priority. 
Highest priority task is first in chain, idle task is always the last one.

Principle of ready task list:

Pointer **pTskRdy** is never zero and points to a ready task tcb at least tcd[0]==idle task is there.

If a task gets ready for running it will be chained in that list in fact before a task with smaller priority.

Starting with pTskRdy->tcd[0]->0 

it will turn to 

pTskRdy->tcd[x]->tcd[0]->0 \( if tcd[x].prio>0 \).

If tcd[y].prio > tcd[x].prio 

it turns to 

pTskRdy->tcd[y]->tcd[x]->tcd[0]->0 

else 

pTskRdy->tcd[x]->tcd[y]->0.

And so on.

When scheduler runs it looks if tcd[akttask] is still chained in that list.

If not it takes first entry ( **highest prio task always runs** ),
else it looks if the successor has same priority ( round robin ).

If so it takes the successor ( switch to next task in this priority level )
if not it takes first entry in task queue ( always the one with highest priority ).

**Initial state only with idle task:**

    pTskRdy-->tcd[0]
              pnext=0
              pbefore=0

  task2 gets ready to run -> insertat\( this=&tcd[0], new=&tcd[2] \)
 
              new          this
    pTskRdy-->tcd[2]       tcd[0]
              pnext------->pnext=0
              pbefore=0 <--pbefore  
               
  task1 gets ready too -> insertat( this=&tcd[0], new=&tcd[1] )

                           new          this
    pTskRdy-->tcd[2]       tcd[1]       tcd[0]
              pnext------->pnext------->pnext=0
              pbefore=0 <--pbefore<-----pbefore

Within the task control blocks there are some further informations like a task timer for getting it suspended for an amount of time.

System idle time can be measured in 1ms quantities with 1µs resolution.

There is a configurably back trace to see what system load appeared in the last hundreds milliseconds. 

A system overload detector is configurable too, if one wants to guarantee that the embedded system always has some spare cpu cycles.
Alternatively the power saving funktions and sleep modes can be used in production code.

The most code is written in plain C for AVR GCC, Atmel Studio can be used.
Some code in assembly language is embedded and needs to be adapted when porting to other MCU types.

***

**Task switch mechanism:**

Each task has its own stack (normaly 256Bytes, 256 Words on ARM). 
If scheduler does a process suspend the task context e.g. the cpu registers and state are pushed on that stack and finally the stack pointer for that task is noticed.
The stack pointer of the ready to run task is loaded and process context is restored by loading back the the cpu registers and state from task stack. 

At last a return opcode back to task code is executed and task continues to do its work.

Interrupts have to be enabled all the time to guarantee short reaction time. Inside interrupt handlers the interrupt disabled state has to be as short as possible. 

Interrupt disabled actions below 30µs ~8*30==240 machine instructions (AVR) can be realized,
ARM should be faster.

***

**Performance and Ressources:**

At a system clock rate of 16MHz on an ATMega256 i get a system load of less than 1% for eRTK.
* Flash usage: less than 4k
* RAM usage: some ten bytes, 256 bytes per task and trace memory if used
* EEPROM usage: 0

Sample with two Tasks (256 Bytes stack) and 256 words trace buffer on ATMega256

Program Memory Usage 	:	3488 bytes   1,3 % Full

Data Memory Usage 	:	1364 bytes   16,7 % Full

This is for the eRTK kernel only. 

If drivers like uart are used there will be an increase of ressource usage.

If one would save energy the system interrupt rate could be reduced, perhaps 100Hz is enough for mobile or battery driven applications.

***

**Additional Modules:**

**ADC Sequencer for ATmega**

One would get some analog measures computed too. 
The best way was if the channels were computed the same time
but this isn't possible because of only one AD converter and a channel multiplexer (mux). 

So what can be done is using the highest sample rate and scan some channels one after the others. 

The ADC generates an end of conversion interrupt which can be used for switching to the next channel and start next conversion.

Here are adc control blocks used in which the desired scan rate divisor can be adjusted. 
The sequencer ist started with system clock (1000Hz) and this is the highest possible adc scan rate for a channel.
If one need lower data rates the parameter scaler directly gives the clock divisor,
so with scaler=10 the sample rate would be 100Hz for this channel.

Care must be taken that all conversion times added are smaller than system clock intervall.

So at 104us conversion time only 9 channels in 1ms are possible. 

If more needed incrase adc clock ore reduce precision.

The adc conversion results can be delivered by adc_get() for returning last result directly
oder adc_wait() with suspending until the next conversion result is ready.

This is usable if e.g. one needs a 100Hz adc scan rate on a signal and wants event driven processing of that
when conversion is ready:


  while( 1 ) {

    val=adc_wait( channel ) {

      process( val );

     }

   }

If a scaler of 0 is set a conversion ist only started if a task has done a adc_wait call on this channel.
This prevents from unnecessary activity when only conversion at specific times is needed.

***

**UART**

The asynchronous serial receiver and transmitter units are supported full interrupt driven.

Up to four (Atmega256x) units are supported, enable them by doing a #define UARTx_BAUD.

A #define UART4_BAUD 9600 enables Uart4 with this speed.

Using an open( UART4 ) gives a handle to this which can be used in read/write functions.

In a read a buffer and a number of bytes are required. 

The additional timeout forces this function to return after this time if not enough bytes are read. 

If enough bytes are read it returns immediately. 

If called with a buffer=0 only the receive buffer is cleared, all old bytes are deleted.

A write call returns immediately if the number of bytes to be written fits the transmit buffer. 

If not will suspend until the last subset of bytes to be written fits the buffer. 

The bytes are transported interrupt driven in background.



