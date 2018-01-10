<h3> Introduction </h3>
The Scantron card looks like this:<br />
<img src="https://i.imgur.com/BtIr22U.jpg" width="480">

<p> This program only works with this exact type of Scantron card. As of January 2018 we are not aware of any changes to this in the foreseeable future, so there is no error checking to make sure the correct card is being used. All references in the code to the card's data are in this orientation because that is how the raw data is read in from the Scantron machine. This is the exact card being used in the example raw_scantron_data in Scantron.cs.</p>

<p>This is the raw data for the Scantron card in the image above:</p>
<p><details>
b3F33F0FF#F0#DF00#\Fb033#Q0#\Fa3F00F0FF#F0#DF00#\Fb0033#P0#\Fa3#S0#\Fb0003#P0#\Fa4F#H05#I0#[FEb3#S0#\Fa4#G0F08#I0#\Fb#T0#\Fa33000F00034#I0#\Fb#T0#\Fa3303F#E05#I0#\Fb#T0#\Fa333000E003#J0#\Fb#T0#\Fa30F#F037#I0#\Fb#T0#\Fa300F#F07#I0#\Fb#T0#\Fa3#H0F4#I0#\FaF#H047#I0#\Fb#T0#\Fa4334F00F#L0#\Fb#T0#\Fa433F#P0#\Fb#T0#\Fa33F#G0F00F#F0#\Fb#T0#\Fb#T0#\Fa3D00F#O0#\FaF3003#O0#\Fb#T0#\Fb#T0#\Fa3000F#D0E#D0E#E0#\Fb#T0#\Fa300F#D0F#D0E#F0#\Fb#T0#\Fa30F#D0F#D0F#G0#\Fb#T0#\Fa0E#D0F#D0F#H0#\FaF#D0F#D0F#I0#\Fb#T0#\Fb#T0#\Fa#D0F#D0E#D0E#E0#\Fb#T0#\Fa000F#D0F#D0F#F0#\Fb#T0#\Fa00C#D0F#D0F#G0#\Fb#T0#\Fa0E#D0F#D0F#H0#\FaF#D0F#D0F#I0#\Fb#T0#\Fb#T0#\Fa#D0D#D0F#D0F#E0#\Fb#T0#\Fa000F#D0F#D0F#F0#\Fb#T0#\Fa30F#D0F#D0F#G0#\Fb#S05#\Fa0D#D0F#D0F#H0#\FaE#D0D#D0E#H06#\F$
</details></p>

<p>This is the same data formatted to be more legible:</p>
<p>
<details>
b3F33F0FF#F0#DF00#\F<br />
b033#Q0#\F<br />
a3F00F0FF#F0#DF00#\F<br />
b0033#P0#\F<br />
a3#S0#\F<br />
b0003#P0#\F<br />
a4F#H05#I0#[FE<br />
b3#S0#\F<br />
a4#G0F08#I0#\F<br />
b#T0#\F<br />
a33000F00034#I0#\F<br />
b#T0#\F<br />
a3303F#E05#I0#\F<br />
b#T0#\F<br />
a333000E003#J0#\F<br />
b#T0#\F<br />
a30F#F037#I0#\F<br />
b#T0#\F<br />
a300F#F07#I0#\F<br />
b#T0#\F<br />
a3#H0F4#I0#\F<br />
aF#H047#I0#\F<br />
b#T0#\F<br />
a4334F00F#L0#\F<br />
b#T0#\F<br />
a433F#P0#\F<br />
b#T0#\F<br />
a33F#G0F00F#F0#\F<br />
b#T0#\F<br />
b#T0#\F<br />
a3D00F#O0#\F<br />
aF3003#O0#\F<br />
b#T0#\F<br />
b#T0#\F<br />
a3000F#D0E#D0E#E0#\F<br />
b#T0#\F<br />
a300F#D0F#D0E#F0#\F<br />
b#T0#\Fa30F#D0F#D0F#G0#\F<br />
b#T0#\F<br />
a0E#D0F#D0F#H0#\F<br />
aF#D0F#D0F#I0#\F<br />
b#T0#\F<br />
b#T0#\F<br />
a#D0F#D0E#D0E#E0#\F<br />
b#T0#\F<br />
a000F#D0F#D0F#F0#\F<br />
b#T0#\F<br />
a00C#D0F#D0F#G0#\F<br />
b#T0#\F<br />
a0E#D0F#D0F#H0#\F<br />
aF#D0F#D0F#I0#\F<br />
b#T0#\F<br />
b#T0#\F<br />
a#D0D#D0F#D0F#E0#\F<br />
b#T0#\F<br />
a000F#D0F#D0F#F0#\F<br />
b#T0#\F<br />
a30F#D0F#D0F#G0#\F<br />
b#S05#\F<br />
a0D#D0F#D0F#H0#\F<br />
aE#D0D#D0E#H06#\F$
</details></p>

<p>The data is read in left-to-right, top-to-bottom in the orientation of the image above. Each line is a line on the Scantron card denoted by the black marks along the left side. There are twice as many lines in the raw data as there are on the card itself because it scans both the back and front sides. Each line on the front side is denoted by an "a" and each line on the back side is denoted by a "b".</p>

<h3> Characters</h3>
<p>The exact function of the Scantron machine is to scan over the card and mark down how dark a given location on the card is on a scale of 0 to F, with 0 being white and F being black. More information on the read levels is on page 71 of the Scantron machine's Technical Reference Guide.</p>

<p><b>Example:</b> The fifth line on the front of the card <b>a33000F00034#I0#\F</b>, which is the third digit of the WID. The two 3's in this data are the smudge marks over the 8 and 9 bubbles on this line that have come from running the card through the machine so many times. The three 0's are the unmarked 5-7 bubbles. The F is the 4 bubble, which is filled in. The 0's, 3, and 4 are unmarked and smudges again. After this are compressed characters, which are explained below.</p>

<h3> Compression </h3>
<p>The "#" characters denote that characters have been compressed. The # was set in the Scantron machine's settings. The character immediately following the # is number of times the compressed character appears. The character immediately following this compression number is the character that has been compressed. More information on translating compression is on page 40 of the Scantron machine's Technical Reference Guide.</p>
<p><b>Example</b>: The fifth line on the front of the card <b>a33000F00034#I0#\F</b>, which is the third digit of the WID. The first # has an "I" immediately after it. Converting this to its ascii number gives us 73. Subtracting the hex number 40 (as per the Scantron machine's Technical Reference Guide) gives us the decimal subtraction 73 - 64 = 9. The character after this amount character is 0.
<p>So this section of the data, uncompressed, is <b>00000000</b>. Using the black blocks at the top of the card as a guide, you can count the unmarked spaces after 0 bubble and you will find that there are 9 to reach the right edge of the Scatron card.</p>
<p>To uncompress the rest of the code <b>#\F</b> we get the ascii number of "\", which is 92. 92 - 64 = 28 and the character is F. This means the uncompressed code is <b>FFFFFFFFFFFFFFFFFFFFFFFFFFFF</b>.</p>
<p>So the full uncompressed data is <b>a33000F0003400000000FFFFFFFFFFFFFFFFFFFFFFFFFFFF</b>. The Scantron machine reads the entire width of the scanner because wider cards are available. Since the cards Kansas State University uses are not this wide, the empty space is just read as the black part of the Scantron machine.</p>