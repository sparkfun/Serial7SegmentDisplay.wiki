We've written loads of example sketches that explain how to interface an Arduino with a Serial 7-Segment Display. You can find them in the [firmware/Serial 7-Segment Display/Arduino_Examples](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/firmware/Serial%207-Segment%20Display/Arduino_Examples) folder of this repo.

All of the Arduino sketches listed below are provided under the *Beerware* license. It's all public domain, free to use, modify, whatever. If you find it useful, and we meet some day, buy us a beer!

## Serial Examples
The following example sketches show how you could use the Arduino's hardware or software UARTs to interface with the S7S:

For all example sketches, Arduino's software serial library is used. The display should be powered off 5V, and pin 8 of the communicating Arduino should be connected to the display's RX pin.
<div align="center"><table>
<tr align="center"><td><b>Arduino Pin</b></td><td><b>Serial 7-Segment Display Pin</b></td></tr>
<tr align="center"><td>7 (Software RX)</td><td>TX</td></tr>
<tr align="center"><td>8 (Software TX)</td><td>RX</td></tr>
<tr align="center"><td>5V</td><td>VCC</td></tr>
<tr align="center"><td>GND</td><td>GND</td></tr>
</table></div>
Connecting to the display's TX pin is optional. Communication from Arduino to display should only be one way.

The display's RX pin is located in two places - on the top header and on one of the sides. The side pin is mostly intended to be connected to an FTDI board, but you could connect to either of those pins.

### [S7S_Example_Serial_Basic](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/firmware/Serial%207-Segment%20Display/Arduino_Examples/S7S_Example_Serial_Basic)
This is example code that shows how to display basic numbers on the display.

Aside from showing a number of methods for printing data, this sketch also provides a good example on how to use the [clear display command](https://github.com/sparkfun/Serial7SegmentDisplay/wiki/Special-Commands#wiki-clear).

This code expects the display to be listening at 9600bps. If your display is not at 9600bps, you can do a software or hardware reset. See [the Wiki](http://github.com/sparkfun/Serial7SegmentDisplay/wiki/Special-Commands#wiki-baud) for more info.

### [S7S_Example_Serial_Brightness](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/firmware/Serial%207-Segment%20Display/Arduino_Examples/S7S_Example_Serial_Brightness)
This example code shows how to control the brightness and other system settings on S7S. This code alternates the display's brightness settings between 0%, 50%, and 100% brightness.

Note that the brightness setting is stored in EEPROM. So whenever the display loses power, the next time it's turned on it'll retain the brightness value last sent to it.

### [S7S_Example_Serial_ColonDots](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/firmware/Serial%207-Segment%20Display/Arduino_Examples/S7S_Example_Serial_ColonDots)
This is example code that shows how to display basic numbers and control the decimal, colon, and AM/PM dot.

This is a useful bit of code if you're looking to make a **digital clock**. As is seemingly standard with digital clocks, the colon should blink on and off to indicate passing seconds. The apostrophe dot in the upper right will indicate either AM or PM.
### [S7S_Example_Serial_Settings](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/firmware/Serial%207-Segment%20Display/Arduino_Examples/S7S_Example_Serial_Settings)
This example code shows how to control the baud rate and other settings on the S7S. Open the serial monitor at 9600bps to start the program.

### [S7S_Example_Serial_SoftwareReset](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/firmware/Serial%207-Segment%20Display/Arduino_Examples/S7S_Example_Serial_SoftwareReset)
Did you set your Serial7Segment display to a baud rate you don't know? This example sketch should get you fixed up! This example code sends the [factory reset command](http://github.com/sparkfun/Serial7SegmentDisplay/wiki/Special-Commands#wiki-reset) at 12 different baud rates.

## SPI Examples
These examples show how to use the display over SPI. Both examples use the Arduino [SPI library](http://www.arduino.cc/en/Reference/SPI).

Because we use the SPI library, you'll need to connect the Arduino's hardware SPI pins to the display.
<div align="center"><table>
<tr align="center"><td><b>Arduino Pin</b></td><td><b>Serial 7-Segment Display Pin</b></td></tr>
<tr align="center"><td>10 (CS)</td><td>SS (with a bar over it)</td></tr>
<tr align="center"><td>11 (MOSI)</td><td>SDI</td></tr>
<tr align="center"><td>13 (SCK)</td><td>SCK</td></tr>
<tr align="center"><td>5V</td><td>VCC</td></tr>
<tr align="center"><td>GND</td><td>GND</td></tr>
</table></div>
Connecting the displays *SDO* pin to MISO (12) on the Arduino is not required. Communication only goes one way - from Arduino (master) to display (slave).

### [S7S_Example_SPI_Basic](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/firmware/Serial%207-Segment%20Display/Arduino_Examples/S7S_Example_SPI_Basic)
This is example code that shows how to send data over SPI to the display.
### [S7S_Example_SPI_Settings](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/firmware/Serial%207-Segment%20Display/Arduino_Examples/S7S_Example_SPI_Settings)
This is example code that shows how to send data over SPI to the display.

## I2C Examples
The following examples show how to use Arduino's hardware I2C pins to control the Serial 7-Segment Display. Both pieces of code use the [Wire library](http://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&ved=0CCEQFjAA&url=http%3A%2F%2Fwww.arduino.cc%2Fen%2FReference%2FWire&ei=Z1iZUJKRMqLXyAGspIHQCQ&usg=AFQjCNHa4v6il8gcy0XvBNx5W-FbdYd-Fg) to send the I2C data.

You should connect the display to the Arduino's I2C pins. Connect SDA's to SDA's and SCL's to SCL's. On older Arduino's, without the designated *SDA* and *SCL* pins, **A4 is SDA** and **A5 is SCL**.

<div align="center"><table>
<tr align="center"><td><b>Arduino Pin</b></td><td><b>Serial 7-Segment Display Pin</b></td></tr>
<tr align="center"><td>SDA (A4)</td><td>SDA</td></tr>
<tr align="center"><td>SCL (A5)</td><td>SCL</td></tr>
<tr align="center"><td>5V</td><td>VCC</td></tr>
<tr align="center"><td>GND</td><td>GND</td></tr>
</table></div>

*SDA* and *SCL* on the display are located on both sides. You can connect to pins on either side, these pins are connected together.

The I2C interface specifies pull-up resistors. You shouldn't need those, as the Wire library makes use of the ATmega328's internal pull-up resistors. If you have multiple I2C devices on the same bus or need to use faster SCL data rates 4.7k pull up resistors are recommended on SDA/SCL.

Also make sure to power the display at 5V!

On all examples the display's address is assumed to be the default - 0x71. If you've modified that value on the display, then make sure to change it in the example code.

**Please Note:** 0x71 is the 7-bit I2C address. If you are using a different language than Arduino you will probably need to add the Read/Write bit to the end of the address. This means the default read address for the OpenSegment is 0b.1110.0011 or 0xE3 and the write address is 0b.1110.0010 or 0xE2. For more information see our [I2C tutorial](https://learn.sparkfun.com/tutorials/i2c).

The Serial7Segment firmware and OpenSegment support standard 100kHz and fast 400kHz I2C SCL speeds. Use the following code in Arduino to enable 400kHz fast I2C speed:

    Wire.begin(); //Join the bus as master
    //By default .begin() will set I2C SCL to Standard Speed mode of 100kHz
    Wire.setClock(400000); //Optional - set I2C SCL to High Speed Mode of 400kHz

### [S7S_Example_I2C_Basic](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/firmware/Serial%207-Segment%20Display/Arduino_Examples/S7S_Example_I2C_Basic)
This is example code that shows how to send data over I2C to the display.

### [S7S_Example_I2C_Settings](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/firmware/Serial%207-Segment%20Display/Arduino_Examples/S7S_Example_I2C_Settings)
This is example code that shows how to control the brightness level of the display over I2C.
***

# Datasheet Links:
* [Datasheet Homepage](Serial-7-Segment-Display-Datasheet)
* [Hardware-Specifications](Hardware-Specifications) - Electrical characteristics, voltage ratings, current usage, timing
* [Interface-Specifications](Interface-Specifications) - UART, SPI, and I2C explanations
* [Basic Usage](Basic-Usage) - Displaying Numbers and Characters, Clearing, Cursor Control
* [Special Commands](Special-Commands) - Reset, Decimal, Cursor, Brightness, Baud, TWI address, and Individual segment control
* [Customizing-the-Display](Customizing-the-Display) - Uploading a custom Arduino Sketch