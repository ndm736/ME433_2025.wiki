Let's play with SPI some more. You may need some of the SPI code from [HW4](https://github.com/ndm736/ME433_2025/wiki/HW4).

## Math and Timing

First, let's investigate the RP2350 a little more. Here is the [datasheet](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf).  

The RP2350 contains the [ARM Cortex M33 CPU design)[https://developer.arm.com/Processors/Cortex-M33], which contains an FPU, or floating point unit, using the [IEEE 754 standard](https://en.wikipedia.org/wiki/IEEE_754). According to Section 3.6.4 of the datasheet, the Pico SDK enables use of the FPU by default, so math with float type variables should be much faster compared to a microcontroller that must use an algorithm to do floating point math.  

Let's do a comparison to see how long different types of math take:

```c
    float f1, f2;
    printf("Enter two floats to use:");
    scanf("%f %f", &f1, &f2);
    float f_add, f_sub, f_mult, f_div;
    f_add = f1+f2;
    f_sub = f1-f2;
    f_mult = f1*f2;
    f_div = f1/f2;
    printf("\nResults: \n%f+%f=%f \n%f-%f=%f \n%f*%f=%f \n%f/%f=%f\n", f1,f2,f_add, f1,f2,f_sub, f1,f2,f_mult, f1,f2,f_div);
```

Time can be measured with the function:
```c
absolute_time_t t1 = get_absolute_time();
```

And then converted into microseconds as an unsigned 64bit int, using:
```c
uint64_t t = to_us_since_boot(t1)
```

To print this large type, use:
```c
printf("t = %llu\n", t);
```

The RP2350 on the Pico 2 runs at 150MHz, or 6.667ns per clock cycle, so measuring math in microseconds isn't actually that useful, the chip is too fast! **Edit the code above so that that each equation happens 1000 times in a for loop, measure the time the loop takes and divide by 1000, and convert to clock cycles. Print out how many clock cycles each takes (I got about 7 for addition, subtraction, and multiplication, and 20 for division) take a screenshot and include in your repo.**

## How to write to external RAM

[23k256 external SRAM](https://ww1.microchip.com/downloads/en/DeviceDoc/22100F.pdf)

how long does it take to write to and read from external RAM