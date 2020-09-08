All pins on the Serial 7-Segment display are through-hole and labeled on the silkscreen:
<div align="center"><a href="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/pinout_large.png"><img src="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/pinout_medium.png"></a></div>

* The power pins - *VCC* (also labeled in space-limited spots as *+*) and *GND* (also *-*) are the power inputs to the Serial 7-Segment Display. These inputs are **unregulated**; see the section below for a discussion of voltage limits on these pins.
* The serial input pins for both serial and SPI communication modes are located on the top header. Serial uses only the *RX* pin. SPI requires connections to *SS*, *SDI*, and *SCK*.
* SDA, SCL, VCC (+) and GND (-) are all broken out twice - on each of the sides of the display - to allow for multiple displays to be linked together.
* A set of six pins from *DTR* to *-* on one side of the display form the **serial programming header**, also known as an FTDI header. These pins can be interfaced with an FTDI Basic ([3.3V](https://www.sparkfun.com/products/9873) or [5V](https://www.sparkfun.com/products/9716)) or an [FTDI Cable](https://www.sparkfun.com/products/9718) to both supply power to the display and work for serial programming from the Arduino IDE.
* *A6* and *A7* - Arduino-ized labels for the ATmega328's ADC6 and ADC7 pins - are broken out, but have no functionality with the current firmware release. Eventually we hope to add features like counter and 10-bit ADC display modes. These pins can be used in Arduino code as analog inputs only.

## Board Design Files
The Serial 7-Segment Display's **schematic** is available in [pdf](http://dlnmh9ip6v2uc.cloudfront.net/datasheets/Components/LED/Serial-7-Segment-Display-v31.pdf) and in its Eagle format [right here in this repository](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/hardware).

The PCB design is available in the hardware folder of [this repository](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/hardware).

## Physical Dimensions
The overall dimensions of the Serial 7-Segment Display are **1.6 x 0.9 inches**.

<div align="center"><a href="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/dimensions_large.png"><img src="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/dimensions_medium.png"></a></div>

All through-hole pins on the display are spaced by a breadboard standard 0.1 inches.

The LED display itself is centered on the back side of the Serial 7-Segment Display. The digit height is 0.39", and overall the display is 1.58 x 0.5". The display is 0.276" tall.

## Absolute maximum ratings
<div align="center"><table>
<tr align="center"><td><b>Parameter</b></td><td><b>Min</b></td><td><b>Typ.</b></td><td><b>Max</b></td></tr>
<tr align="center"><td>Operating temperature</td><td>-25&#176;C</td><td></td><td>+85&#176;C</td></tr>
<tr align="center"><td>Storage temperature</td><td>-30&#176;C</td><td></td><td>+85&#176;C</td></tr>
<tr align="center"><td>Operating voltage</td><td>2.4V</td><td></td><td>6.0V</td></tr>
</table></div>

*Note:* The Serial 7-Segment Display's electrical characteristics can mostly be derived from the ATmega328's datasheet or the datasheet for the LED.

## Operating characteristics
<div align="center"><table>
<tr align="center"><td><b>Parameter</b></td><td><b>Min</b></td><td><b>Typ.</b></td><td><b>Max</b></td></tr>
<tr align="center"><td>Supply voltage</td><td>2.4V</td><td>3.3-5V</td><td>5.5V</td></tr>
<tr align="center"><td>Supply current (Vcc=3.3V)</td><td>3.8mA</td><td></td><td>7.9mA</td></tr>
<tr align="center"><td>Supply current (Vcc=5V)</td><td>6.9mA</td><td></td><td>14.1mA</td></tr>
</table></div>

##LED Characteristics
(TODO)

***

# Datasheet Links:
* [Datasheet Homepage](Serial-7-Segment-Display-Datasheet)
* [Interface Specifications](Interface-Specifications) - UART, SPI, and I2C explanations
* [Basic Usage](Basic-Usage) - Displaying Numbers and Characters, Clearing, Cursor Control
* [Special Commands](Special-Commands) - Reset, Decimal, Cursor, Brightness, Baud, TWI address, and Individual segment control
* [Arduino Examples](Arduino-Examples) - Example Code for SPI and I2C
* [Customizing the Display](Customizing-the-Display) - Uploading a custom Arduino Sketch