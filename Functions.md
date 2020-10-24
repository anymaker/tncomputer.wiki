# Functions Available in ObjCalcEngine

## Functions that Return Static Values
<table>
<tr><td>Null</td><td>return null value</td></tr>
<tr><td>Nil</td><td>Return null value such as Null. Use it when you can't save "null" in interface</td></tr>
<tr><td>True </td><td>Return boolean value 'true'</td></tr>
<tr><td>False</td><td>Return boolean value 'false'</td></tr>
</table>

## Functions for Collections
<table>
<tr><td>Count</td><td>Calc count not null values in path</td></tr>
<tr><td>Max</td><td>Detect max value</td></tr>
<tr><td>Min</td><td>Detect minimal value</td></tr>
</table>

## Functions Working Into Collection For Each Row
<table>
<tr><td>Distinct</td><td>Return true if this row is encountered for the first time</td></tr>
<tr><td>First</td><td>Return true is current row is first</td></tr>
<tr><td>Last</td><td>Return true is current row is last</td></tr>
<tr><td>MaxInRows</td><td>Detect max value in path by all rows</td></tr>
<tr><td>RowNum</td><td>Return number of current row in collection. Starting from 0.</td></tr>
<tr><td>RowsCount</td><td>Return the number of rows in this collection</td></tr>
</table>

## Auxiliary Functions
<table>
<tr><td>Nvl</td><td>Return substitute if value is null</td></tr>
<tr><td>Decode</td><td>Provide switch-case-default functionality</td></tr>
<tr><td>IfNotNull</td><td>Return value, if checked value is not null</td></tr>
<tr><td>Ifnn</td><td>Return value, if checked value is not null. Short synonym for function IfNotNull</td></tr>
<tr><td>Length</td><td>Returns the length of the object, or -1 if not applicable</td></tr>
</table>

## Datetime Functions
<table>
<tr><td>ToDate</td><td>Converts a string with format to java.util.Date</td></tr>
<tr><td>DateToStr</td><td>Convert java.util.Date to string with format</td></tr>
<tr><td>AddSeconds</td><td>Adds or subtracts a specified number of seconds</td></tr>
<tr><td>AddMinutes</td><td>Adds or subtracts the specified number of minutes</td></tr>
<tr><td>AddHours</td><td>Adds or subtracts a specified number of hours</td></tr>
<tr><td>AddDays</td><td>Adds or subtracts the specified number of days</td></tr>
<tr><td>AddWeeks</td><td>Adds or subtracts a specified number of weeks</td></tr>
<tr><td>AddMonths</td><td>Adds or subtracts a specified number of months</td></tr>
<tr><td>AddYears</td><td>Adds or subtracts a specified number of years</td></tr>
<tr><td>SysDate</td><td>Returns the current date without time, that is, the time will always be 00:00:00</td></tr>
<tr><td>SysTime</td><td>Returns the current datetime</td></tr>
<tr><td>LastDayInMonth</td><td>Returns the last day of the month</td></tr>
<tr><td>LastDayInYear</td><td>Returns the last day of the year</td></tr>
</table>

## String Functions
<table>
<tr><td>CharAt</td><td>Return one character from position. The first position has index 0</td></tr>
<tr><td>EndWith</td><td>Tests if string ends with the specified suffix.</td></tr>
<tr><td>ExtractDigits</td><td>Retrieves all digits from a string</td></tr>
<tr><td>Format</td><td>Formats a number into a string by mask</td></tr>
<tr><td>IndexOf</td><td>Returns the index within string of the first occurrence of the specified substring.</td></tr>
<tr><td>IsBlank</td><td>Checks if string contain only whitespace characters or null</td></tr>
<tr><td>IsEmpty</td><td>Checks if a string is empty ('') or null.</td></tr>
<tr><td>LTrim</td><td>Remove leading whitespace</td></tr>
<tr><td>NormalizeSpaces</td><td>Returned string with normalized spaces</td></tr>
<tr><td>PadLeft</td><td>Adds characters to the left of the string until the string reaches the specified length.</td></tr>
<tr><td>PadRight</td><td>Adds characters to the right of the string until the string reaches the specified length.</td></tr>
<tr><td>RemoveSpaces</td><td>Remove all space characters</td></tr>
<tr><td>RemoveWhitespaces</td><td>Remove all whitespaces characters</td></tr>
<tr><td>Replace</td><td>Returns a string resulting from replacing all occurrences of oldString in this string with newString.</td></tr>
<tr><td>RTrim</td><td>Remove trailing whitespace</td></tr>
<tr><td>StartsWith</td><td>Tests if string starts with the specified prefix.</td></tr>
<tr><td>Substring</td><td>Returns a string that is a substring of this string.</td></tr>
<tr><td>Trim</td><td>Returns a string whose value is this string, with any leading and trailing</td></tr>
<tr><td>TrimToNull</td><td>Returns a string without leading and trailing space or null if string is empty</td></tr>
<tr><td>Like</td><td>Return true if the condition specified by the regular expression is true</td></tr>
</table>



