CDC, IO, and ADC

## CDC Communication 

The RP2040 can enumerate as a CDC USB device and appear as a com style port available to screen or putty. printf() functions are mapped to send character arrays to the computer, up to 64 bytes every millisecond. You do not need to enter a baud rate when opening the port. To map the printf() function, in CMakeLists.txt, add:

pico_enable_stdio_usb(<PROJ_NAME> 1)
pico_enable_stdio_uart(<PROJ_NAME> 0)

where <PROJ_NAME> is the name of the project you made in CMakeLists.txt.

In the .c file, wait for the USB to enumerate, then you can printf() and scanf(). Note that scanf() is a blocking function.
```c
#include <stdio.h>
#include "pico/stdlib.h"
int main() {
    stdio_init_all();
    while (!stdio_usb_connected()) {
        sleep_ms(100);
    }
    printf("Start!\n");
 
    while (1) {
        char message[100];
        scanf("%s", message);
        printf("message: %s\r\n",message);
        sleep_ms(50);
    }
}
```
## General IO pin usage

Initialize a pin to be used as general purpose IO with 
```c
gpio_init(PIN_NUM)
```
Set the direction of the pin with
```c
gpio_set_dir(PIN_NUM, GPIO_OUT or GPIO_IN)
```
Read the value of an input pin with
```c
gpio_get(PIN_NUM)
```
or set the value of an output pin with
```c
gpio_put(PIN_NUM, 0 or 1)
```

## Reading an analog voltage

To be able to use the ADC function, first add hardware_adc to the target_link_libraries() function in CMakeLists.txt.

In the .c file, add
```c
#include "hardware/adc.h"
```
Call
```c
adc_init(); // init the adc module
adc_gpio_init(26); // set ADC0 pin to be adc input instead of GPIO
adc_select_input(0); // select to read from ADC0
```
Read the 12 bit value using
```c
uint16_t result = adc_read();
```

For this assignment, make a folder in your repo called HW3. Build code that
* Turns on an LED
* Waits until a button is pressed
* Turns off the LED
* Asks the user to enter a number of analog samples to take, between 1 and 100
* Reads the number entered by the user
* Reads the voltage on ADC0 that number of times at 100Hz
* Prints back the voltages in the units of volts
* then loops

Submit on Canvas a link to the folder in your repo and a short demo video.