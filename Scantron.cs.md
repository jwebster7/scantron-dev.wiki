<p>This class mostly handles the button events on the GUI. We added all buttons and components to the window through the toolbox menu in Visual Studio, so any code modifications of Scantron.Designer.cs and Scantron.resx were done automatically.</p>


<h2> Fields</h2>

<h3> cards</h3>

<p>This list of strings is made by dividing the raw_scantron_output string at each of the "$" characters. In the Scantron machine's settings, the "$" denotes the end of a card's data. We used a list because it is more mutable than an array with its Add() and Remove() methods. It needs to be mutable because we don't know exactly how many Scantron cards will be run through.</p>

<h3> students</h3>

<p>This list holds the new Student objects that are created from the data held in the cards list. It is a list for the same reason as cards.</p>

<h3> serial_port</h3>

<p>This object is used to read in the data stream from the Scantron machine. Its documentation is here: <a href = "https://msdn.microsoft.com/en-us/library/system.io.ports.serialport(v=vs.110).aspx">https://msdn.microsoft.com/en-us/library/system.io.ports.serialport(v=vs.110).aspx</a>. The settings are nonspecific aside from the baud rate, which is the same as the previous program's baud rate.</p>

<h3> raw_scantron_output</h3>
<p>The data read in by the serial port is translated into a string and stored here. It is exactly in order that the Scantron machine sends it and it not formatted in any way. There is an example that is directly below this field's declaration so any simple testing doesn't require running a card through the machine.</p>

<h3> debug_header</h3>
<p>This is the header text that is displayed in the instruction textbox when debug mode is on.</p>

<h3> debug</h3>
<p>This boolean states whether or not debug mode is on. If debug mode is on all buttons are always available and the instruction textbox displays the Scantron data as it changes during the program.</p>


<h2> Methods</h2>

<h3> Scantron()</h3>
<p>This is the constructor for the class.<br />
InitializeComponent() is what Visual Studio uses to create the user interface.<br />
The instruction text and which buttons are active at the start of the application are set here.</p>

<h3> uxStart_Click() </h3>
<p>This is the event handler for when the start button is clicked.<br />
The students list and raw_scantron_data are initialized and the serial port is open.<br />
scantron.DataReceived activates when card data is sent from the Scantron machine. It calls DataReceived() below to read in the data.<br />
The instruction text is changed, the start button is disabled, and the stop button is enabled, and the create files button is disabled.</p>

<h3> DataReceived()</h3>
<p>This method is called when data is received from the Scantron machine.<br />
The serial port is set to be the object that data is sent from and ReadExisting() is used to move that data to raw_scantron_output.</p>

<h3> uxStop_Click()</h3>
<p>This is the event handler for when the Stop button is clicked.<br />
The serial port is closed.<br />
The instruction text is changed, the start button is disabled, the stop button is disabled, and the create file button is enabled.</p>

<h3> uxCreateFile_Click()</h3>
<p>This is the event handler for when the create file button is clicked.<br />
CreateStudents() and WriteFile() are called.<br />
The instruction text is changed, the start button is enabled, the stop button is disabled, and the create file button is disabled.</p>

<h3> CreateStudents()</h3>
<p>The raw_scantron_data is split up by "$" and stored in the cards list. The cards list is then used to make the students list.</p>

<h3> uxDebug_Click()</h3>
<p>This is the event handler for when the debug button is clicked.<br />
If debug mode is off this method changes the font size to be smaller, adds a scrollbar, enables all button, and sets debug to true.<br />
If debug mode is on this method changes the font size to be bigger, removes the scrollbar, changes buttons to their initialized enable states, and sets debug to false.</p>

<h3> WriteFile()</h3>
<p>This method writes the info from the students list using the Student ToString() method. It brings up a dialog box so that user's can navigate to where they want to save their data file instead of typing in what their USB stick's drive letter is.</p>