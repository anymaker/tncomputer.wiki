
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

## <a name="add">Add DateTime Component
Adds or subtracts values for date components.
### Syntax
```
addSeconds(date, seconds)
addMinutes(date, minutes)
addHours(date, hours)
addDays(date, days)
addWeeks(date, weeks)
addMonths(date, months)
addYears(date, years)
```
#### Incoming parameters
`date` The date from which the component will be increased or decreased. \
`seconds`, `minutes`, `hours`, `days`, `weeks`, `months`, `years` Quantity by how much to change the date component
#### Output
 New date, type : `Date`
#### Examples
```java
public class Test {
  @org.junit.Test
  public void testPlus() {
    ObjCalcEngine engine = new ObjCalcEngine();
    DateFormat df  = new SimpleDateFormat("yyyy.MM.dd-HH:mm:ss");

    //Seconds
    Date date = engine.calc("   addSeconds(todate('2018.01.01', 'yyyy.MM.dd'), 5)   ", Date.class);
    assertEquals("2018.01.01-00:00:05", df.format(date));

    date = engine.calc("   addSeconds(todate('2018.01.01', 'yyyy.MM.dd'), -5)   ", Date.class);
    assertEquals("2017.12.31-23:59:55", df.format(date));

    //Minutes
    date = engine.calc("   addMinutes(todate('2018.01.01', 'yyyy.MM.dd'), 5)   ", Date.class);
    assertEquals("2018.01.01-00:05:00", df.format(date));

    date = engine.calc("   addMinutes(todate('2018.01.01', 'yyyy.MM.dd'), -5)   ", Date.class);
    assertEquals("2017.12.31-23:55:00", df.format(date));

    //Hours
    date = engine.calc("   addHours(todate('2018.01.01', 'yyyy.MM.dd'), 5)   ", Date.class);
    assertEquals("2018.01.01-05:00:00", df.format(date));

    date = engine.calc("   addHours(todate('2018.01.01', 'yyyy.MM.dd'), -5)   ", Date.class);
    assertEquals("2017.12.31-19:00:00", df.format(date));

    //Days
    date = engine.calc("   addDays(todate('2018.01.01', 'yyyy.MM.dd'), 5)   ", Date.class);
    assertEquals("2018.01.06-00:00:00", df.format(date));

    date = engine.calc("   adddays(todate('2018.01.01', 'yyyy.MM.dd'), -5)   ", Date.class);
    assertEquals("2017.12.27-00:00:00", df.format(date));

    //Weeks
    date = engine.calc("   addWeeks(todate('2018.01.01', 'yyyy.MM.dd'), 5)   ", Date.class);
    assertEquals("2018.02.05-00:00:00", df.format(date));

    date = engine.calc("   addWeeks(todate('2018.01.01', 'yyyy.MM.dd'), -5)   ", Date.class);
    assertEquals("2017.11.27-00:00:00", df.format(date));

    //Months
    date = engine.calc("   addmonths(todate('2018.01.01', 'yyyy.MM.dd'), 5)   ", Date.class);
    assertEquals("2018.06.01-00:00:00", df.format(date));

    date = engine.calc("   addmonths(todate('2018.01.01', 'yyyy.MM.dd'), -5)   ", Date.class);
    assertEquals("2017.08.01-00:00:00", df.format(date));

    //Years
    date = engine.calc("   addYears(todate('2018.01.01', 'yyyy.MM.dd'), 5)   ", Date.class);
    assertEquals("2023.01.01-00:00:00", df.format(date));

    date = engine.calc("   addYears(todate('2018.01.01', 'yyyy.MM.dd'), -5)   ", Date.class);
    assertEquals("2013.01.01-00:00:00", df.format(date));
  }
}
```

## <a name="datetostr"></a>DateToStr and ToDate
Convert date to string with format and back
### Syntax
```
dateToStr(date, format)
todate(string, format)
```
#### Incoming parameters
`date` Date value. By default, the value can be of the type `java.util.Date`, `java.time.LocalDateTime` or `java.time.LocalDate`. \
`string` String with date. \
`format` The Output format string with date.
##### Supported Format Patterns
Here is the full list of supported date and time format characters from the [Javadocs](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html).
<table>
 <thead>
  <tr> <th>Letter</th> <th>Date or Time Component</th> <th>Presentation</th> <th>Examples</th> </tr>
 </thead>
 <tbody>
  <tr> <td><code>G</code></td> <td>Era designator</td> <td>Text</td> <td><code>AD</code></td> </tr>
  <tr> <td><code>y</code></td> <td>Year</td> <td>Year</td> <td><code>1996</code>;&nbsp;<code>96</code></td> </tr>
  <tr> <td><code>Y</code></td> <td>Week year</td> <td>Year</td> <td><code>2009</code>;&nbsp;<code>09</code></td> </tr>
  <tr> <td><code>M</code></td> <td>Month in year (context sensitive)</td> <td>Month</td> <td><code>July</code>;&nbsp;<code>Jul</code>;&nbsp;<code>07</code></td> </tr>
  <tr> <td><code>L</code></td> <td>Month in year (standalone form)</td> <td>Month</td> <td><code>July</code>;&nbsp;<code>Jul</code>;&nbsp;<code>07</code></td> </tr>
  <tr> <td><code>w</code></td> <td>Week in year</td> <td>Number</td> <td><code>27</code></td> </tr>
  <tr> <td><code>W</code></td> <td>Week in month</td> <td>Number</td> <td><code>2</code></td> </tr>
  <tr> <td><code>D</code></td> <td>Day in year</td> <td>Number</td> <td><code>189</code></td> </tr>
  <tr> <td><code>d</code></td> <td>Day in month</td> <td>Number</td> <td><code>10</code></td> </tr>
  <tr> <td><code>F</code></td> <td>Day of week in month</td> <td>Number</td> <td><code>2</code></td> </tr>
  <tr> <td><code>E</code></td> <td>Day name in week</td> <td>Text</td> <td><code>Tuesday</code>;&nbsp;<code>Tue</code></td> </tr>
  <tr> <td><code>u</code></td> <td>Day number of week (1 = Monday, …, 7 = Sunday)</td> <td>Number</td> <td><code>1</code></td> </tr>
  <tr> <td><code>a</code></td> <td>Am/pm marker</td> <td>Text</td> <td><code>PM</code></td> </tr>
  <tr> <td><code>H</code></td> <td>Hour in day (0-23)</td> <td>Number</td> <td><code>0</code></td> </tr>
  <tr> <td><code>k</code></td> <td>Hour in day (1-24)</td> <td>Number</td> <td><code>24</code></td> </tr>
  <tr> <td><code>K</code></td> <td>Hour in am/pm (0-11)</td> <td>Number</td> <td><code>0</code></td> </tr>
  <tr> <td><code>h</code></td> <td>Hour in am/pm (1-12)</td> <td>Number</td> <td><code>12</code></td> </tr>
  <tr> <td><code>m</code></td> <td>Minute in hour</td> <td>Number</td> <td><code>30</code></td> </tr>
  <tr> <td><code>s</code></td> <td>Second in minute</td> <td>Number</td> <td><code>55</code></td> </tr>
  <tr> <td><code>S</code></td> <td>Millisecond</td> <td>Number</td> <td><code>978</code></td> </tr>
  <tr> <td><code>z</code></td> <td>Time zone</td> <td>General time zone</td> <td><code>Pacific Standard time</code>;&nbsp;<code>PST</code>;&nbsp;<code>GMT-08:00</code> </td> </tr>
  <tr> <td><code>Z</code></td> <td>Time zone</td> <td>RFC 822 time zone</td>  <td><code>-0800</code></td>
  <tr> <td><code>X</code></td> <td>Time zone</td> <td>ISO 8601 time zone</td>  <td><code>-08</code>;&nbsp;<code>-0800</code>;&nbsp;<code>-08:00</code></td> </tr>
 </tbody>
</table>

#### Output
 Value with type `String` for `dateToStr` \
 Value with type `java.util.Date` for `toDate`
#### Examples
```java
ObjCalcEngine engine = new ObjCalcEngine();
String etalon = "2018.11.23-15:43:38";

DateFormat df  = new SimpleDateFormat("yyyy.MM.dd-HH:mm:ss");
Date date = df.parse(etalon);

//toString Date
String result1 = engine.calc("dateToStr(., 'yyyy.MM.dd-HH:mm:ss')", date, String.class);
assertEquals(etalon, result1);

//toString LocalDateTime
LocalDateTime ldt = LocalDateTime.parse(etalon, DateTimeFormatter.ofPattern("yyyy.MM.dd-HH:mm:ss"));
String result2 = engine.calc("dateToStr(., 'yyyy.MM.dd-HH:mm:ss')", ldt, String.class);
assertEquals(etalon, result2);

//toString LocalDate
LocalDate ldate = LocalDate.parse(etalon, DateTimeFormatter.ofPattern("yyyy.MM.dd-HH:mm:ss"));
String result3 = engine.calc("dateToStr(., 'yyyy.MM.dd-HH:mm:ss')", ldate, String.class);
assertEquals("2018.11.23-00:00:00", result3);

//toDate
Date result = engine.calc("todate('2018.11.23-15:43:38', 'yyyy.MM.dd-HH:mm:ss')", Date.class);
Date sample = df.parse("2018.11.23-15:43:38");
assertEquals(sample, result);
```



## <a name="lastday"></a>LastDayInMonth and LastDayInYear 
Returns the last day of the month or year, respectively.

#### Incoming parameters
 `date` Current date to calculate last day
#### Output
 Last day of the month or year, type : `java.util.Date`
#### Examples
```java
ObjCalcEngine engine = new ObjCalcEngine();
DateFormat df = new SimpleDateFormat("yyyy.MM.dd-HH:mm:ss");

//lastDayInMonth
 Date date = engine.calc("   lastDayInMonth(todate('2018.02.01', 'yyyy.MM.dd'))   ", Date.class);
assertEquals("2018.02.28-00:00:00", df.format(date));

date = engine.calc("   lastDayInMonth(todate('2018.02.01-10:35:17', 'yyyy.MM.dd-HH:mm:ss'))   ", Date.class);
assertEquals("2018.02.28-10:35:17", df.format(date));

//lastDayInYear
date = engine.calc("   lastDayInYear(todate('2018.02.01', 'yyyy.MM.dd'))   ", Date.class);
assertEquals("2018.12.31-00:00:00", df.format(date));

date = engine.calc("   lastDayInYear(todate('2018.02.01-10:35:17', 'yyyy.MM.dd-HH:mm:ss'))   ", Date.class);
assertEquals("2018.12.31-10:35:17", df.format(date));
```



## <a name="systime"></a>SysDate and SysTime
Returns the current date or the current datetime.

#### Incoming parameters
 No parameters
#### Output
 The current date or the current datetime, type : `java.util.Date`
#### Examples
```java
ObjCalcEngine engine = new ObjCalcEngine();
System.out.println(engine.calc("   sysDate   "));
System.out.println(engine.calc("   sysTime   "));
``` 
Output
```
2020-10-25
Sun Oct 25 17:23:19 MSK 2020
```
 
 
 
 
## <a name="totimezone"></a>ToTimeZone
Converts a date to a different time zone
#### Incoming parameters
`time` DateTime in any type java.util.Date or java.time.* \
`zone` Offset to the time zone in any format recognized by java.time.ZoneOffset 
#### Output
DateTime converted to new timezone. As default in java.time.OffsetDateTime
#### Examples
```java
    String result = engine.calc(
      "dateToStr(toTimeZone(toDate('2020.03.23 12:54:16+03:00', 'yyyy.MM.dd HH:mm:ssXXX'), " +
        "                          '+05'" +
        "                         ), " +
        "               'yyyy.MM.dd HH:mm:ssXXX'" +
        "              )", String.class);
    assertEquals("2020.03.23 14:54:16+05:00", result);
```
