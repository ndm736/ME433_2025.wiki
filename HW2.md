Setup your Raspberry Pi Pico 2 or 2W in a breadboard, with 3.3V and ground in all of the rails. Place a button from the RUN pin to GND (this is the reset button). To put the board in bootloader mode, press and hold the RUN button, press and hold the BOOT button, let go of the RUN button, then let go of the BOOT button. The board will appear as a thumb drive. Build a red LED circuit from 3.3V to GND to act as a power indicator.

Here is the pinout of the board: [Pico 2 pinout](https://www.raspberrypi.com/documentation/microcontrollers/images/pico2w-pinout.svg)

Use the Raspberry Pi Pico VSCode extension to make a "New C/C++ Project". Place the project in a folder in your repo called HW2.  

Use the sample code to test the board. Remember to edit CMakeLists.txt to get access to the libraries you need, like hardware_pwm.   

Add a function to set the angle of the RC Servo using PWM. Call the function to slowly sweep the servo back a forth.  

Do it again, but this time is CircuitPython. After it works, copy code.py into your HW2 folder. 

Make a short video demonstrating either of the codes, commit your code to github, and submit a link to your repo and upload the video to Canvas.


