```javascript
case 'date': //a date object.  From DB it's a date object.  In meteor during process it should be a moment();

case 'datetime': //a date object.  From DB it's a date object.  In meteor during process it should be a moment();

case 'url': //a string representing a URL, in format like 'http://aaa.abc.com/aaa'

case 'sysID': //a MonDB generated ID

case 'text': //String

case 'longText': //Also a string, but in react component it should support multi-line

case 'user': //Same as 'sysID', but should always represent a user.  in react component it will generate a "UserChip" as display, or Autocomplete for in edit mode

case 'list': //always string.  in schema it should contain an array of allowedValues.  In react component it's a selectField

case 'array': //an array object of string

case 'numID': //numeric ID that represents a document sequential number generated from autoincrement mechanism

case 'currency': //Special type of float, representing a dollar amount

case 'integer': //Integer

case 'decimal': //Float

case 'status': //Special type of number, representing a status code.  Autocomplete in edit mode, "StatusChip" in view mode

case 'boolean': //Boolean


```