The Serial 7-Segment Display is driven by an ATmega328, which makes it very compatible with the Arduino IDE. It's also got a serial bootloader, and an FTDI header, so you can use an [FTDI Basic](https://www.sparkfun.com/products/9716) or [FTDI Cable](https://www.sparkfun.com/products/9718) to program it. We're hoping to make customizing the display's firmware as easy as possible, this page will cover everything you need to do so.

### Download and install Arduino
In order to program the display, you'll first need to download Arduino. Go to the [Arduino download page](http://arduino.cc/en/Main/Software) and grab the most recent version. Follow their directions for unpacking and installing the IDE.

### Install the Serial 7-Segment Display addon
Once you've got Arduino downloaded and installed, there's one more step required to use the S7S - installing the addon. The addon adds a _Serial 7-Segment Display_ option to Arduino's _Tools > Board_ menu.

In the [firmware](https://github.com/sparkfun/Serial7SegmentDisplay/tree/v3.1_live/firmware) folder of this repo, there's a *hardware* directory. That directory should be **placed in your Arduino sketchbook**. Where's your Arduino sketchbook?  Well, by default, it should be an Arduino folder in your home directory, but to double-check you can go to *File > Preferences* within Arduino and see the Sketchbook location text box.
<div align="center"><img src="https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/MaKey_MaKey_QuickStart/sketchbook3.png"></div>
Once you've got the folder in place, if you had Arduino open, close and re-open it to finish the addon installation.

### Connect an FTDI to the display
The S7S's FTDI header is on the left side (if you're looking at the display, right-side up) of the board. The 6 pins required to connect are faintly outlined by a white line. You can flip the display over and the 6-pins required more clearly - they go from the *-* pin to the *DTR* pin.

Either an [FTDI Basic](https://www.sparkfun.com/products/9716) or [FTDI Cable](https://www.sparkfun.com/products/9718) will work to upload a sketch to the display. Match up the labels on your FTDI device to those on the S7S (note the green wire on the FTDI cable is DTR, black should go to *-*).

### Upload some code!
If you want to practice, try loading the code from the [Serial7SegmentDisplay/firmware/Serial 7-Segment Display/Serial_7_Segment_Display_Firmware](https://github.com/sparkfun/Serial7SegmentDisplay/tree/v3.1_live/firmware/Serial%207-Segment%20Display/Serial_7_Segment_Display_Firmware) directory. The main part of the source code is the **Serial_7_Segment_Display_Firmware.ino** file. Open that in Arduino.

First, you'll need to select *Serial 7-Segment Display* from the **Tools > Board** menu. This was added when we installed the addon in the first step.

Then you'll need to select your FTDI board's serial port, under the **Tool > Serial Port** menu.

Now all that's need is to **Upload the code**.

### Customizing the firmware


***

# Datasheet Links:
* [Datasheet Homepage](Serial-7-Segment-Display-Datasheet)
* [Hardware-Specifications](Hardware Specifications) - Electrical characteristics, voltage ratings, current usage, timing
* [Interface-Specifications](Interface Specifications) - UART, SPI, and I2C explanations
* [Basic Usage](Basic-Usage) - Displaying Numbers and Characters, Clearing, Cursor Control
* [Special Commands](Special-Commands) - Reset, Decimal, Cursor, Brightness, Baud, TWI address, and Individual segment control
* [Arduino-Examples](Arduino Examples) - Example Code for SPI and I2C