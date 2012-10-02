This page will cover basic usage of the Serial 7-Segment Display. "Basic" as in how get the display to show number (0-9), and the limited characters and special characters it can display.

### Displaying Numbers
Display data is written to the display as a single byte. 8-bit values from 0 to 15 are displayed respectively as 0-9 and A-F. The display also accepts display data in ASCII-coded format.

**For example**, to display _12AB_ any of the following 4-byte patterns would be acceptable:

`[0x01][0x02][0x0A][0x0B]` (Actual binary values 1, 2, 10 and 11)

`[0x31][0x32][0x41][0x42]` (ASCII-code for '1', '2', 'a', 'b')

Or any combination of binary and ASCII values could be used.

Not all characters are displayable (the display does what it can with its limited resolution). Here's a table of byte values and the character's displayed:

<p align="center">Click to embiggen:<br>
<a href="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/ASCII-table3.png"><img src="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/ASCII-table3_sm.png" /></a></p>

Characters with no display mapping (the blank cells above) generate a blank digit. These 8-bit values will advance the cursor, but they will not display anything.

### Moving the Cursor
When displayable data is received, the character is displayed at the current cursor position, and then the cursor progresses one spot forward. Upon displaying a character on the fourth digit (right-most), the cursor will progress to the first digit (left-most).

In the example above (printing _12Ab_), we assumed the cursor was positioned at digit 1.
<p align="center"><img src="http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/animation_12ab_md.gif" /></p>
In this case, the next displayable byte received would overwrite the _1_.

Or, you can reset the cursor to position 1 by issuing the reset command...

### Clearing the Display