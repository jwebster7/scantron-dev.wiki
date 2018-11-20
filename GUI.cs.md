The GUI is updated programmatically when displaying information to the user. All control modifications are done here.

## Fields

### grader
[Grader](https://github.com/prometheus1994/scantron-dev/wiki/Grader.cs) object.

### Controls
The list of Windows Forms controls that are modified by this class.

### raw_cards
A list of strings, each of which is raw data from the Scantron machine.

### number_of_versions
The number of exam versions as specific by the user through uxNumberOfVersionsNumericUpDown.

### number_of_questions
The number of exam questions as specific by the user through uxNumberOfQuestionsNumericUpDown.

### scanner
[Scanner](https://github.com/prometheus1994/scantron-dev/wiki/Scanner.cs) object.

## Properties


## Methods

### GUI()
Constructor for the class.<br />
Takes in a [Scantron](https://github.com/prometheus1994/scantron-dev/wiki/Scantron.cs) object, which is a Windows Controls Form in order to gain access to its controls.<br />
The Scanner and Grader are instantiated with itself since they require a GUI object.<br />
The two initialization methods set up the controls and instructions.

### DisplayMessage()
Takes a string and displays it with a MessageBox. This method exists so any classes that have a GUI object can create MessagesBoxes.

### InitializeControls()
Finds and instantiates all controls to their objects in the program.<br />
There does not appear to be an easier way to access and instantiate these objects other than just listing them all.

### InitializeInstructionText()
Set the text of all the instruction boxes in the program.<br />
Editing the text field in the Windows Form designer would not be reasonable with the amount of text needed.

### Reset()
Resets all applicable fields and objects in the program.<br />
This is a list of things that need to be changed back to empty, 0, 1, etc.<br />
Anything new that should be reset when the user is done can be appended here.

### StartContinue()
If the user is grading in the program, this method switches to the Answer Key tab.<br />
Otherwise, it switches to the Scan tab.

### InstantiateAnswerKeyForm()
Takes the answer key form TabControl and instantiates it to hold up to 3 versions and 250 questions per version.<br />
The controls are created and set to invisible because creating new controls eventually reaches the limit of about 10000 controls that Windows Forms are able to handle.

### UpdateNumberOfVersions()
Updates the number of versions the exam has based on the versions NumericUpDown.

### UpdateNumberOfQuestions()
Updates the number of questions the exam has based on the questions NumericUpDown.

### UpdateAllQuestionPoints()
Changes the value in each of the points NumericUpDowns in the answer key form.

### UpdateAllPartialCredit()
Checks or unchecks all of the partial credit checkboxes in the answer key form.

### UpdateAnswerKey()
Updates the answer key form to show the specified number of question panels and version tabs.

### UseScantronCard()
Readies the [scanner](https://github.com/prometheus1994/scantron-dev/wiki/Scanner.cs) to receive data from the Scantron machine.

### DoneScanning()
Closes the serial port and converts the raw cards to the checkboxes in the answer key form.

### CreateAnswerKey()
Creates the answer key from the answer key form.

### AnswerKeyContinue()
Switches to the Scan tab.

### Ready()
Readies the [scanner](https://github.com/prometheus1994/scantron-dev/wiki/Scanner.cs) to receive data from the Scantron machine, but requires the user to make an answer key first.

### Done()
Closes the serial port, gets the raw cards from the [scanner](https://github.com/prometheus1994/scantron-dev/wiki/Scanner.cs), and updates the cards list shown to the user.

### SaveChanges()
Saves the changes the user has made in the uxCardListTextBox.<br />
The user can't save changes if there are no cards.<br />
The user is not allowed to delete the non-number text in the textbox.

### UpdateCardList()
Takes the text in uxCardListTextBox and updates the cards list in the [grader](https://github.com/prometheus1994/scantron-dev/wiki/Grader.cs).

### ScanContinue()
If the user is grading in the program, this method switches to the Grade tab.<br />
Otherwise, it switches to the Create File tab.

### TestData()
Populates raw_cards with test data and updates the card list display.

### GradeStudents()
Tells the [grader](https://github.com/prometheus1994/scantron-dev/wiki/Grader.cs) to grade the students.<br />
Adds the students to the student display.

### InstantiateStudentDisplay()
Creates the controls in the student display and sets the to invisible.<br />

### DispayStudent()
Uses the student display for the selected student.<br />
This method makes controls in the student display visible according to the selected student.

### SelectStudents()
Changes which student is displayed based on student selector.

### PreviousStudent()
Iterates the student selector backwards.

### NextStudent()
Iterates the student selector forwards.

### GradeContinue()
Switches to the Create File tab.

### WriteFile()
Writes a file based on the output selected by the user.<br />
The gradebook method creates a .csv file that is [uploaded directly to the Canvas gradebook](https://community.canvaslms.com/docs/DOC-12786-415255013).<br />
The single and multiple answer methods create .txt files for use with the [Scantron tool](https://k-state.instructure.com/courses/40000).

### Finish()
Method for the Finish button at the end.<br />
Switches to the Start tab and uses Reset().