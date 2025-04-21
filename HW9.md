
### Make a mouse
USB is kind of complicated. It behaves by giving the computer direct memory access to the Pico.  

DMA is a fancy, high speed copy and paste function. On an interrupt, the contents of a memory address is copied to another memory address. For instance, when a UART character is received, it can be automatically copied into RAM. The address can be automatically incremented, and then another interrupt can fire when the buffer is full. The CPU doesn't have to do anything to read a UART message!  

For USB, the computer is given direct access to the Pico RAM, called an endpoint. The first endpoint contains data that defines what type of USB communication will be used. The Pico can handle Low and High speed USB transmission, which sounds impressive but is really just USB1.1, which covers the basic types of communication. These types are HID, CDC, MSD, and music and video streaming.  

For HID and CDC types, the computer will go into the Pico and grab 64 bytes of memory at 1kHz (and also leave 64 bytes), for a transmission of 64k bytes per second. HID devices cover mice, keyboards, and other simple human interfaces, and they don't need drivers! So no special computer code is needed, but you must put the data in specific addresses in the 64 bytes for the type of device being used. CDC devices are virtual serial communication ports, and can use standard drivers or brand specific drivers (like FTDI or SiLabs).  

MSD and streaming data work a little differently. A USB bus will get a certain amount of attention from the computer, and talk to each device. The remaining time is given to USB devices that might need to send more data. MSD, CDC and HID devices guarantee the data goes through, streaming devices are allowed to drop bytes.  

All this to say that example code is really important when trying to get USB to work. It will contain lots of headers and functions to set the type of USB.  

Use the example dev_hid_composite. In usb_descriptors.h, change REPORT_ID_MOUSE to 1 so that the Pico will only enumerate as a mouse. Note in usb_descriptors.c there are variables like USB_PID and USB_VID, which can be identified on your computer when the device enumerates. You're supposed to pay for these!  

In main.c, the function hid_task() eventually calls send_hid_report(). Change this so that the mouse report is sent instead of the keyboard, something like:

```c
send_hid_report(REPORT_ID_MOUSE, btn); // was REPORT_ID_KEYBOARD
```

Here the btn parameter is not used (also, the btn is the state of the bootsel button). 

Compile and load the code. In main.c, note how the LED on GP25 will blink with a rate that depends on the USB status. When it blinks one second on and on second off, the Pico is behaving like a mouse. How else can you tell that the code is working? Where is your mouse cursor??  

A mouse sends a delta X and delta Y command to the computer (usually not every 1 mS, more like at 100 Hz). The deltas a small, like 0, 1, 2, 3, 4 or 5 (basically how many pixels to move). Your computer then filters the heck out of this limited data to make the cursor move smoothly. And each operating system will behave differently!  

You can see how the mouse will move in case REPORT_ID_MOUSE.  

### Assigment
Combine the MPU6050 and USB code. Replace delta X and delta Y with values from the X and Y acceleration. Map the acceleration values so that a reasonable tilt makes a controllable mouse cursor (probably mapping 0g to 0, some g to 1, and some larger to 2, really throwing away the resolution of the accelerometer). You may want to implement some deadband. Upload your code to a folder called HW9 in your repo, and record a short screen capture demonstrating your mouse moving around as you tilt your breadboard and upload to Canvas.  
