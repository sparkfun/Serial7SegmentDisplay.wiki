This page will discuss the Serial 7-Segment Display's special commands: 

1. [Clear display](Special-Commands#wiki-clear)
2. [Cursor control](Special-Commands#wiki-cursor)
3. [Decimal, colon, and apostrophe control](Special-Commands#wiki-decimal)
4. [Brightness control](Special-Commands#wiki-brightness)
5. [Individual segment control](Special-Commands#wiki-individual)
6. [Baud rate configuration](Special-Commands#wiki-baud)
7. [I2C address configuration](Special-Commands#wiki-i2cAddress)
8. [Factory reset](Special-Commands#wiki-reset).

First, a quick breakdown of the commands, their control byte and any data bytes:
<table align="center">
<tr align="center"><td><b>Special Command</b></td><td><b>Command byte</b></td><td><b>Data byte range</b></td><td><b>Data byte description</b></tr>
<tr align="center"><td>Clear display</td><td>0x76</td><td>None</td></tr>
<tr align="center"><td>Decimal control</td><td>0x77</td><td>0-63</td><td>1 bit per decimal</td></tr>
<tr align="center"><td>Cursor control</td><td>0x79</td><td>0-3</td><td>0=left=most, 3=right-most</td></tr>
<tr align="center"><td>Brightness control</td><td>0x7A</td><td>0-255</td><td>0=dimmest, 255=brightest</td></tr>
<tr align="center"><td>Digit 1 control</td><td>0x7B</td><td>0-127</td><td>1 bit per segment</td></tr>
<tr align="center"><td>Digit 2 control</td><td>0x7C</td><td>0-127</td><td>1 bit per segment</td></tr>
<tr align="center"><td>Digit 3 control</td><td>0x7D</td><td>0-127</td><td>1 bit per segment</td></tr>
<tr align="center"><td>Digit 4 control</td><td>0x7E</td><td>0-127</td><td>1 bit per segment</td></tr>
<tr align="center"><td>Baud rate config</td><td>0x7F</td><td>0-11</td><td>See baud section</tr>
<tr align="center"><td>I2C address Config</td><td>0x80</td><td>1-126</td><td>Data byte is I2C addres</td></tr>
<tr align="center"><td>Factory reset</td><td>0x80</td><td>None</td></tr>
</table>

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

**Note:** The clear display command byte value is equivalent to the ASCII value for the 'v' character. This value was chosen because 'v' is not all that displayable on a 7-segment display.

## <a name="cursor" id="cursor"></a>Cursor Control
When displayable data is received, the character is displayed at the current cursor position, and then the cursor progresses one spot forward. Upon displaying a character on the fourth digit (right-most), the cursor will progress to the first digit (left-most).

In the example above (printing _12Ab_), we assumed the cursor was positioned at digit 1.
<p align="center"><img src="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/animation_12ab_md.gif" /></p>
In this case, the next displayable byte received would overwrite the _1_ at position 1.

Only displayable data will advance the cursor. Command bytes, and command byte data are non-displayable bytes, they will not advance the cursor.

You can control the cursor using the **cursor control command**. To move the cursor, first send the cursor control byte (`0x79`), then send an 8-bit data byte with value between 0 and 3. A data value of 0 will set the cursor to position 1 (left-most), a value of 3 will set the cursor to the right-most digit.

###Example: Using the Move Cursor Command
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

## <a name="brightness" id="brightness"></a>Brightness Control

## <a name="individual" id="individual"></a>Individual Segment Control

## <a name="baud" id="baud"></a>Baud Rate Configuration

## <a name="i2cAddress" id="i2cAddress"></a>I2C Address Configuration

## <a name="reset" id="reset"></a>Factory Reset