# Functions available in ObjCalcEngine

## Functions returning static value
<table>
<tr><td>Null</td><td>return null value</td></tr>
<tr><td>Nil</td><td>Return null value such as Null. Use it when you can't save "null" in interface</td></tr>
<tr><td>True </td><td>Return boolean value 'true'</td></tr>
<tr><td>False</td><td>Return boolean value 'false'</td></tr>
</table>

## Collection functions
<table>
<tr><td>Distinct</td><td>Return true if this row is encountered for the first time</td></tr>
<tr><td>First</td><td>Return true is current row is first</td></tr>
<tr><td>Last</td><td>Return true is current row is last</td></tr>
<tr><td>MaxInRows</td><td>Detect max value in path by all rows</td></tr>
<tr><td>Max</td><td>Detect max value</td></tr>
<tr><td>Min</td><td>Detect minimal value</td></tr>
<tr><td>Count</td><td>Calc count not null values in path</td></tr>
</table>

## Functions working into collection for each row
<table>
<tr><td>RowNum</td><td>Return number of current row in collection. Starting from 0.</td></tr>
<tr><td>RowsCount</td><td>Return the number of rows in this collection</td></tr>
<tr><td>Like</td><td></td></tr>
</table>

## Auxiliary functions
<table>
<tr><td>Nvl</td><td>Return substitute if value is null</td></tr>
<tr><td>Decode</td><td>Provide switch-case-default functionality</td></tr>
<tr><td>Like</td><td>Return true if the condition specified by the regular expression is true</td></tr>
</table>

## Datetime functions
<table>
<tr><td>ToDate</td><td>Converts a string with format to java.util.Date</td></tr>
<tr><td>DateToStr</td><td>Convert java.util.Date to string with format</td></tr>
<tr><td>AddDays</td><td></td></tr>
<tr><td>AddHours</td><td></td></tr>
<tr><td>AddMinutes</td><td></td></tr>
<tr><td>AddMonths</td><td></td></tr>
<tr><td>AddSeconds</td><td></td></tr>
<tr><td>AddWeeks</td><td></td></tr>
<tr><td>AddYears</td><td></td></tr>
<tr><td>SysDate</td><td>Returns the current date without time, that is, the time will always be 00:00:00</td></tr>
<tr><td>SysTime</td><td>Returns the current datetime</td></tr>
<tr><td>LastDayInMonth</td><td></td></tr>
<tr><td>LastDayInYear</td><td></td></tr>
</table>
