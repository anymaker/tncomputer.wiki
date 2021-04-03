This functions working into collection for each row.

<table>
<tr><td>[[Distinct | Computing-Functions-IntoCollection#distinct]]</td> <td>Return true if this row is encountered for the first time</td></tr>
<tr><td>[[First    | Computing-Functions-IntoCollection#firsr]]</td>    <td>Return true is current row is first</td></tr>
<tr><td>[[Last     | Computing-Functions-IntoCollection#last]]</td>     <td>Return true is current row is last</td></tr>
<tr><td>[[MaxInRows| Computing-Functions-IntoCollection#maxinrows]]</td><td>Detect max value in path by all rows</td></tr>
<tr><td>[[RowNum   | Computing-Functions-IntoCollection#rownum]]</td>   <td>Return number of current row in collection. Starting from 0.</td></tr>
<tr><td>[[RowsCount| Computing-Functions-IntoCollection#rowscount]]</td><td>Return the number of rows in this collection</td></tr>
</table>

## <a name="distinct"></a>Distinct
Return true if this row is encountered for the first time.

#### Incoming parameters
 no parameters
#### Output
 if this row is first, type : `boolean`
#### Examples
```java
List<String> list = new ArrayList<>();
list.add("one");
list.add("one");
list.add(null);
list.add("two");
list.add("two");
list.add("three");

List result = engine.calc("  .(distinct)  ", list, List.class);
assertEquals(4, result.size());
assertEquals("[one, null, two, three]", result.toString());
```


## <a name="first"></a>First
Return true is current row is first.

#### Incoming parameters
 no parameters
#### Output
 row is first, type : `boolean`
#### Examples
```java
List<String> list = new ArrayList<>();
list.add("one");
list.add(null);
list.add("two");
list.add("three");

String result = engine.calc(".(first)", list, String.class);
assertEquals("one", result);));
```



## <a name="last"></a>Last
Return true is current row is last.

#### Incoming parameters
 no parameters
#### Output
 row is last, type : `boolean`
#### Examples
```java
List<String> list = new ArrayList<>();
list.add("one");
list.add(null);
list.add("two");
list.add("three");

String result = engine.calc(".(last)", list, String.class);
assertEquals("three", result);
```



## <a name="maxinrows"></a>MaxInRows
Determine the max value in the path across all rows. \
Unlike the similar function "max", this function looks for the largest value in all rows processed by the filter.

#### Incoming parameters
 `path` path to find value
#### Output
 Maximum value, type : `Object`
#### Examples
```java
List<Object> list = new ArrayList<>();

Map<String, Object> map = new HashMap<>();
map.put("name", "AAA");
map.put("value", 1);
list.add(map);

map = new HashMap<>();
map.put("name", "BBB");
map.put("value", 2);
list.add(map);

map = new HashMap<>();
map.put("name", "CCC");
map.put("value", 5);
list.add(map);

map = new HashMap<>();
map.put("name", "DDD");
map.put("value", 3);
list.add(map);

String result = engine.calc("   .(.value = maxInRows(.value)).name   ", list, String.class);
assertEquals("CCC", result);
```




## <a name="rownum"></a>RowNum
Return number of current row in collection. Starting from 0.

#### Incoming parameters
 no parameters
#### Output
 row number, type : `int`
#### Examples
```java
List<String> list = new ArrayList<>();
list.add("one");
list.add(null);
list.add("two");
list.add("three");

String result = engine.calc("   .(rownum = 3)   ", list, String.class);
assertEquals("three", result);
```



## <a name="rowscount"></a>RowsCount
Return the number of rows in this collection

#### Incoming parameters
 no parameters
#### Output
 rows count, type : `int`
#### Examples
```java
List<String> list = new ArrayList<>();
list.add("one");
list.add(null);
list.add("two");
list.add("three");

String result = engine.calc("   .(rownum = rowscount-2)   ", list, String.class);
assertEquals("two", result);
```
