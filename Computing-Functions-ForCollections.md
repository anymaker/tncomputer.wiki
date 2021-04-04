These functions take a collection as a parameter and perform some calculations by it.

<table>
<tr><td>[[Count       | Computing-Functions-ForCollections#count]]</td>    <td>Calc count not null values in path</td></tr>
<tr><td>[[Max         | Computing-Functions-ForCollections#max]]</td>      <td>Detect max value</td></tr>
<tr><td>[[Min         | Computing-Functions-ForCollections#min]]</td>      <td>Detect minimal value</td></tr>
<tr><td>[[SubList     | Computing-Functions-ForCollections#sublist]]</td>  <td>Returning a subarray from an incoming array</td></tr>
<tr><td>[[TrimTo      | Computing-Functions-ForCollections#trimto]]</td>   <td>Removes all values from the array, starting from the beginning and ending with the given value</td></tr>
<tr><td>[[TrimAfter   | Computing-Functions-ForCollections#trimafter]]</td><td>Removes all values from the array from the given value `lastValue` to the end</td></tr>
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


## <a name="max"></a>Max
Detect max value.

#### Incoming parameters
 `collection` path or collection where required to find the max value or several values, among which you need to find the max value.
#### Output
 max value
#### Examples
```
max(null)    ->  null       
max(1)       ->  1
max(1,2)     ->  2
max((1,2))   ->  2
```

```java
LList<Integer> list = new ArrayList<>();
list.add(1);
list.add(2);
Object max = engine.calc("max(.)", list);
assertEquals(2, max);
```


## <a name="min"></a>Min
Detect minimal value

#### Incoming parameters
 `collection` path or collection where required to find the minimal value or several values, among which you need to find the max value.
#### Output
 max value
#### Examples
```
min(null)    ->  null       
min(1)       ->  1
min(1,2)     ->  1
min((2,1))   ->  1
```

```java
LList<Integer> list = new ArrayList<>();
list.add(1);
list.add(2);
Object min= engine.calc("min(.)", list);
assertEquals(1, min);
```
 <br>

## <a name="sublist"></a> SubList
Returning a subarray from an incoming array. /
Subarray, starts with `indexFrom` and ends with `indexTo`.
By default `indexFrom` and `indexTo` are included in the subarray
### Syntax
```
subList(collection, indexFrom, indexTo)
subList(collection, indexFrom, indexTo, includeFirstValue)
subList(collection, indexFrom, indexTo, includeFirstValue, includeLastValue)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th>   <th>Type</th>   <th>Require</th><th>Description</th>                                                                <th>Default Value</th></tr>
<tr><td>collection</td>       <td>List</td>   <td>Yes</td>    <td>Incoming collection</td>                                                        <td></td>             </tr>
<tr><td>indexFrom</td>        <td>int</td>    <td>Yes</td>    <td>The starting index in array which the subarray will be taken.<br>
                                                                  If it less than zero, then it will be counted from the end of the array.</td>   <td></td>             </tr>
<tr><td>indexTo</td>          <td>String</td> <td>Yes</td>    <td>The ending index in the array from which the subarray will be taken.<br>
                                                                  If it is less than zero, then it will be counted from the end of the array.</td><td></td>             </tr>
<tr><td>includeFirstValue</td><td>boolean</td><td>No</td>     <td>Include first value to subarray</td>                                            <td>true</td>         </tr>
<tr><td>includeLastValue</td> <td>boolean</td><td>No</td>     <td>Include last value to subarray</td>                                             <td>true</td>         </tr>
</table>

#### Output
Type: java.util.List \
Subarray.
### Examples
```java
assertEquals("[2, 3, 4]",       engine.calc(new Formula("subList( (1,2,3,4,5), 1,    3   )")).toString());
assertEquals("[1, 2, 3, 4, 5]", engine.calc(new Formula("subList( (1,2,3,4,5), 0,    4   )")).toString());
assertEquals("[5]",             engine.calc(new Formula("subList( (1,2,3,4,5), 100,  4   )")).toString());
assertEquals("[2, 3, 4, 5]",    engine.calc(new Formula("subList( (1,2,3,4,5), -3,   4   )")).toString());
assertEquals("[1, 2, 3, 4, 5]", engine.calc(new Formula("subList( (1,2,3,4,5), -100, 4   )")).toString());
assertEquals("[2, 3, 4, 5]",    engine.calc(new Formula("subList( (1,2,3,4,5), 1,    40  )")).toString());
assertEquals("[1, 2]",          engine.calc(new Formula("subList( (1,2,3,4,5), 1,    0   )")).toString());
assertEquals("[2, 3, 4]",       engine.calc(new Formula("subList( (1,2,3,4,5), 1,    -1  )")).toString());
assertEquals("[1, 2]",          engine.calc(new Formula("subList( (1,2,3,4,5), 1,    -100)")).toString());
assertEquals("[]", engine.calc(new Formula("subList( null,        1,   3  )")).toString());
assertEquals("[]", engine.calc(new Formula("subList( toList(),    1,   3  )")).toString());
assertEquals("[]", engine.calc(new Formula("subList( (1,2,3,4,5), 100, 100)")).toString());
```
<br>




## <a name="trimto"></a> TrimTo
Removes all values from the array, starting from the beginning and ending with the given value `firstValue`. /
The optional `leaveFirstValue` parameter allows you to leave the specified value `firstValue` in the array. 
By default, it is `true`.
### Syntax
```
trimTo(collection, firstValue)
trimTo(collection, firstValue, leaveFirstValue)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th>  <th>Type</th>   <th>Require</th><th>Description</th>                           <th>Default Value</th></tr>
<tr><td>collection</td>      <td>List</td>   <td>Yes</td>    <td>Incoming collection</td>                   <td></td>             </tr>
<tr><td>firstValue</td>      <td>Object</td> <td>Yes</td>    <td>Value as border to trim.</td>              <td></td>             </tr>
<tr><td>leaveFirstValue</td><td>boolean</td><td>No</td>     <td>Leave the specified value in the array</td><td>true</td>         </tr>
</table>

#### Output
Type: java.util.List \
Trimmed array.
### Examples
```java
assertEquals("[3, 4, 5]",       engine.calc(new Formula("trimTo( (1,2,3,4,5), 3       )")).toString());
assertEquals("[4, 5]",          engine.calc(new Formula("trimTo( (1,2,3,4,5), 3, false)")).toString());

assertEquals("[]",              engine.calc(new Formula("trimTo( (1,2,3,4,5), 6       )")).toString());
assertEquals("[1, 2, 3, 4, 5]", engine.calc(new Formula("trimTo( (1,2,3,4,5), 1       )")).toString());

assertEquals("[5]",             engine.calc(new Formula("trimTo( (1,2,3,4,5), 5       )")).toString());
assertEquals("[]",              engine.calc(new Formula("trimTo( (1,2,3,4,5), 5, false)")).toString());

assertEquals("[]",              engine.calc(new Formula("trimTo( (1,2,3,4,5), null    )")).toString());
assertEquals("[]",              engine.calc(new Formula("trimTo( null,        5       )")).toString());
```
<br>




## <a name="trimafter"></a> TrimAfter
Removes all values from the array from the given value `lastValue` to the end. \
The optional `leaveLastValue` parameter allows you to leave the specified value `lastValue` in the array. 
By default, it is `true`.
### Syntax
```
trimAfter(collection, lastValue)
trimAfter(collection, lastValue, leaveLastValue)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>   <th>Require</th><th>Description</th>                           <th>Default Value</th></tr>
<tr><td>collection</td>    <td>List</td>   <td>Yes</td>    <td>Incoming collection</td>                   <td></td>             </tr>
<tr><td>lastValue</td>     <td>Object</td> <td>Yes</td>    <td>Value as border to trim.</td>              <td></td>             </tr>
<tr><td>leaveLastValue</td><td>boolean</td><td>No</td>     <td>Leave the specified value in the array</td><td>true</td>         </tr>
</table>

#### Output
Type: java.util.List \
Trimmed array.
### Examples
```java
assertEquals("[1, 2, 3]",       engine.calc(new Formula("trimAfter( (1,2,3,4,5), 3       )")).toString());
assertEquals("[1, 2]",          engine.calc(new Formula("trimAfter( (1,2,3,4,5), 3, false)")).toString());

assertEquals("[]",              engine.calc(new Formula("trimAfter( (1,2,3,4,5), 6       )")).toString());
assertEquals("[]",              engine.calc(new Formula("trimAfter( (1,2,3,4,5), 6, false)")).toString());

assertEquals("[1]",             engine.calc(new Formula("trimAfter( (1,2,3,4,5), 1       )")).toString());
assertEquals("[]",              engine.calc(new Formula("trimAfter( (1,2,3,4,5), 1, false)")).toString());

assertEquals("[1, 2, 3, 4, 5]", engine.calc(new Formula("trimAfter( (1,2,3,4,5), 5       )")).toString());
assertEquals("[1, 2, 3, 4]",    engine.calc(new Formula("trimAfter( (1,2,3,4,5), 5, false)")).toString());

assertEquals("[]",              engine.calc(new Formula("trimAfter( (1,2,3,4,5), null    )")).toString());
assertEquals("[]",              engine.calc(new Formula("trimAfter( null,        5       )")).toString());
```
<br>