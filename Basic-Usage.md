This page will cover basic usage of the Serial 7-Segment Display. "Basic" as in how get the display to show number (0-9), and the limited characters and special characters it can display. Also covered are two of the more fundamental commands: [cursor control](Basic-Usage#wiki-cursor) and [clearing the display](Basic-Usage#wiki-clear).

## <a name="display" id="display"></a>Displaying Numbers
Display data is written to the display as a single byte. 8-bit values from 0 to 15 are displayed respectively as 0-9 and A-F. The display also accepts display data in ASCII-coded format.

<div align="center"><img src="https://dlnmh9ip6v2uc.cloudfront.net/images/products/1/1/4/4/1/7_segment_display_-_RED_small.jpg"><img src="https://dlnmh9ip6v2uc.cloudfront.net/images/products/1/1/4/4/3/7_segment_display_-_YELLOW_small.jpg"><img src="https://dlnmh9ip6v2uc.cloudfront.net/images/products/1/1/4/4/0/7_segment_display_-_GREEN_small.jpg"><img src="https://dlnmh9ip6v2uc.cloudfront.net/images/products/1/1/4/4/2/7_segment_display_-_BLUE_small.jpg"></div>

### Example: Display _12Ab_ 

To display _12Ab_, any of the following 4-byte patterns would be acceptable:

`[0x01][0x02][0x0A][0x0B]` (Actual binary values 1, 2, 10 and 11)

`[0x31][0x32][0x41][0x42]` (ASCII-code for '1', '2', 'a', 'b')

Or any combination of binary and ASCII values could be used.

**Sample Arduino Snippet (Serial mode)**:
<pre>
<font color="#7E7E7E">//&nbsp;...&nbsp;after&nbsp;initializing&nbsp;Serial&nbsp;at&nbsp;the&nbsp;correct&nbsp;baud&nbsp;rate...</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x01);  <font color="#7E7E7E">// Hex value for 1, will display '1'</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600;">write</font>(<font color="#006699">'2'</font>);   <font color="#7E7E7E">// ASCII value for '2', will display '2'</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x0A);  <font color="#7E7E7E">// Hex value for 10, will display 'A'</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(<font color="#006699">'B'</font>);   <font color="#7E7E7E">// ASCII value for 'B', will display 'b'</font>
</pre>

### Which bytes are displayable?
Bytes of value 0-15 will display their hex equivalent (0-F) on the display. ASCII values for characters that can actually be displayed with the limited segments will generate an equivalent display. Not all characters are displayable (the display does what it can with its limited resolution). Here's a table of byte values and the character's displayed:
<p align="center">Click to embiggen:<br>
<a href="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/ASCII-table3.png"><img src="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/ASCII-table3_sm.png" /></a></p>
Characters with no display mapping (the blank cells above) generate a blank digit. These 8-bit values will advance the cursor, but the previously active digit will not display anything.

## <a name="cursor" id="cursor"></a>Moving the Cursor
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

Or, you can reset the cursor to position 1 by issuing the clear display command...

## <a name="clear" id="clear"></a>Clearing the Display
The clear display command performs two functions:
1. Clear the display - all LEDs, including segments and decimal points, are turned off.
2. Reset the cursor to position 1, the left-most digit.

The clear display command byte is `0x76`.

There is no data byte, so any displayable data sent after the clear display command will be displayed on digit 1.

**Arduino Sample Snippet (Serial Mode):**
In the above example, we can't be guaranteed that the cursor is at position 1. To ensure that it is, we can use the clear display command before sending our data.
<pre>
<font color="#7E7E7E">//&nbsp;...&nbsp;after&nbsp;initializing&nbsp;Serial&nbsp;at&nbsp;the&nbsp;correct&nbsp;baud&nbsp;rate...&nbsp;&nbsp;</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x76);  <font color="#7E7E7E">// Clear display command, resets cursor</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x01);  <font color="#7E7E7E">// Hex value for 1, will display '1'</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(<font color=" #006699">'2'</font>);   <font color="#7E7E7E">// ASCII value for '2', will display '2'</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(0x0A);  <font color="#7E7E7E">// Hex value for 10, will display 'A'</font>
<font color="#CC6600"><b>Serial</b></font>.<font color="#CC6600">write</font>(<font color="#006699">'B'</font>);   <font color="#7E7E7E">// ASCII value for 'B', will display 'b'</font>
</pre>

**Note:** The clear display command byte value is equivalent to the ASCII value for the 'v' character. This value was chosen because 'v' is not all that displayable on a 7-segment display.

***

# Datasheet Links:
* [Datasheet Homepage](Serial-7-Segment-Display-Datasheet)
* [Hardware-Specifications](Hardware-Specifications) - Electrical characteristics, voltage ratings, current usage, timing
* [Interface-Specifications](Interface-Specifications) - UART, SPI, and I2C explanations
* [Basic Usage](Basic-Usage) - Displaying Numbers and Characters, Clearing, Cursor Control
* [Special Commands](Special-Commands) - Reset, Decimal, Cursor, Brightness, Baud, TWI address, and Individual segment control
* [Arduino-Examples](Arduino-Examples) - Example Code for SPI and I2C
* [Customizing-the-Display](Customizing-the-Display) - Uploading a custom Arduino Sketch