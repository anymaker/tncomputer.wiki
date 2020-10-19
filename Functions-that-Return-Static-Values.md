# Functions that Return Static Values

<table>
<tr><td>[[Null|Functions-that-Return-Static-Values#vnull]]</td><td>Return null value</td></tr>
<tr><td>[[Nil|#Nil]]</td><td>Return null value such as Null. Use it when you can't save "null" in interface</td></tr>
<tr><td>True </td><td>Return boolean value 'true'</td></tr>
<tr><td>False</td><td>Return boolean value 'false'</td></tr>
</table>

## <a name="vnull"></a>Null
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

## Nil
Return null value such as Null. Use it when you can't save "null" in interface.

## True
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


## False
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