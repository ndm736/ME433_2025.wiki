
### Multicore

The RP2350 has four CPUs, of which you can use two ARM or two RISCV at any time. RISCV is the more recently developed technology, and probably on this chip for more educational purposes than anything else, but maybe RISCV will be an ARM killer and more popular in a few years.  

The ARM CPUs are named Core 0 and Core 1. So far we have only used Core 0, and Core 1 has been asleep. You may want to use both cores when it makes sense in your project to separate functionality, like sensing from communication or lots of math. 

The complication that arises with using multiple cores is sharing memory. How does one core safely change memory that the other core may access? For instance, writing the value of a long or double takes 2 clock cycles, so what if Core 0 writes half a variable to RAM when Core 1 starts to read it? These types of problems are called [race conditions](https://en.wikipedia.org/wiki/Race_condition), and are just one of the many headaches you can run into while implementing code across several cores.  

The RP2350 simplifies the process by placing shared memory into two RAM FIFO buffers, one from Core 0 to Core 1, and one from Core 1 to Core 0. Data is "pushed", or written, into the FIFO by a core, generating an interrupt in the other core, so that it can be "popped", or read, out.  

So the code is going to have a mess of functions for IRQs. Build the example multicore_fifo_irqs from the VSCode Pico extension to follow along:  

In main(), the function
```c
multicore_launch_core1(core1_entry);
```
enables Core 1, using the function core1_entry() as the main() function for Core 1. 

The core1_entry() function:
```c
void core1_entry() {
    multicore_fifo_clear_irq(); // get rid of anything that may have tried to interrupt already
    irq_set_exclusive_handler(SIO_FIFO_IRQ_NUM(1), core1_sio_irq); // go to core1_sio_irq() when core0 sends data
    irq_set_enabled(SIO_FIFO_IRQ_NUM(1), true);

    // Send something to Core0, this should fire the interrupt.
    multicore_fifo_push_blocking(FLAG_VALUE1); // send some data to core0

    while (1)
        tight_loop_contents();
}
```
turns on an interrupt, core1_sio_irq(), to fire when Core 0 pushes data. It also shows how to send data to Core 0, using multicore_fifo_push_blocking(). Note that the infinite while(1) loop uses the function tight_loop_contents(), which is a bunch of nops() to prevent the loop from being optimized away by the compiler.  

So now Core 1 sits there, waiting to get an interrupt when Core 0 pushes data. In this example, 
```c
void core1_sio_irq() {
    // Just record the latest entry
    while (multicore_fifo_rvalid())
        core1_rx_val = multicore_fifo_pop_blocking();

    multicore_fifo_clear_irq();
}
```
the interrupt gets the data and clears the interrupt, but doesn't do anything with the data.

Back in Core 0, 
```c
    irq_set_exclusive_handler(SIO_FIFO_IRQ_NUM(0), core0_sio_irq);
    irq_set_enabled(SIO_FIFO_IRQ_NUM(0), true);

    // Wait for a bit for things to happen
    sleep_ms(10);

    // Send something back to the other core
    multicore_fifo_push_blocking(FLAG_VALUE2);
```
an interrupt is created to pop data from Core 1,
```c
void core0_sio_irq() {
    // Just record the latest entry
    while (multicore_fifo_rvalid())
        core0_rx_val = multicore_fifo_pop_blocking();

    multicore_fifo_clear_irq();
}
```
The data from the popping is saved into global variables
```c
static int core0_rx_val = 0, core1_rx_val = 0;
```
curiously not defined as volatile (they should probably be volatile).  

The FIFO interrupts allow the cores to talk to each other, essentially with flags. In this way, Core 0 can load up data from sensors into RAM, and then flag Core 1 to do a bunch of math on the data, leaving Core 0 to do other tasks, and then Core 1 can flag Core 0 when the data has been crunched. If Core 1 grabs the data before being flagged, or Core 0 uses the result from Core 1 before being flagged, possible race conditions. 

### Unknowns

This is the first microcontroller chip I've tried with multicore (the ESP32 series is another multicore chip, usually bluetooth or wifi is offloaded to the second core). I can imagine all kinds of potential problems, like:
* what happens when each core tries to printf() at the same time?
* what happens if one core sets a pin high when the other core sets it low?
* what happens if one core crashes (divide by zero, memory out of bounds, etc)?
The answer is probably just don't do those things. Don't share pins across the cores, only printf() from one core. Build up your flagging system if you need more complicated behavior. 

### Assignment

Work from the multicore_fifo_irqs example. 

On Core 0, do all of the communication. One Core 1, do all the pin stuff. Send flags between the cores to indicate when data in RAM is ready to be accessed without possible race conditions.   

* When the user sends the letter 0, return the voltage on pin 0.
* When the user sends the letter 1, turn on an LED on GP15.
* When the user sends the letter 2, turn off the LED on GP15.

Place the code in your repo in a folder called HW9, record a short demo video and submit to Canvas.
