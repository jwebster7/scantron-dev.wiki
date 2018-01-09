The Scantron card looks like this: ![](https://i.imgur.com/BtIr22U.jpg)

All code referencing the card are in that orientation. Explain the conversion of indexes and two-dimensional stuff

In the raw data each side is denoted by an "a" or a "b". Our example Scantron card's raw data is as follows:
<details>
`b3F33F0FF#F0#DF00#\\Fb033#Q0#\\Fa3F00F0FF#F0#DF00#\\Fb0033#P0#\\Fa3#S0#\\Fb0003#P0#\\Fa4F#H05#I0#[FEb3#S0#\\Fa4#G0F08#I0#\\Fb#T0#\\Fa33000F00034#I0#\\Fb#T0#\\Fa3303F#E05#I0#\\Fb#T0#\\Fa333000E003#J0#\\Fb#T0#\\Fa30F#F037#I0#\\Fb#T0#\\Fa300F#F07#I0#\\Fb#T0#\\Fa3#H0F4#I0#\\FaF#H047#I0#\\Fb#T0#\\Fa4334F00F#L0#\\Fb#T0#\\Fa433F#P0#\\Fb#T0#\\Fa33F#G0F00F#F0#\\Fb#T0#\\Fb#T0#\\Fa3D00F#O0#\\FaF3003#O0#\\Fb#T0#\\Fb#T0#\\Fa3000F#D0E#D0E#E0#\\Fb#T0#\\Fa300F#D0F#D0E#F0#\\Fb#T0#\\Fa30F#D0F#D0F#G0#\\Fb#T0#\\Fa0E#D0F#D0F#H0#\\FaF#D0F#D0F#I0#\\Fb#T0#\\Fb#T0#\\Fa#D0F#D0E#D0E#E0#\\Fb#T0#\\Fa000F#D0F#D0F#F0#\\Fb#T0#\\Fa00C#D0F#D0F#G0#\\Fb#T0#\\Fa0E#D0F#D0F#H0#\\FaF#D0F#D0F#I0#\\Fb#T0#\\Fb#T0#\\Fa#D0D#D0F#D0F#E0#\\Fb#T0#\\Fa000F#D0F#D0F#F0#\\Fb#T0#\\Fa30F#D0F#D0F#G0#\\Fb#S05#\\Fa0D#D0F#D0F#H0#\\FaE#D0D#D0E#H06#\\F$`
</details><br />

Formatted to be more legible: 
<details>
`b3F33F0FF#F0#DF00#\\F<br />
b033#Q0#\\F<br />
a3F00F0FF#F0#DF00#\\F<br />
b0033#P0#\\F<br />
a3#S0#\\F<br />
b0003#P0#\\F<br />
a4F#H05#I0#[FE<br />
b3#S0#\\F<br />
a4#G0F08#I0#\\F<br />
b#T0#\\F<br />
a33000F00034#I0#\\F<br />
b#T0#\\F<br />
a3303F#E05#I0#\\F<br />
b#T0#\\F<br />
a333000E003#J0#\\F<br />
b#T0#\\F<br />
a30F#F037#I0#\\F<br />
b#T0#\\F<br />
a300F#F07#I0#\\F<br />
b#T0#\\F<br />
a3#H0F4#I0#\\F<br />
aF#H047#I0#\\F<br />
b#T0#\\F<br />
a4334F00F#L0#\\F<br />
b#T0#\\F<br />
a433F#P0#\\F<br />
b#T0#\\F<br />
a33F#G0F00F#F0#\\F<br />
b#T0#\\F<br />
b#T0#\\F<br />
a3D00F#O0#\\F<br />
aF3003#O0#\\F<br />
b#T0#\\F<br />
b#T0#\\F<br />
a3000F#D0E#D0E#E0#\\F<br />
b#T0#\\F<br />
a300F#D0F#D0E#F0#\\F<br />
b#T0#\\Fa30F#D0F#D0F#G0#\\F<br />
b#T0#\\F<br />
a0E#D0F#D0F#H0#\\F<br />
aF#D0F#D0F#I0#\\F<br />
b#T0#\\F<br />
b#T0#\\F<br />
a#D0F#D0E#D0E#E0#\\F<br />
b#T0#\\F<br />
a000F#D0F#D0F#F0#\\F<br />
b#T0#\\F<br />
a00C#D0F#D0F#G0#\\F<br />
b#T0#\\F<br />
a0E#D0F#D0F#H0#\\F<br />
aF#D0F#D0F#I0#\\F<br />
b#T0#\\F<br />
b#T0#\\F<br />
a#D0D#D0F#D0F#E0#\\F<br />
b#T0#\\F<br />
a000F#D0F#D0F#F0#\\F<br />
b#T0#\\F<br />
a30F#D0F#D0F#G0#\\F<br />
b#S05#\\F<br />
a0D#D0F#D0F#H0#\\F<br />
aE#D0D#D0E#H06#\\F$`
</details>