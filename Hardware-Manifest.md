This is a list of hardware modules that _razmq_ will be monitoring and controlling using a [Raspberry Pi 3](https://www.sparkfun.com/products/13825) as the main controller.

Note:  
This project, as built, will be using 3 Raspberry Pi 3 boards. Only the robot controller is required, but the two additional boards are optional. If you are **_not_** going to be using a Raspberry Pi Multi-Touch display, you may use your PC instead. The third Raspberry Pi 3 will be used as a wireless access point to create a private wireless network. This can be useful in a classroom or demo setting where gaining access to WiFi is difficult.

| Device | RPi BCM GPIO # | Reference Link |
|--------|------------|---|
| Push Button Switch        | 9 | https://www.sparkfun.com/products/97  |
| LED       | 11 | https://www.sparkfun.com/products/11372  |
| Left Mechanical Bumper | 5 | https://www.sparkfun.com/products/11999  |
| Right Mechanical Bumper | 6 | https://www.sparkfun.com/products/11999    |
| Buzzer | 10 | https://www.sparkfun.com/products/12567  |
| Left Wheel Encoder |24| https://www.sparkfun.com/products/12629
| Right Wheel Encoder | 25| https://www.sparkfun.com/products/12629
| ADXL345 i2c Accelerometer | SDA=2, SCL=3 |        https://www.amazon.com/gp/product/B00L9O7NRE/ref=oh_aui_detailpage_o08_s00?ie=UTF8&psc=1   |
| PCF8591 i2c A/D Converter | SDA=2, SCL=3 | https://www.amazon.com/gp/product/B00BXX4UWC/ref=oh_aui_detailpage_o09_s00?ie=UTF8&psc=1    |
| DRV8835 Dual Motor Driver | AIN1=17, AIN2=27, BIN1=22, BIN2=23 | https://www.pololu.com/product/2135| 
| Official Rapberry Pi Touch Screen |   **Note**: Requires separate Raspberry Pi 3  | https://www.sparkfun.com/products/13733 |
| Future Addition: Pixy CMUcam5 | USB | https://www.adafruit.com/products/1906 |
| Future Addition: Mini Pan-Tilt for Pixy | TBD | https://www.adafruit.com/products/1967 |
