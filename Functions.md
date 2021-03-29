# Functions Available in ObjCalcEngine

## Functions that Return Static Values
<table>
<tr><td>[[Null|Functions-that-Return-Static-Values#null]]</td><td>Return null value</td></tr>
<tr><td>[[Nil|Functions-that-Return-Static-Values#nil]]</td><td>Return null value such as Null. Use it when you can't save "null" in interface</td></tr>
<tr><td>[[True|Functions-that-Return-Static-Values#true]]</td><td>Return boolean value 'true'</td></tr>
<tr><td>[[False|Functions-that-Return-Static-Values#false]]</td><td>Return boolean value 'false'</td></tr>
</table>

## Functions for Collections
<table>
<tr><td>[[Count | Functions-for-Collections#count]]</td><td>Calc count not null values in path</td></tr>
<tr><td>[[Max   | Functions-for-Collections#max]]</td><td>Detect max value</td></tr>
<tr><td>[[Min   | Functions-for-Collections#min]]</td><td>Detect minimal value</td></tr>
</table>

## Functions Working Into Collection For Each Row
<table>
<tr><td>[[Distinct | Functions-Into-Collection#distinct]]</td><td>Return true if this row is encountered for the first time</td></tr>
<tr><td>[[First    | Functions-Into-Collection#firsr]]</td><td>Return true is current row is first</td></tr>
<tr><td>[[Last     | Functions-Into-Collection#last]]</td><td>Return true is current row is last</td></tr>
<tr><td>[[MaxInRows| Functions-Into-Collection#maxinrows]]</td><td>Detect max value in path by all rows</td></tr>
<tr><td>[[RowNum   | Functions-Into-Collection#rownum]]</td><td>Return number of current row in collection. Starting from 0.</td></tr>
<tr><td>[[RowsCount| Functions-Into-Collection#rowscount]]</td><td>Return the number of rows in this collection</td></tr>
</table>

## Auxiliary Functions
<table>
<tr><td>[[Decode    | Auxiliary-Functions#decode]]</td><td>Provide switch-case-default functionality</td></tr>
<tr><td>[[Ifnn      | Auxiliary-Functions#ifnn]]</td><td>Return value, if checked value is not null. Short synonym for function IfNotNull</td></tr>
<tr><td>[[IfNotNull | Auxiliary-Functions#ifnn]]</td><td>Return value, if checked value is not null</td></tr>
<tr><td>[[Length    | Auxiliary-Functions#length]]</td><td>Returns the length of the object, or -1 if not applicable</td></tr>
<tr><td>[[Nvl       | Auxiliary-Functions#nvl]]</td><td>Return substitute if value is null</td></tr>
</table>

## Datetime Functions
<table>
<tr><td>[[AddDays    | Datetime-Functions#add]]</td><td>Adds or subtracts the specified number of days</td></tr>
<tr><td>[[AddHours   | Datetime-Functions#add]]</td><td>Adds or subtracts a specified number of hours</td></tr>
<tr><td>[[AddMinutes | Datetime-Functions#add]]</td><td>Adds or subtracts the specified number of minutes</td></tr>
<tr><td>[[AddMonths  | Datetime-Functions#add]]</td><td>Adds or subtracts a specified number of months</td></tr>
<tr><td>[[AddSeconds | Datetime-Functions#add]]</td><td>Adds or subtracts a specified number of seconds</td></tr>
<tr><td>[[AddWeeks   | Datetime-Functions#add]]</td><td>Adds or subtracts a specified number of weeks</td></tr>
<tr><td>[[AddYears   | Datetime-Functions#add]]</td><td>Adds or subtracts a specified number of years</td></tr>
<tr><td>[[DateToStr  | Datetime-Functions#datetostr]]</td><td>Convert java.util.Date to string with format</td></tr>
<tr><td>[[LastDayInMonth | Datetime-Functions#lastday]]</td><td>Returns the last day of the month</td></tr>
<tr><td>[[LastDayInYear  | Datetime-Functions#lastday]]</td><td>Returns the last day of the year</td></tr>
<tr><td>[[SysDate    | Datetime-Functions#systime]]</td><td>Returns the current date without time, that is, the time will always be 00:00:00</td></tr>
<tr><td>[[SysTime    | Datetime-Functions#systime]]</td><td>Returns the current datetime</td></tr>
<tr><td>[[ToDate     | Datetime-Functions#datetostr]]</td><td>Converts a string with format to java.util.Date</td></tr>
<tr><td>[[ToTimeZone | Datetime-Functions#totimezone]]</td><td>Converts a date to a different time zone</td></tr>
</table>

## String Functions
<table>
<tr><td>[[CharAt            | String-Functions#charat]]</td>           <td>Return one character from position. The first position has index 0</td></tr>
<tr><td>[[EndsWith          | String-Functions#endswith]]</td>         <td>Tests if string ends with the specified suffix.</td></tr>
<tr><td>[[ExtractDigits     | String-Functions#extractdigits]]</td>    <td>Retrieves all digits from a string</td></tr>
<tr><td>[[Format            | String-Functions#format]]</td>           <td>Formats a number into a string by mask</td></tr>
<tr><td>[[IndexOf           | String-Functions#indexof]]</td>          <td>Returns the index within string of the first occurrence of the specified substring.</td></tr>
<tr><td>[[IsBlank           | String-Functions#isblank]]</td>          <td>Checks if string contain only whitespace characters or null</td></tr>
<tr><td>[[IsEmpty           | String-Functions#isempty]]</td>          <td>Checks that the string contains no characters or null.</td></tr>
<tr><td>[[Like              | String-Functions#like]]</td>             <td>Returns true if the condition specified in the template is met, similar to the 'like' operation as in databases</td></tr>
<tr><td>[[LikeRegexp        | String-Functions#likeregexp]]</td>       <td>Return true if the condition specified by the regular expression is true</td></tr>
<tr><td>[[LTrim             | String-Functions#ltrim]]</td>            <td>Remove leading whitespace</td></tr>
<tr><td>[[NormalizeSpaces   | String-Functions#normalizespaces]]</td>  <td>Returned string with normalized spaces</td></tr>
<tr><td>[[PadLeft           | String-Functions#padleft]]</td>          <td>Adds characters to the left of the string until the string reaches the specified length.</td></tr>
<tr><td>[[PadRight          | String-Functions#padright]]</td>         <td>Adds characters to the right of the string until the string reaches the specified length.</td></tr>
<tr><td>[[RemoveSpaces      | String-Functions#removespaces]]</td>     <td>Remove all space characters</td></tr>
<tr><td>[[RemoveWhitespaces | String-Functions#removewhitespaces]]</td><td>Remove all whitespaces characters</td></tr>
<tr><td>[[Replace           | String-Functions#replace]]</td>          <td>Returns a string resulting from replacing all occurrences of oldString in this string with newString.</td></tr>
<tr><td>[[RTrim             | String-Functions#rtrim]]</td>            <td>Remove trailing whitespace</td></tr>
<tr><td>[[StartsWith        | String-Functions#startswith]]</td>       <td>Tests if string starts with the specified prefix.</td></tr>
<tr><td>[[Substring         | String-Functions#substring]]</td>        <td>Returns a string that is a substring of this string.</td></tr>
<tr><td>[[ToString          | String-Functions#tostring]]</td>         <td>Convert any value to String</td></tr>
<tr><td>[[Trim              | String-Functions#trim]]</td>             <td>Returns a string whose value is this string, without leading and trailing whitespace characters</td></tr>
<tr><td>[[TrimToNull        | String-Functions#trimtonull]]</td>       <td>Returns a string without leading and trailing whitespace characters or null if string is empty</td></tr>
</table>
<br>



