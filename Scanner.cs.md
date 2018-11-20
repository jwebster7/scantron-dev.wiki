This class reads the data stream from the Scantron machine.

## Fields

### serial_port
[SerialPort](https://docs.microsoft.com/en-us/dotnet/api/system.io.ports.serialport?view=netframework-4.7.2) object used to actually read the data in a COM port.<br />

### raw_scantron_output
Holds the data directly read from the Scantorn machine as a string.

### raw_cards
A list of string holding the raw data split up by the [EndOfRecord](https://github.com/prometheus1994/scantron-dev/wiki/Raw-Scantron-Data-Explanation) symbol.

### gui
[GUI](https://github.com/prometheus1994/scantron-dev/wiki/GUI.cs) object.

## Properties

### Raw
Gets the raw_scantron_output field.

### RawCards
Gets the raw_cards field.

## Methods

### Scanner()
Constructor for the class.<br />
Takes a GUI object.

### Scan()
Opens the serial port and reads data.<br />
Reading isn't started by this method. The user needs to start the Scantron machine.

### DataReceived()
This gets called when serial_port detects data.<br />
ReadExisting() seems to be the most consistent method.

### Stop()
Closes the serial port and creates raw_cards.<br />
The splitter for use on raw_scantron_output is determined by the Scantron machine's configuration sheet.<br />
Avoid calling this without some error handling in place or users will be mad.