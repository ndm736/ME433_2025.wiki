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
printf("/nResults: /nAdd: %f /nSubtract: %f /nMultiply: %f /nDivide: %f/n", f_add, f_sub, f_mult, f_div);
```

How fast does the RP2350 do math?

How to write to external RAM

[23k256 external SRAM](https://ww1.microchip.com/downloads/en/DeviceDoc/22100F.pdf)

how long does it take to write to and read from external RAM