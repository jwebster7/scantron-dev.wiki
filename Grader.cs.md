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