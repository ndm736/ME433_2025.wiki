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
