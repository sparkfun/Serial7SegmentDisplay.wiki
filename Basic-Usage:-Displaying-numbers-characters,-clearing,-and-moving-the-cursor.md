This page will cover basic usage of the Serial 7-Segment Display. "Basic" as in how get the display to show number (0-9), and the limited characters and special characters it can display.

### Displaying Numbers
Display data is written to the display as a single byte. 8-bit values from 0 to 15 are displayed respectively as 0-9 and A-F. The display also accepts display data in ASCII-coded format.

**For example**, to display _12AB_ any of the following 4-byte patterns would be acceptable:

`[0x01][0x02][0x0A][0x0B]` (Actual binary values 1, 2, 10 and 11)

`[0x31][0x32][0x41][0x42]` (ASCII-code for '1', '2', 'a', 'b')

Or any combination of binary and ASCII values could be used.

Not all characters are displayable (the display does what it can with its limited resolution). Here's a table of byte values and the character's displayed:
![Image?](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/Serial7SegmentDisplay/ASCII-table2_250.png)

!!! TODO: Insert a table here or something !!!
<table>
<tr>
<td> 0 </td>
<td> 1 </td>
</tr>
</table>
### Moving the Cursor

### Clearing the Display