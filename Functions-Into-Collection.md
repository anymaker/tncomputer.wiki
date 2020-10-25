This functions working into collection for each row.

<table>
<tr><td>[[Distinct | Functions-Into-Collection#distinct]]</td><td>Return true if this row is encountered for the first time</td></tr>
<tr><td>[[First    | Functions-Into-Collection#firsr]]</td><td>Return true is current row is first</td></tr>
<tr><td>[[Last     | Functions-Into-Collection#last]]</td><td>Return true is current row is last</td></tr>
<tr><td>MaxInRows</td><td>Detect max value in path by all rows</td></tr>
<tr><td>RowNum</td><td>Return number of current row in collection. Starting from 0.</td></tr>
<tr><td>RowsCount</td><td>Return the number of rows in this collection</td></tr>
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