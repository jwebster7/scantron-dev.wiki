A class to make holding and grading responses easier.

## Fields

### answer
A string holding the answer.<br />
e.g. "ABC E", "  C  ", " B D ".

### points
Number of points assigned to this question.<br />
This hold either how many points a question is worth, or how many points a student scored on this question.

### partial_credit
Boolean determining if this question is worth partial credit.

## Properties

### Answer
Gets the answer field.

### Points
Gets the points field.

### PartialCredit
Get the partial_credit field.

## Methods

### Questions()
Constructor for this class.

### Grade()
Grades the question.<br />
This method take in another question to grade against.<br />
Points are determined based on parameter question's point and if partial credit is given.