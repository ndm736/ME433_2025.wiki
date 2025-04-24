## PWM, RC Servos, and Addressable LEDs

### PWM on the RP2040

Page 525 of the [RP2040 datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf) describes the PWM peripheral.  

Every pin on the RP2040 can output PWM (and also input PWM). But not all independently. Table 515 in section 4.5.2 shows that there are 8 PWM slices, each with 2 channels, A and B. The channels must have the same frequency, but can have different duty cycles. Channels are on adjacent GPIO pins. In general, it is easiest to put each PWM on its own slice, so avoid using GPIO pins that are right next to each other for PWM.  

The PWM counters use the system clock as a source, which is 125MHz. This source can be slowed down by a divider (for some reason a float?) from 1 to 255. The timer rolls back to 0 when it hits the wrap parameter, an unsigned 16 bit number. The duty cycle is set as a number from 0 to the wrap value. This means that you should try to maximize the wrap value to get the most unique duty cycles, but it must be less than 65535.  

This makes the frequency of the PWM 125MHz / divider / wrap.  

In this example, the PWM frequency is 1kHz. Using a divider of 2 makes the wrap 62500, thats lots of resolution!  

```c
  #define LEDPin 25 // the built in LED on the Pico
  gpio_set_function(LEDPin, GPIO_FUNC_PWM); // Set the LED Pin to be PWM
  uint slice_num = pwm_gpio_to_slice_num(LEDPin); // Get PWM slice number
  float div = 2; // must be between 1-255
  pwm_set_clkdiv(slice_num, div); // divider
  uint16_t wrap = 62500; // when to rollover, must be less than 65535
  pwm_set_wrap(slice_num, wrap);
  pwm_set_enabled(slice_num, true); // turn on the PWM

  pwm_set_gpio_level(LEDPin, wrap / 2); // set the duty cycle to 50%
```

Don't forget to include the library with #include "hardware/pwm.h" and add hardware_pwm in the CMakeLists.txt file.

### RC Servos
An RC Servo is a motor with built in position control. The output shaft is a spline, and the baggie comes with a variety of horns that fit onto the spline. The Brown wire is GND, the Red wire is supply voltage, and the Orange wire is a PWM signal. The supply voltage is usually rated from 4.8V to 6V. For this example, use 5V from VUSB.  

A Servo PWM signal has to be 50Hz, with a minimum duty cycle corresponding to a 0.5mS pulse and a maximum duty cycle of 2.5mS. 50Hz is 20mS, so the duty cycle can range from 2.5% to 12.5%. A potentiometer is used to measure the output angle of the motor, so the Servo can only rotate 180 degrees. There is often a mechanical stop preventing the motor from rotating outside the range of 0 to 180 degrees.  

### Assignment
Connect the RC Servo to the Pico. Write a function to initialize the PWM to 50Hz, and a function to set the angle of the Servo. Call the function so that the Servo moves from 0 degrees to 180 degrees and back in 4 seconds. Upload your code to a folder called HW12 in your repo and take a short video and upload to Canvas.  

The 0.5mS to 2.5mS pulse sizes are estimates - some brands of servos use 1mS to 2mS, so you may need to adjust these values to get exactly 0 to 180 degrees.  

### Addressable LEDs

To add a little color to our circuits we'll use some WS2812B addressable color LEDs in [an 8mm package from Sparkfun](https://www.sparkfun.com/led-rgb-addressable-pth-8mm-diffused-5-pack.html). The WS2812B is also called a [Neopixel](https://www.adafruit.com/category/168) and comes on sticks, rings, matrices, and infinitely long lengths of flexible tape.  

[Traditional color LEDs](https://www.sparkfun.com/products/105) are very pin intensive. Each LED is really a red, green, and blue LED cast inside the same plastic lens. The intensity of each can be set using a unique PWM pin, but a microcontroller has a limited number PWM pins, so it can't drive many full color LEDs! It would take a lot of multiplexing to drive a lot of color LEDs.  

WS2812B are a nice solution. They have a built-in controller that takes a single digital signal to set the brightness of the red, green, and blue LEDs, and if you immediately send another color, the data is passed-through to the next WS2812B. That means you can chain WS2812Bs in series and control each color and brightness uniquely with only one pin from the microcontroller!  

The [datasheet](https://cdn.sparkfun.com/assets/a/b/1/e/1/DS-12877-LED_-_RGB_Addressable__PTH__8mm_Diffused__5_Pack_.pdf) shows the pinout on page 3. WS2812B technically run on 5V, but will also run on 3.3V. **There is no reverse voltage protection on the WS2812B, so if you plug it in backwards, you will damage the LED. It will get extremely hot, and possibly pop when the plastic lens melts on the inside faster than the outside, so be very careful!** Wire up 4 WS2812B, with the first connected to a digital pin from the Pico, and data-out of the first chip to data-in of the second chip, and so on.    

It takes 24 bits to set the color of a WS2812B, 8 bits for each of the red, green, and blue LEDs, MSB first. The weird thing about the communication is that, because it is asynchronous and doesn't use a clock, the timing is very important, and every bit contains both a high voltage and a low voltage. A logic One bit is high for 1.36uS and low for 0.35uS, and a logic Zero is high for 0.35uS and low for 1.36uS, each deviating by no more than 0.15uS. If there is ever more than 50uS of low, the pass-through starts over (so this is the reset time).  

Once you set the color of a WS2812B it stays that color until you give it a new color. When the chips first power on they are sometimes bright blue, so as soon as you power them you probably need to set them all off.  

The Pico does not have a peripheral like UART or I2C that can control the WS2812B, in fact no microcontroller has this peripheral, the signal is totally made up. Most libraries "bit-bang" the protocol to control the colors. This means a very manual method of turning a pin on, delaying, turning the pin off, delaying, etc. This is annoying because it will take a lot of CPU time, and even with timer based ISRs, difficult to get the highs and lows accurate enough to support large strings of LEDs.  

 

Once you can set the colors, use the HSBtoRGB() function to generate a changing array rainbow of colors to display on your LEDs.  
