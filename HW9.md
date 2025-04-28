
### Multicore

The RP2350 has four CPUs, of which you can use two ARM or two RISCV at any time. RISCV is the more recently developed technology, and probably on this chip for more educational purposes than anything else, but maybe RISCV will be an ARM killer and more popular in a few years.  

The ARM CPUs are named Core 0 and Core 1. So far we have only used Core 0, and Core 1 has been asleep. You may want to use both cores when it makes sense in your project to separate functionality, like sensing from communication or lots of math. 

The complication that arises with using multiple cores is sharing memory. How does one core safely change memory that the other core may access? For instance, writing the value of a long or double takes 2 clock cycles, so what if Core 0 writes half a variable to RAM when Core 1 starts to read it? These types of problems are called [race conditions](https://en.wikipedia.org/wiki/Race_condition), and are just one of the many headaches you can run into while implementing code across several cores.  

The RP2350 simplifies the process by placing shared memory into two RAM FIFO buffers, one from Core 0 to Core 1, and one from Core 1 to Core 0. Data is "pushed", or written, into the FIFO by a core, generating an interrupt in the other core, so that it can be "popped", or read, out.  

So the code is going to have a mess of functions for IRQs. Build the example multicore_fifo_irqs from the VSCode Pico extension to follow along:  

 
