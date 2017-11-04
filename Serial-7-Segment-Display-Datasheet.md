# Overview
The [Serial 7-Segment Display](https://www.sparkfun.com/search/results?term=serial+7-segment&what=products) turns the massive amount pins necessary to control a 4-digit 7-segment display into just one, two, or three. The display will give you full control of all digits, decimal points, the colon and the apostrophe. You can control the display via one of three interfaces: UART, SPI, or I2C. At the heart of the display is an ATMega328 which both listens to the serial commands and controls the 7-segment display.

<div align="center"><a href="https://dlnmh9ip6v2uc.cloudfront.net/images/products/1/1/4/4/2/11440-01.jpeg"><img src="https://dlnmh9ip6v2uc.cloudfront.net/images/products/1/1/4/4/2/11440-01_medium.jpeg"/></a><a href="https://dlnmh9ip6v2uc.cloudfront.net/images/products/1/1/4/4/2/11440-02.jpeg"><img src="https://dlnmh9ip6v2uc.cloudfront.net/images/products/1/1/4/4/2/11440-02_medium.jpeg"></a></div>

# Features
* 4 digit alpha-numeric display with UART, SPI, and I2C interface 
* Display all numbers, some letters, and special characters
* Individual control of decimal points, apostrophe, and colon
* Selectable brightness, baud rate, and I2C address
* Baud rate, brightness value, and programmable I2C address retained in non-volatile memory
* Individual segment control for each digit
* Arduino-Compatible! This project is written in Arduino, for the ATmega328 microprocessor. Serial 7-Segment Displays come with a bootloader, and can be interfaced with a standard FTDI Cable/Breakout to program the board.

# Datasheet Links:
1. [Hardware Specifications](../Hardware-specifications) - Electrical characteristics, voltage ratings, current usage, timing
2. [Interface Specifications](../Interface-Specifications) - UART, SPI, and I2C explanations
3. [Basic Usage](../Basic-Usage) - Displaying Numbers and Characters, Clearing, Cursor Control
4. [Special Commands](../Special-Commands) - Reset, Decimal, Cursor, Brightness, Baud, TWI address, and Individual segment control
5. [Arduino Examples](../Arduino-Examples) - Example Code for SPI and I2C
6. [Customizing the Display](../Customizing-the-Display) - Uploading a custom Arduino Sketch
7. [Display datasheet](https://www.sparkfun.com/datasheets/Components/LED/7-Segment/YSD-439AB4B-35.pdf)