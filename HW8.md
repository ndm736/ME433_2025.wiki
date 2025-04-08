[Old UART Video on the PIC32](https://youtu.be/WUkGI11IZyI) 

A microcontroller can communicate with a computer directly over USB if it has the right peripheral, but the code is quite complicated. A common way to get around this is to use a UART to USB converter chip, available from companies like FTDI and Silicon Labs. The port generated on the computer is the same as native USB, so you can test with the external chip and later switch to internal USB and not have to change your computer code. We'll be using the [Adafruit CP2102N Friend USB to UART converter](https://www.adafruit.com/product/5335). You may need to install drivers, see the Adafruit page for more details.  

The UART is a peripheral that sends 8 bit characters out of the TX pin of one device and into the RX pin of another. The devices must:
* have common ground
* agree on the period of a bit (called the baud rate)
Between the CP2102N and the Pico, connect the grounds, the CP2102N TXD pin to the default Pico UART0 RX pin GP1, and the CP2102N RXD pin to the default Pico UART0 TX pin GP0. 

UART stands for universal asynchronous receive and transmit, also called serial communication or RS-232. The data transmission does not use a clock pin like SPI or I2C, which keeps the pin count low, but the communication cannot be formed into a bus, so pins cannot be shared with other devices. This means that UART communication is between two parts only, a new set of RX and TX pins are needed for every new chip. Sensors generally don't talk UART so UART is usually found between a microcontroller and a computer or between two microcontrollers.  

The baud rate is agreed upon by the programmers beforehand (it can be autodetected but not typically used). The danger of assuming a baud is that a chip may have an inaccurate clock, even 0.1% off will eventually get out of synch with the other chip, so bauds are generally slow compared to SPI and I2C.  

Extra pins can be enabled in UART so that the chips can tell each other than their buffers are full and to stop sending data to prevent overwriting the buffers. These pins are referred to as Hardware Flow Control pins, and can help when transferring lots of data, but typically are skipped because for the same amount of pins you could use SPI and achieve much higher data throughput. But in general UART is much easier to program than SPI so when the data transfer does not need to be incredibly fast UART is more popular.  

8 bit unsigned chars are sent over the UART pins using ASCII representation. A start bit and stop bit bookend the message. Each bit can contain an error checking method called a parity bit, but this is typically disabled.      

Use the stdio library to generate character arrays using sprintf() or decode arrays using sscanf().  

For this assignment, look at the uart_advanced example in the uart section of the pico_example code. This code creates an interrupt every time a character is received, and echos it back.  

Edit the code so that data received from the computer (from screen or putty) is displayed on the OLED display. To do this, create a global character array to save the characters as they come into the Pico. When the \r or \n character is received, put all the stored characters to the display.   

Save your code in a folder called HW7 in your repo, and make a short demonstration video, and submit both on Canvas.