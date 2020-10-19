# Functions that Return Static Values

<table>
<tr><td>[[Null|Functions-that-Return-Static-Values#null]]</td><td>Return null value</td></tr>
<tr><td>[[Nil|Functions-that-Return-Static-Values#nil]]</td><td>Return null value such as Null. Use it when you can't save "null" in interface</td></tr>
<tr><td>[[True|Functions-that-Return-Static-Values#true]]</td><td>Return boolean value 'true'</td></tr>
<tr><td>[[False|Functions-that-Return-Static-Values#false]]</td><td>Return boolean value 'false'</td></tr>
</table>

## <a name="null"></a>Null
This function returns null
```java
System.out.println(engine.calc("null"));
System.out.println(engine.calc("null") == null);
```
Output
```
null
true
```

## <a name="nil"></a>Nil
Return null value such as Null. Use it when you can't save "null" in interface.

## <a name="true">True
Return boolean value 'true'
```java
System.out.println(engine.calc("true"));
System.out.println(Boolean.TRUE.equals(engine.calc("true")));
System.out.println(Boolean.FALSE.equals(engine.calc("true")));
```
Output
```
true
true
false
```


## <a name="false">False
Return boolean value 'false'
```java
System.out.println(engine.calc("false"));
System.out.println(Boolean.TRUE.equals(engine.calc("false")));
System.out.println(Boolean.FALSE.equals(engine.calc("false")));
```
Output
```
false
false
true
```