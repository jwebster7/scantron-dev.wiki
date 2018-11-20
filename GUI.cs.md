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
Finds and instantiates all controls to their objects in the program. There does not appear to be an easier way to access and instantiate these objects other than just listing them all.

### InitializeInstructionText()
Set the text of all the instruction boxes in the program. Editing the text field in the Windows Form designer would not be reasonable with the amount of text needed.

### Ready()
