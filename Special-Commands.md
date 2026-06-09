This page will discuss the Serial 7-Segment Display's special commands: 

1. [Clear display](Special-Commands#wiki-clear)
2. [Cursor control](Special-Commands#wiki-cursor)
3. [Decimal, colon, and apostrophe control](Special-Commands#wiki-decimal)
4. [Brightness control](Special-Commands#wiki-brightness)
5. [Individual segment control](Special-Commands#wiki-individual)
6. [Baud rate configuration](Special-Commands#wiki-baud)
7. [I2C address configuration](Special-Commands#wiki-i2cAddress)
8. [Factory reset](Special-Commands#wiki-reset)

First, a quick breakdown of the commands, their control byte and any data bytes:
<table align="center">
<tr align="center"><td><b>Special Command</b></td><td><b>Command byte</b></td><td><b>Data byte range</b></td><td><b>Data byte description</b></tr>
<tr align="center"><td>Clear display</td><td>0x76</td><td>None</td></tr>
<tr align="center"><td>Decimal control</td><td>0x77</td><td>0-63</td><td>1 bit per decimal</td></tr>
<tr align="center"><td>Cursor control</td><td>0x79</td><td>0-3</td><td>0=left=most, 3=right-most</td></tr>
<tr align="center"><td>Brightness control</td><td>0x7A</td><td>0-100</td><td>0=dimmest, 100=brightest</td></tr>
<tr align="center"><td>Digit 1 control</td><td>0x7B</td><td>0-127</td><td>1 bit per segment</td></tr>
<tr align="center"><td>Digit 2 control</td><td>0x7C</td><td>0-127</td><td>1 bit per segment</td></tr>
<tr align="center"><td>Digit 3 control</td><td>0x7D</td><td>0-127</td><td>1 bit per segment</td></tr>
<tr align="center"><td>Digit 4 control</td><td>0x7E</td><td>0-127</td><td>1 bit per segment</td></tr>
<tr align="center"><td>Baud rate config</td><td>0x7F</td><td>0-11</td><td>See baud section</tr>
<tr align="center"><td>I2C address Config</td><td>0x80</td><td>1-126</td><td>Data byte is I2C addres</td></tr>
<tr align="center"><td>Factory reset</td><td>0x81</td><td>None</td></tr>
</table>

These commands can be sent to the display using any of the three communication methods (serial, SPI, I2C). For ease of understanding, Arduino examples are shown using serial.

## <a name="clear" id="clear"></a>Clear Display
The clear display command performs two functions:
1. Clear the display - all LEDs, including segments and decimal points, are turned off.
2. Reset the cursor to position 1, the left-most digit.

The clear display command byte is `0x76`.

There is no data byte, so any displayable data sent after the clear display command will be displayed on digit 1.

**Arduino Sample Snippet (Serial Mode):**
To make the display read _12Ab_., we can't be guaranteed that the cursor is at position 1. To ensure that it is, we can use the clear display command before sending our data.
<pre>
<font color="#7E7E7E">//&nbsp;...&nbsp;after&nbsp;initializing&nbsp;Serial&nbsp;at&nbsp;the&nbsp;correct&nbsp;baud&nbsp;rate...&nbsp;&nbsp;</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x76);  <font color="#7E7E7E">// Clear display command, resets cursor</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x01);  <font color="#7E7E7E">// Hex value for 1, will display '1'</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(<font color=" #006699">'2'</font>);   <font color="#7E7E7E">// ASCII value for '2', will display '2'</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x0A);  <font color="#7E7E7E">// Hex value for 10, will display 'A'</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(<font color="#006699">'B'</font>);   <font color="#7E7E7E">// ASCII value for 'B', will display 'b'</font>
</pre>
<p align="center"><img src="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/animation_12ab_md.gif" /></p>

**Note:** The clear display command byte value is equivalent to the ASCII value for the 'v' character. This value was chosen because 'v' is not all that displayable on a 7-segment display.

## <a name="cursor" id="cursor"></a>Cursor Control
You can control the cursor using the cursor control command. To move the cursor, first send the cursor control byte `0x79`, then send an 8-bit data byte with **value between 0 and 3**. A data value of 0 will set the cursor to position 1 (left-most), a value of 3 will set the cursor to the right-most digit.

### Example: Using the Move Cursor Command
To set the cursor to the second digit (the digit immediately left of the colon), send the following 2-byte sequence: `[0x79][0x01]`

**Sample Arduino Snippet (Serial Mode)**:
<pre>
<font color="#7E7E7E">//&nbsp;...&nbsp;after&nbsp;initializing&nbsp;Serial&nbsp;at&nbsp;the&nbsp;correct&nbsp;baud&nbsp;rate...</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x79); <font color="#7E7E7E">// Send the Move Cursor Command</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x01); <font color="#7E7E7E">// Send the data byte, with value 1</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(7);    <font color="#7E7E7E">// Write a 7, should be displayed on 2nd digit</font>
</pre>

If the data byte is outside the allowable range (0-3), the cursor command is ignored.

Or, you can reset the cursor to position 1 by issuing the clear display command.

## <a name="decimal" id="decimal"></a>Decimal, Colon and Apostrophe Control
This command gives you control over each of the four decimal points, the colon, and the apostrophe between digits 3 and 4.

To turn on or off any of the decimal points first send the decimal control command `0x77` followed by a data byte.

Each of the six least significant bytes of the **data byte** represent one decimal point (or two in the case of the colon). A 1 will turn the decimal point on, a 0 will turn it off. The most significant two bits in the data byte have no effect on the display.

The following figure shows the bit representation for each decimal point (0 is the least significant bit):
<div align="center">
<table align="center">
<tr align="center"><td>Bit:</td><td>7 (msb)</td><td>6</td><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td><td>0 (lsb)</td></tr>
<tr align="center"><td>Segment:</td><td>X</td><td>X</td><td>Apostrophe</td><td>Colon</td><td>Decimal 3</td><td>Decimal 2</td><td>Decimal 1</td><td>Decimal 0</td></tr>
</table>
</div>
<p align="center"><img src="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/decimal_bits_sm.png"\></p>

**Note:** Because they're wired together inside the LED, the two colon dots cannot be individually controlled. Both will either be on or off.

### Example: Turning on the colon, apostrophe, and far-right decimal point
To turn on the colon, apostrophe, and far-right decimal point we need to set bits 4, 5, and 3, respectively. Our data byte will therefore be: `0b00111000` (ie. hex `0x38`, or decimal `56`).

So a two byte sequence of `0x77``0x38` should be sent.

**Sample Arduino Snippet (Serial mode)**
<pre>
<font color=" #7E7E7E">//&nbsp;...&nbsp;after&nbsp;initializing&nbsp;Serial&nbsp;at&nbsp;the&nbsp;correct&nbsp;baud&nbsp;rate...&nbsp;&nbsp;</font>
<font color=" #CC6600"><b>Serial</b></font>.<font color=" #CC6600">write</font>(0x77);  <font color=" #7E7E7E">// Decimal control command</font>
<font color=" #CC6600"><b>Serial</b></font>.<font color=" #CC6600">write</font>(0b00111000);  <font color=" #7E7E7E">// Turns on colon, apostrophoe, and far-right decimal</font>
</pre>
<p align="center"><img src="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/animation_decimals_md.gif"\></p>

## <a name="brightness" id="brightness"></a>Brightness Control
The brightness of the display can be controlled via internal PWM.

To control the brightness of the display, first send the special command character `0x7A`, followed by a data byte. The data byte can be any number **between 0 and 100**. 0 represents the dimmest setting, while 100 sets the display to its brightest. A value greater than 100 will be rendered as 100.

After the screen receives the brightness command, the brightness value is written into the processor's non-volatile memory. So the display will retain the same brightness level upon power cycling.

**Note:** The brightness command will have no effect on the currently displayed values. The display will remain the same.

### Example: Setting the display to its dimmest level
To set the display to the dimmest possible setting, we need to send 0 for the data byte. The required two-byte stream would be: `0x7A``0x00`.

**Sample Arduino Snippet (Serial Mode)**
<pre>
<font color="#7E7E7E">//&nbsp;...&nbsp;after&nbsp;initializing&nbsp;Serial&nbsp;at&nbsp;the&nbsp;correct&nbsp;baud&nbsp;rate...&nbsp;&nbsp;</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x7A);  <font color="#7E7E7E">// Brightness control command</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>((<font color="#CC6600">byte</font>) 0);  <font color="#7E7E7E">// dimmest value (must type-def 0)</font>
</pre>
<p align="center"><img src="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/animation_brightness_md.gif"\></p>

## <a name="individual" id="individual"></a>Individual Segment Control
Single character control allows you to control each individual segment of each digit. Four different command bytes control each of the four digits:
<div align="center"><table>
<tr align="center"><td><b>Digit Position</b></td><td><b>Command Byte</b></td></tr>
<tr align="center"><td>1</td><td>0x7B</td></tr>
<tr align="center"><td>2</td><td>0x7C</td></tr>
<tr align="center"><td>3</td><td>0x7D</td></tr>
<tr align="center"><td>4</td><td>0x7E</td></tr>
</table>
</div>

Like the decimal command, the data byte uses individual bits to control each of the segments. The 7 least-significant bits control each of the segments, as diagrammed below:
<p align="center"><img src="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/digitControl_md.png"/></p>

<div align="center">
<table align="center">
<tr align="center"><td>Bit:</td><td>7 (msb)</td><td>6</td><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td><td>0 (lsb)</td></tr>
<tr align="center"><td>Segment:</td><td>X</td><td>7</td><td>6</td><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td></tr>
</table>
</div>

The most significant bit has no effect on the display.

The individual segment control commands will have no effect on the cursor, which will remain at whatever position it was before the command was issued.

### Example: Making wacky displays
Maybe you've got a hankering to create some sort of knock-off [_Predator_ self-destruct clock](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/predator2-sef-destruct.jpg)? And need to create a new numeral system:
<p align="center"><img src="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/individualExample_md.png"/></p>
The display example above would require the following byte sequence:<br>
`0x7B``0b01100010` <--- Will set digit 1's B, F, and G segments<br>
`0x7C``0b00011011` <--- Will set digit 2's A, B, D, and E segments<br>
`0x7D``0b00101110` <--- Will set digit 3's B, C, D, and F segments<br>
`0x7E``0b01010011` <--- Will set digit 4's A, B, E, and G segments<br>

**Arduino Sample Snippet (Serial Mode):**
<pre>
<font color="#7E7E7E">//&nbsp;...&nbsp;after&nbsp;initializing&nbsp;Serial&nbsp;at&nbsp;the&nbsp;correct&nbsp;baud&nbsp;rate..</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(<font color="#006699">0x76</font>);  <font color="#7E7E7E">// Clear the display</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x7B);  <font color="#7E7E7E">// Digit 1 control</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0b01100010);  <font color="#7E7E7E">// set segments B, F, G</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x7C);  <font color="#7E7E7E">// Digit 2 control</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0b00011011);  <font color="#7E7E7E">// set segments A, B, D, E</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x7D);  <font color="#7E7E7E">// Digit 3 control</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0b00101110);  <font color="#7E7E7E">// set segments B, C, D, F</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x7E);  <font color="#7E7E7E">// Digit 4 control</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0b01010011);  <font color="#7E7E7E">// set segments A, B, E, G</font>
</pre>

## <a name="baud" id="baud"></a>Baud Rate Configuration
By default the display's baud rate is set to 9600bps. This can be configured using the baud rate configuration command: `0x7F`.

This command should be followed by a single data byte, between 0 and 11. The following table matches the data byte value with the corresponding baud rate setting:

<div align="center">
<table align="center">
<tr align="center"><td><b>Data Byte Value</b></td><td><b>Baud rate setting (bps)</b></td></tr>
<tr align="center"><td>0</td><td>2400</td></tr>
<tr align="center"><td>1</td><td>4800</td></tr>
<tr align="center"><td>2</td><td>9600</td></tr>
<tr align="center"><td>3</td><td>14400</td></tr>
<tr align="center"><td>4</td><td>19200</td></tr>
<tr align="center"><td>5</td><td>38400</td></tr>
<tr align="center"><td>6</td><td>57600</td></tr>
<tr align="center"><td>7</td><td>76800</td></tr>
<tr align="center"><td>8</td><td>115200</td></tr>
<tr align="center"><td>9</td><td>250000</td></tr>
<tr align="center"><td>10</td><td>500000</td></tr>
<tr align="center"><td>11</td><td>1000000</td></tr>
</table>
</div>

Your mileage may vary (YMMV) with the higher baud rates (higher than 57600), where the error increases significantly.

Once the baud rate command is received, and accepted, the value is stored in **non-volatile memory**. The display will retain this baud setting even upon losing and regaining power, until it is changed again.

**Note:** Data byte values out of the 0-11 range will cause the baud rate configuration command to be ignored.

Setting the baud rate does not clear the display or reset the cursor.

## <a name="i2cAddress" id="i2cAddress"></a>I2C Address Configuration (0x80)
If you're using more than one display on the same I2C bus, you'll need to change at least one of their addresses. The I2C address configuration command is `0x80`.

A single data byte should follow the command. The data byte will represent the devices _new_ I2C address. 7-bit values between 0x01 and 0x7E (1-126) are acceptable. Any values outside this range will be ignored.

Once the I2C address command and a valid data byte have been received, the new I2C address will be stored in **non-volatile memory**. This means the display will retain its new I2C address even up power cycling.

###Example: Setting the I2C Address to 0x42
The following two-byte sequence could be used to set the display's address to 0x42: `0x80``0x42`.

It may be handy to send this command in Serial mode. Before connecting the display to your I2C bus.

**Sample Arduino Snippet (Serial Mode)**

<pre>
<font color="#7E7E7E">//&nbsp;...&nbsp;after&nbsp;initializing&nbsp;Serial&nbsp;at&nbsp;the&nbsp;correct&nbsp;baud&nbsp;rate..</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x80);  <font color="#7E7E7E">// I2C Address Config command</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x42);  <font color="#7E7E7E">// Set 7-bit address to 0x42</font>
</pre>

## <a name="reset" id="reset"></a>Factory Reset (0x81)
If your display is unresponsive (usually this is due to an unknown baud rate setting), try using the factory reset command: `0x81`. This command does not have a trailing data byte. 

After receiving this command, the display performs three actions:  
1. Set the baud rate to 9600 bps. This setting is saved in non-volatile memory.
2. Set the I2C address to the default 0x71. This is saved in non-volatile memory too.
3. Rest the brightness to 100%. Again, stored in non-volatile memory.

###Example: Recovering from an unknown baud rate
The most common problem with these displays is when they're accidentally configured to an undesired baud rate. They become unresponsive to the expected baud rate, and because this setting is stored in memory it can be hard to recover from. **Side-note**: If you have the display connected to your Arduino's hardware serial pins, which are also used to program the board, there's a chance the display could receive commands - like baud setting - that weren't meant for it.

The following lines of Arduino code have come in handy, when you need to bring the display back to its default setting:

<pre>
<font color="#CC6600">int</font> baudRates[12] = {2400, 4800, 9600, 14400, 19200, 38400, 
57600,&nbsp;76800,&nbsp;115200,&nbsp;250000,&nbsp;500000,&nbsp;1000000};
<font color="#CC6600">for</font> (<font color="#CC6600">int</font> i=0; i&lt;12; i++)
{
&nbsp;&nbsp;<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">begin</font>(baudRates[i]);  <font color="#7E7E7E">// Set new baud rate</font>
&nbsp;&nbsp;<font color="#CC6600">delay</font>(10);  <font color="#7E7E7E">// Arduino needs a moment to setup serial</font>
&nbsp;&nbsp;<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x81);  <font color="#7E7E7E">// Send factory reset command</font>
}

<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">begin</font>(9600);
<font color="#CC6600">delay</font>(10);  <font color="#7E7E7E">// Arduino needs a moment to setup serial</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x76);  <font color="#7E7E7E">// Clear the display</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(<font color="#006699">'t'</font>);
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(<font color="#006699">'e'</font>);
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(<font color="#006699">'s'</font>);
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(<font color="#006699">'t'</font>);
</pre>

The factory reset command is sent from all possible baud rates. The display should show _teSt_ once properly configured to 9600 bps.

***

# Datasheet Links:
* [Datasheet Homepage](Serial-7-Segment-Display-Datasheet)
* [Hardware Specifications](Hardware-Specifications) - Electrical characteristics, voltage ratings, current usage, timing
* [Interface Specifications](Interface-Specifications) - UART, SPI, and I2C explanations
* [Basic Usage](Basic-Usage) - Displaying Numbers and Characters, Clearing, Cursor Control
* [Arduino Examples](Arduino-Examples) - Example Code for SPI and I2C
* [Customizing the Display](Customizing-the-Display) - Uploading a custom Arduino Sketch