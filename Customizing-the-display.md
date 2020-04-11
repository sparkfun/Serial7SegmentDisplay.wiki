The Serial 7-Segment Display is driven by an ATmega328, which makes it very compatible with the Arduino IDE. It's also got a serial bootloader, and an FTDI header, so you can use an [FTDI Basic](https://www.sparkfun.com/products/9716) or [FTDI Cable](https://www.sparkfun.com/products/9718) to program it. We're hoping to make customizing the display's firmware as easy as possible, this page will cover everything you need to do so.

### 1) Download and install Arduino
In order to program the display, you'll first need to download Arduino. Go to the [Arduino download page](http://arduino.cc/en/Main/Software) and grab the most recent version. Follow their directions for unpacking and installing the IDE.

### 2) Install the Serial 7-Segment Display addon
Once you've got Arduino downloaded and installed, there's one more step required to use the S7S - installing the addon. The addon adds a _Serial 7-Segment Display_ option to Arduino's _Tools > Board_ menu.

#### Using the latest Arduino 1.8.x IDE

Paste `https://raw.githubusercontent.com/sparkfun/Arduino_Boards/master/IDE_Board_Manager/package_sparkfun_index.json` into the **Additional Boards Manager URL** in preferences. Then use **Tools > Board > Boards Manager** to find the **Serial 7-Segment Display** board and click **Install**

#### Using the old Arduino 1.0.x IDE

You must install the board manually. In the [firmware](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/firmware) folder of this repo, there's a *hardware* directory. That directory should be **placed in your Arduino sketchbook**. Where's your Arduino sketchbook?  Well, by default, it should be an Arduino folder in your home directory, but to double-check you can go to *File > Preferences* within Arduino and see the Sketchbook location text box.
<div align="center"><img src="https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/MaKey_MaKey_QuickStart/sketchbook3.png"></div>
Once you've got the folder in place, if you had Arduino open, close and re-open it to finish the addon installation.

### 3) Install the SevSeg library
Recent versions of the Serial 7-Segment Display firmware use the SevSeg library to control and update the display. You can find the most recent version of the library at it's [github repo page](https://github.com/sparkfun/SevSeg).

Make sure you **install the *SevSeg* folder in the *libraries* folder** in your Arduino sketchbook.

### 4) Connect an FTDI to the display
The S7S's FTDI header is on the left side (if you're looking at the display, right-side up) of the board. The 6 pins required to connect are faintly outlined by a white line. You can flip the display over and the 6-pins required more clearly - they go from the *-* pin to the *DTR* pin.

Either an [FTDI Basic](https://www.sparkfun.com/products/9716) or [FTDI Cable](https://www.sparkfun.com/products/9718) will work to upload a sketch to the display. Match up the labels on your FTDI device to those on the S7S (note the green wire on the FTDI cable is DTR, black should go to *-*).

Note that the FTDI basic/cable can also **supply power** to the display.

### 5) Upload some code!
If you want to practice, try loading the code from the [Serial7SegmentDisplay/firmware/Serial 7-Segment Display/Serial_7_Segment_Display_Firmware](https://github.com/sparkfun/Serial7SegmentDisplay/tree/master/firmware/Serial%207-Segment%20Display/Serial_7_Segment_Display_Firmware) directory. The main part of the source code is the **Serial_7_Segment_Display_Firmware.ino** file. Open that in Arduino.

First, you'll need to select *Serial 7-Segment Display* from the **Tools > Board** menu. This was added when we installed the addon in the first step.

<div align="center"><a href="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/boardSelection.png"><img src="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/boardSelection_medium.png"></a></div>

Then you'll need to select your FTDI board's serial port, under the **Tool > Serial Port** menu.

Now all that's need is to **Upload the code**.

### 6) Customizing the firmware
Say, for instance, you wanted the display to show a 10-bit ADC reading, rather than serial data received.

You could replace the entire `loop()` function with:
<pre>
<font color="#CC6600">char</font> analogChars[4];
<font color="#CC6600">void</font> <font color="#CC6600"><b>loop</b></font>()
{
&nbsp;&nbsp;<font color="#CC6600">if</font> (!(<font color="#CC6600">millis</font>() % 10))  <font color="#7E7E7E">// update adcReading 100 times a second</font>
&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#CC6600">int</font> analogReading = <font color="#CC6600">analogRead</font>(A7);
&nbsp;&nbsp;&nbsp;&nbsp;sprintf(analogChars,&nbsp;<font color="#006699">"%4d"</font>, analogReading);
&nbsp;&nbsp;}
&nbsp;&nbsp;myDisplay.DisplayString(analogChars,&nbsp;<font color="#CC6600">display</font>.decimals); <font color="#7E7E7E">
}

</pre>

That'll read the ADC on A7, and print out a value between 0 and 1023 to represent that reading. It updates the reading every 10ms.

So, hopefully that gives you an idea of what modifying the firmware looks like. We've tried to make the code as easy-to-modify as possible.
***

# Datasheet Links:
* [Datasheet Homepage](Serial-7-Segment-Display-Datasheet)
* [Hardware-Specifications](Hardware Specifications) - Electrical characteristics, voltage ratings, current usage, timing
* [Interface-Specifications](Interface Specifications) - UART, SPI, and I2C explanations
* [Basic Usage](Basic-Usage) - Displaying Numbers and Characters, Clearing, Cursor Control
* [Special Commands](Special-Commands) - Reset, Decimal, Cursor, Brightness, Baud, TWI address, and Individual segment control
* [Arduino-Examples](Arduino Examples) - Example Code for SPI and I2C