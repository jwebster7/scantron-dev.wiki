This class mostly handles the button events on the GUI. We added all buttons and components to the window through the toolbox menu in Visual Studio, so any code modifications of Scantron.Designer.cs and Scantron.resx were done automatically.


## Fields

### cards
This list of strings is made by dividing the raw_scantron_output string at each of the "$" characters. In the Scantron machine's settings, the "$" denotes the end of a card's data. We used a list because it is more mutable than an array with its Add() and Remove() methods. It needs to be mutable because we don't know exactly how many Scantron cards will be run through.

### students
This list holds the new Student objects that are created from the data held in the cards list. It i a list for the same reason as cards.

### serial_port
This object is used to read in the data stream from the Scantron machine. Its documentation is here: https://msdn.microsoft.com/en-us/library/system.io.ports.serialport(v=vs.110).aspx. The settings are nonspecific aside from the baud rate, which is the same as the previous program's baud rate.

### raw_scantron_output
The data read in by the serial port is translated into a string and stored here. It is exactly in order that the Scantron machine sends it and it not formatted in any way. There is an example that is directly below this field's declaration so any simple testing doesn't require running a card through the machine.


## Methods

### Scantron()
This is the constructor for the class.<br />
InitializeComponent() is what Visual Studio uses to create the user interface.<br />
The instruction text and which buttons are active at the start of the application are set here.

### uxStart_Click()
This is the event handler for when the start button is clicked.<br />
The students list and raw_scantron_data are initialized and the serial port is open.<br />
scantron.DataReceived activates when card data is sent from the Scantron machine. It calls DataReceived() below to read in the data.<br />
The instruction text is changed, the start button is disabled, and the stop button is enabled, and the create files button is disabled. 

### DataReceived()
This method is called when data is received from the Scantron machine.<br />
The serial port is set to be the object that data is sent from and ReadExisting() is used to move that data to raw_scantron_output.

### uxStop_Click()
This is the event handler for when the Stop button is clicked.<br />
The serial port is closed.<br />
The instruction text is changed, the start button is disabled, the stop button is disabled, and the create file button is enabled.

### uxCreateFile_Click()
This is the event handler for when the create file button is clicked.<br />
CreateStudents() is called