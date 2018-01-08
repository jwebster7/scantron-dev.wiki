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