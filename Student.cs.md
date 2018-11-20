This class hold a student's exam information, including all of the cards that belong to them.

## Fields

### wid
A string holding the student's WID.

### test_version
An int holding the student's test version

### cards
A list of cards containing cards with the student's WID on them.

### response
A list of Questions holding the student's responses, totaled from all of their cards.

## Properties

### WID
Gets the WID field.<br />
Any modifications are done on the individual cards.

### TestVersion
Gets the test_version field.<br />
Any modifications are done on the individual cards.

### Cards
Gets the cards field.

### Response
Gets the response field.

## Methods

### Student()
Constructor for this class.<br />
Takes in a card, sets the student to its WID and test version, and adds the card to the cards field.

### CreateResponse()
Uses the list of cards to creates the response field.<br />
Sorts the cards and adds them in order to response.

### Score()
Calculates the student's score from the response field.<br />
Uses the points property of [Question](https://github.com/prometheus1994/scantron-dev/wiki/Question.cs).

### ToString()
Overwrites ToString() to give a string in a format for use in the gradebook .csv file format.