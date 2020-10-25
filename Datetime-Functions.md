
<table>
<tr><td>[[AddDays    | Datetime-Functions#add]]</td><td>Adds or subtracts the specified number of days</td></tr>
<tr><td>[[AddHours   | Datetime-Functions#add]]</td><td>Adds or subtracts a specified number of hours</td></tr>
<tr><td>[[AddMinutes | Datetime-Functions#add]]</td><td>Adds or subtracts the specified number of minutes</td></tr>
<tr><td>[[AddMonths  | Datetime-Functions#add]]</td><td>Adds or subtracts a specified number of months</td></tr>
<tr><td>[[AddSeconds | Datetime-Functions#add]]</td><td>Adds or subtracts a specified number of seconds</td></tr>
<tr><td>[[AddWeeks   | Datetime-Functions#add]]</td><td>Adds or subtracts a specified number of weeks</td></tr>
<tr><td>[[AddYears   | Datetime-Functions#add]]</td><td>Adds or subtracts a specified number of years</td></tr>
<tr><td>DateToStr</td><td>Convert java.util.Date to string with format</td></tr>
<tr><td>LastDayInMonth</td><td>Returns the last day of the month</td></tr>
<tr><td>LastDayInYear</td><td>Returns the last day of the year</td></tr>
<tr><td>SysDate</td><td>Returns the current date without time, that is, the time will always be 00:00:00</td></tr>
<tr><td>SysTime</td><td>Returns the current datetime</td></tr>
<tr><td>ToDate</td><td>Converts a string with format to java.util.Date</td></tr>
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



 
