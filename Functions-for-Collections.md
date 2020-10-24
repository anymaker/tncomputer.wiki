# Functions for Collections

These functions take a collection as a parameter and perform some calculations by it.

<table>
<tr><td>[[Count|Functions-that-Return-Static-Values#count]]Count</td><td>Calc count not null values in path</td></tr>
<tr><td>Max</td><td>Detect max value</td></tr>
<tr><td>Min</td><td>Detect minimal value</td></tr>
</table>

## <a name="count"></a>Count
Calc count not null values in a path or collection.

#### Incoming parameters
 `collection` path or collection where required to count the number of rows
#### Output
 Count of rows, type : `int`
#### Examples
```
count(null)    ->  0       
count(2)       ->  1
count((1,1,1)) ->  3
```

```java
List<String> list = new ArrayList<>();
list.add("one");
list.add("two");
list.add(null);
list.add("three");

int cnt = (int) engine.calc("count(.)", list);
assertEquals(3, cnt);
```



