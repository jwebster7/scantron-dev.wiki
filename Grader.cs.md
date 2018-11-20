This class grades the students.

## Fields

### gui
A [GUI](https://github.com/prometheus1994/scantron-dev/wiki/GUI.cs) object to send information to.

### exam_name
String holding the exam name to be used in the output file.

### cards
List of Cards holding data translated from the raw data given by the Scantron machine.

### students
List of Students hold each student.

### answer_key
Dictionary where the key is the exam version and the value is the answer key a list of Questions.

### partial_wids
List of strings containing any incomplete/incorrect WIDs read by the scanner.

## Properties

### Cards
Gets the cards field.

### Students
Gets the students field.

### AnswerKey
Gets and set the answer_key field.

### PartialWIDs
Gets the partial_wids field.

## Methods

### Grader()
Constructor for this class.<br />
Takes a [GUI](https://github.com/prometheus1994/scantron-dev/wiki/GUI.cs) object.

### CreateCards()
Creates a list of cards from the list of raw cards.

### CreateStudents()
Creates a list of students from the list of cards.<br />
This method groups cards together.

### GradeStudents()
Compares each student's response to the answer key.<br />
Each response is iterated through and compared character by character.

### GradebookFile()
Converts all of the students' information into a string to be written to a .csv file.<br />
Essentially a ToString() method but named differently for clarity where it is called.

### SingleAnswerFile()
Converts all of the students' information into a string to be written to a .txt file.<br />
This version places an * where students wrote down multiple answers on a question.<br />
Essentially a ToString() method but named differently for clarity where it is called.

### MultipleAnswerFile()
Converts all of the students' information into a string to be written to a .txt file.<br />
Essentially a ToString() method but named differently for clarity where it is called.