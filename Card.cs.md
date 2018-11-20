This class holds data for an individual student. This is also where the data translation takes place so its fields don't have to be accessed by other classes.


## Fields

### raw_card_data
This string stores the compressed, illegible form of the Scantron data for this card.

### wid
This string stores the student's WID.

### grant_permission
There is a bubble on the Scantron card that the student is supposed to fill out to give permission to the instructor to post their score. This does not appear to have any actual effect on how the data is uploaded to Canvas. This string is "1" if it is filled out, and "-" if it is not.

### test_version
This int stores what version of this test the student took.

### sheet_number
This int stores what sheet number the given Scantron card is. Sheet number 1 contains questions 1-50, sheet number 2 contains questions 51-100, etc. The vast majority of exams only use one card. The way Canvas reads in more than 50 questions for a student is by checking this number, so if the quiz on Canvas only has 50 questions and this number is 2 or higher, the quiz won't be filled out at all for this student.

### response
This array of [Questions](https://github.com/prometheus1994/scantron-dev/wiki/Question.cs) holds the bubbles filled out on this card.

### front_of_card_symbol
Character denoted the line following it is located on the front of the card.

### back_of_card_symbol
Character denoted the line following it is located on the back of the card.

### compression_symbol
Character specified on the Scantron machine's configuration sheet denoting [compression](https://github.com/prometheus1994/scantron-dev/wiki/Raw-Scantron-Data-Explanation#-compression-).

## Properties

### TestVersion

Returns test_version field, but returns 1 if test_version is 0. If a student does not fill in a test version, 0 is the default given by GetDarkestBubble() in this class.

### WID

Returns wid field.

### SheetNumber

Returns sheet_number field, but returns 1 if test_version is 0. If a student does not fill in a sheet number, 0 is the default given by GetDarkestBubble() in this class.

### Response

Returns response field.


## Methods

### Card()
The constructor for the class.<br />
The parameter raw_card_data is exactly what is says.<br />
Each of the methods are described below. All four methods in the constructor are for translating raw_card_data to be usable.

### RemoveBackSide()
Both sides of the Scantron card are read in when it is scanned. This method removes the lines from the back side. More details can be found [here](https://github.com/prometheus1994/scantron-dev/wiki/Raw-Scantron-Data-Explanation).<br />
This method has a loop that runs while there are any b's in the data string. When it finds a b, it removes all data between it and the next a or end of the data string, including any b's and a's.<br />

### Uncompress()
This method [uncompresses](https://github.com/prometheus1994/scantron-dev/wiki/Raw-Scantron-Data-Explanation#-compression-) the data string.<br />
This method has a loop that runs while there are any #'s in the data string. When it finds a #, it uncompresses the character two characters after it into the amount one character after it.

### Format()
This method removes any unusable sections of the data string. More details one which parts are extraneous can be found [here](https://github.com/prometheus1994/scantron-dev/wiki/Raw-Scantron-Data-Explanation).<br />
This method splits raw_student_data into a list rather than into an array, because of a list's Remove() method.<br /><br />
The top two lines are removed. When the topmost/lowest index of a list is removed, the remaining elements of a list are shifted, so the 0 index is removed twice.<br /><br />
The **WID** section trims down to the 0 bubble for all 9 available WID digits, which ends up being 10 characters long for each line.<br /><br />
The **grant permission**, **test version**, **sheet number**, and **first five questions** section is trimmed down to the rightmost bubbles in each of the 5 lines in this sections. This results in staggered line length, where the first and fifth lines are 11 characters long, the second and fourth lines are 8 characters long, and the third line is 14 characters long.<br /><br />
The section containing questions 6-50 is simply trimmed down to the rightmost bubbles, which is 15 character long.<br /><br />
At the end of this method the card lines are joined again into the raw_student_data string.

### TranslateData()
This method takes the uncompressed, trimmed data and assigns it to the fields in this class.<br />
This method splits the raw_student_data into card lines similar to Format(), but the splitter is "," instead of "$".<br /><br />
The convenient part of storing the data as strings is not only is it relatively easy to read, but it also acts as a two-dimensional array since strings are essentially character arrays.<br /><br />
The first bubbles to be read are the **WID** digits. Since the bubble that is filled is represented as an F or an E, we use the index of this character to find the proper digit. The issue with reading these digits in is that the digits are in reverse order due to the [orientation of the Scantron card](https://github.com/prometheus1994/scantron-dev/wiki/Raw-Scantron-Data-Explanation). So to keep the code legible and clean we reverse the order of these bubbles and take the darkest one with the Max() function (since A-F are read as higher ascii numbers than 0-9).<br /><br />
The next bubble that is read is the **grant permission** bubble. We simply check if the bubble is at least a 7 darkness. More info is on this page under **Characters**: https://github.com/prometheus1994/scantron-dev/wiki/Raw-Scantron-Data-Explanation<br /><br />
The **test version** and **sheet number** bubbles are determined by which of the available bubbles is the darkest by casting the darkness character to an ascii digit. The are selected simply from their coordinates, which follow the [orientation of the Scantron card](https://github.com/prometheus1994/scantron-dev/wiki/Raw-Scantron-Data-Explanation).<br /><br />
The **answer** bubbles are added to the answers array by adding any column A bubbles in order from questions 1-50 into the 0 index of answers[], then adding any column B bubbles in order from questions 1-50 to the 1 index of answers[], etc. The for loops are difficult to follow because the indexing of the card is strange due to its orientation and the way it is read in from the Scantron machine. By knowing the order in which they are read, it should be more legible. There is a conditional in this loop because the first five questions are in lines that only have 5 characters in them rather than 15.<br /><br />

### GetDarkestBubble()
This method takes in 3 or 5 ascii digits, and returns the number 1-5 based on which one is the highest. If no bubble is clearly the highest number, a 0 is returned.

### ToSingleAnswerString()
This method formats all of the Student info to be written to the [output data file](https://github.com/prometheus1994/scantron-dev/wiki/Output-Data-File-Format). This is the single answer version.

### ToMultipleAnswerString()
This method formats all of the Student info to be written to the [output data file](https://github.com/prometheus1994/scantron-dev/wiki/Output-Data-File-Format). This is the multiple answer version.