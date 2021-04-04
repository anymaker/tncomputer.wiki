# Functions Available in ObjCalcEngine

## Functions that Return Static Values
<table>
<tr><td>[[Null |Computing-Functions-StaticValues#null]]</td> <td>Return null value</td></tr>
<tr><td>[[Nil  |Computing-Functions-StaticValues#nil]]</td>  <td>Return null value such as Null. Use it when you can't save "null" in interface</td></tr>
<tr><td>[[True |Computing-Functions-StaticValues#true]]</td> <td>Return boolean value 'true'</td></tr>
<tr><td>[[False|Computing-Functions-StaticValues#false]]</td><td>Return boolean value 'false'</td></tr>
</table>

<table>
<tr><td>[[Count       | Computing-Functions-ForCollections#count]]</td>    <td>Calc count not null values in path</td></tr>
<tr><td>[[Max         | Computing-Functions-ForCollections#max]]</td>      <td>Detect max value</td></tr>
<tr><td>[[Min         | Computing-Functions-ForCollections#min]]</td>      <td>Detect minimal value</td></tr>
<tr><td>[[SubList     | Computing-Functions-ForCollections#sublist]]</td>  <td>Returning a subarray from an incoming array</td></tr>
<tr><td>[[TrimTo      | Computing-Functions-ForCollections#trimto]]</td>   <td>Removes all values from the array, starting from the beginning and ending with the given value</td></tr>
<tr><td>[[TrimAfter   | Computing-Functions-ForCollections#trimafter]]</td><td>Removes all values from the array from the given value `lastValue` to the end</td></tr>
</table>

## Functions Working Into Collection For Each Row
<table>
<tr><td>[[Distinct | Computing-Functions-IntoCollection#distinct]]</td> <td>Return true if this row is encountered for the first time</td></tr>
<tr><td>[[First    | Computing-Functions-IntoCollection#first]]</td>    <td>Return true is current row is first</td></tr>
<tr><td>[[Last     | Computing-Functions-IntoCollection#last]]</td>     <td>Return true is current row is last</td></tr>
<tr><td>[[MaxInRows| Computing-Functions-IntoCollection#maxinrows]]</td><td>Detect max value in path by all rows</td></tr>
<tr><td>[[RowNum   | Computing-Functions-IntoCollection#rownum]]</td>   <td>Return number of current row in collection. Starting from 0.</td></tr>
<tr><td>[[RowsCount| Computing-Functions-IntoCollection#rowscount]]</td><td>Return the number of rows in this collection</td></tr>
</table>

## Auxiliary Functions
<table>
<tr><td>[[Decode    | Computing-Functions-Strings#decode]]</td><td>Provide switch-case-default functionality</td></tr>
<tr><td>[[Ifnn      | Computing-Functions-Strings#ifnn]]</td>  <td>Return value, if checked value is not null. Short synonym for function IfNotNull</td></tr>
<tr><td>[[IfNotNull | Computing-Functions-Strings#ifnn]]</td>  <td>Return value, if checked value is not null</td></tr>
<tr><td>[[Length    | Computing-Functions-Strings#length]]</td><td>Returns the length of the object, or -1 if not applicable</td></tr>
<tr><td>[[Nvl       | Computing-Functions-Strings#nvl]]</td>   <td>Return substitute if value is null</td></tr>
</table>
<br>

## Datetime Functions
<table>
<tr><td>[[AddDays        | Computing-Functions-Datetime#add]]</td>       <td>Adds or subtracts the specified number of days</td></tr>
<tr><td>[[AddHours       | Computing-Functions-Datetime#add]]</td>       <td>Adds or subtracts a specified number of hours</td></tr>
<tr><td>[[AddMinutes     | Computing-Functions-Datetime#add]]</td>       <td>Adds or subtracts the specified number of minutes</td></tr>
<tr><td>[[AddMonths      | Computing-Functions-Datetime#add]]</td>       <td>Adds or subtracts a specified number of months</td></tr>
<tr><td>[[AddSeconds     | Computing-Functions-Datetime#add]]</td>       <td>Adds or subtracts a specified number of seconds</td></tr>
<tr><td>[[AddWeeks       | Computing-Functions-Datetime#add]]</td>       <td>Adds or subtracts a specified number of weeks</td></tr>
<tr><td>[[AddYears       | Computing-Functions-Datetime#add]]</td>       <td>Adds or subtracts a specified number of years</td></tr>
<tr><td>[[DateToStr      | Computing-Functions-Datetime#datetostr]]</td> <td>Convert java.util.Date to string with format</td></tr>
<tr><td>[[LastDayInMonth | Computing-Functions-Datetime#lastday]]</td>   <td>Returns the last day of the month</td></tr>
<tr><td>[[LastDayInYear  | Computing-Functions-Datetime#lastday]]</td>   <td>Returns the last day of the year</td></tr>
<tr><td>[[SysDate        | Computing-Functions-Datetime#systime]]</td>   <td>Returns the current date without time, that is, the time will always be 00:00:00</td></tr>
<tr><td>[[SysTime        | Computing-Functions-Datetime#systime]]</td>   <td>Returns the current datetime</td></tr>
<tr><td>[[ToDate         | Computing-Functions-Datetime#datetostr]]</td> <td>Converts a string with format to java.util.Date</td></tr>
<tr><td>[[ToTimeZone     | Computing-Functions-Datetime#totimezone]]</td><td>Converts a date to a different time zone</td></tr>
</table>

## String Functions
<table>
<tr><td>[[CharAt            | Computing-Functions-Strings#charat]]</td>           <td>Return one character from position. The first position has index 0</td></tr>
<tr><td>[[EndsWith          | Computing-Functions-Strings#endswith]]</td>         <td>Tests if string ends with the specified suffix.</td></tr>
<tr><td>[[ExtractDigits     | Computing-Functions-Strings#extractdigits]]</td>    <td>Retrieves all digits from a string</td></tr>
<tr><td>[[Format            | Computing-Functions-Strings#format]]</td>           <td>Formats a number into a string by mask</td></tr>
<tr><td>[[IndexOf           | Computing-Functions-Strings#indexof]]</td>          <td>Returns the index within string of the first occurrence of the specified substring.</td></tr>
<tr><td>[[IsBlank           | Computing-Functions-Strings#isblank]]</td>          <td>Checks if string contain only whitespace characters or null</td></tr>
<tr><td>[[IsEmpty           | Computing-Functions-Strings#isempty]]</td>          <td>Checks that the string contains no characters or null.</td></tr>
<tr><td>[[Like              | Computing-Functions-Strings#like]]</td>             <td>Returns true if the condition specified in the template is met, similar to the 'like' operation as in databases</td></tr>
<tr><td>[[LikeRegexp        | Computing-Functions-Strings#likeregexp]]</td>       <td>Return true if the condition specified by the regular expression is true</td></tr>
<tr><td>[[LTrim             | Computing-Functions-Strings#ltrim]]</td>            <td>Remove leading whitespace</td></tr>
<tr><td>[[NormalizeSpaces   | Computing-Functions-Strings#normalizespaces]]</td>  <td>Returned string with normalized spaces</td></tr>
<tr><td>[[PadLeft           | Computing-Functions-Strings#padleft]]</td>          <td>Adds characters to the left of the string until the string reaches the specified length.</td></tr>
<tr><td>[[PadRight          | Computing-Functions-Strings#padright]]</td>         <td>Adds characters to the right of the string until the string reaches the specified length.</td></tr>
<tr><td>[[RemoveSpaces      | Computing-Functions-Strings#removespaces]]</td>     <td>Remove all space characters</td></tr>
<tr><td>[[RemoveWhitespaces | Computing-Functions-Strings#removewhitespaces]]</td><td>Remove all whitespaces characters</td></tr>
<tr><td>[[Replace           | Computing-Functions-Strings#replace]]</td>          <td>Returns a string resulting from replacing all occurrences of oldString in this string with newString.</td></tr>
<tr><td>[[RTrim             | Computing-Functions-Strings#rtrim]]</td>            <td>Remove trailing whitespace</td></tr>
<tr><td>[[StartsWith        | Computing-Functions-Strings#startswith]]</td>       <td>Tests if string starts with the specified prefix.</td></tr>
<tr><td>[[Substring         | Computing-Functions-Strings#substring]]</td>        <td>Returns a string that is a substring of this string.</td></tr>
<tr><td>[[ToString          | Computing-Functions-Strings#tostring]]</td>         <td>Convert any value to String</td></tr>
<tr><td>[[Trim              | Computing-Functions-Strings#trim]]</td>             <td>Returns a string whose value is this string, without leading and trailing whitespace characters</td></tr>
<tr><td>[[TrimToNull        | Computing-Functions-Strings#trimtonull]]</td>       <td>Returns a string without leading and trailing whitespace characters or null if string is empty</td></tr>
</table>
<br>



