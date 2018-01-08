This class holds data for an individual student. This is also where the data translation takes place so its fields don't have to be accessed by other classes.


## Fields

### raw_student_data
This string stores the compressed, illegible form of the Scantron data for this student. It is what is stored in the cards list in Scantron.cs.

### wid
This string stores the student's WID.

### grant_permission
There is a bubble on the Scantron card that the student is supposed to fill out to give permission to the instructor to post their score. This does not appear to have any actual effect on how the data is uploaded to Canvas. This string is "1" if it is filled out, and "-" if it is not.

### test_version
This string stores what version of this test the student took.

### sheet_number
This string stores what sheet number the given Scantron card is. Sheet number 1 contains questions 1-50, sheet number 2 contains questions 51-100, etc. The vast majority of exams only use one card. The way Canvas reads in more than 50 questions for a student is by checking this number, so if the quiz on Canvas only has 50 questions and this number is 2 or higher, the quiz won't be filled out at all for this student.

### answers
This array of strings holds the answers formatted in a way for the data file to be written correctly. [Format Details](https://github.com/prometheus1994/scantron-dev/wiki/Data-File-Format)


## Methods

### Student()
This is the constructor for the class.<br />
The parameter raw_student_data is exactly what is says.<br />
Each of the methods are described below. All four methods in the constructor are for translating raw_student_data to be usable.

### RemoveBackSide()
Both sides of the Scantron card are read in when it is scanned. In the raw data each side is denoted by an "a" or a "b". Our example Scantron card's raw data is as follows:
<details>
`b3F33F0FF#F0#DF00#\\Fb033#Q0#\\Fa3F00F0FF#F0#DF00#\\Fb0033#P0#\\Fa3#S0#\\Fb0003#P0#\\Fa4F#H05#I0#[FEb3#S0#\\Fa4#G0F08#I0#\\Fb#T0#\\Fa33000F00034#I0#\\Fb#T0#\\Fa3303F#E05#I0#\\Fb#T0#\\Fa333000E003#J0#\\Fb#T0#\\Fa30F#F037#I0#\\Fb#T0#\\Fa300F#F07#I0#\\Fb#T0#\\Fa3#H0F4#I0#\\FaF#H047#I0#\\Fb#T0#\\Fa4334F00F#L0#\\Fb#T0#\\Fa433F#P0#\\Fb#T0#\\Fa33F#G0F00F#F0#\\Fb#T0#\\Fb#T0#\\Fa3D00F#O0#\\FaF3003#O0#\\Fb#T0#\\Fb#T0#\\Fa3000F#D0E#D0E#E0#\\Fb#T0#\\Fa300F#D0F#D0E#F0#\\Fb#T0#\\Fa30F#D0F#D0F#G0#\\Fb#T0#\\Fa0E#D0F#D0F#H0#\\FaF#D0F#D0F#I0#\\Fb#T0#\\Fb#T0#\\Fa#D0F#D0E#D0E#E0#\\Fb#T0#\\Fa000F#D0F#D0F#F0#\\Fb#T0#\\Fa00C#D0F#D0F#G0#\\Fb#T0#\\Fa0E#D0F#D0F#H0#\\FaF#D0F#D0F#I0#\\Fb#T0#\\Fb#T0#\\Fa#D0D#D0F#D0F#E0#\\Fb#T0#\\Fa000F#D0F#D0F#F0#\\Fb#T0#\\Fa30F#D0F#D0F#G0#\\Fb#S05#\\Fa0D#D0F#D0F#H0#\\FaE#D0D#D0E#H06#\\F$`
</details>