# Functions for Collections

These functions take a collection as a parameter and perform some calculations by it.

<table>
<tr><td>[[Count | Functions-for-Collections#count]]</td><td>Calc count not null values in path</td></tr>
<tr><td>[[Max   | Functions-for-Collections#max]]</td><td>Detect max value</td></tr>
<tr><td>[[Min   | Functions-for-Collections#min]]</td><td>Detect minimal value</td></tr>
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
