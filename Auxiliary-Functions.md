## Auxiliary Functions

<table>
<tr><td>[[Decode    | Auxiliary-Functions#decode]]</td><td>Provide switch-case-default functionality</td></tr>
<tr><td>[[Ifnn      | Auxiliary-Functions#ifnn]]</td><td>Return value, if checked value is not null. Short synonym for function IfNotNull</td></tr>
<tr><td>[[IfNotNull | Auxiliary-Functions#ifnn]]</td><td>Return value, if checked value is not null</td></tr>
<tr><td>Length</td><td>Returns the length of the object, or -1 if not applicable</td></tr>
<tr><td>Nvl</td><td>Return substitute if value is null</td></tr>
</table>


## <a name="decode"></a>Decode
Provide switch-case-default functionality.
### Syntax
```
decode(expression, caseValue, returnValue [, caseValue, returnValue] [, default])
```
#### Incoming parameters
`expression` - The value to compare \
`caseValue` - The value that is compared against expression \
`returnValue` - The value returned, if expression is equal to caseValue \
`default` - Optional. If no matches are found, the DECODE function will return default.
#### Output
 Result value with type as `returnValue` or `default`
#### Remark
If expression is a Collection, then then comparacion will running for every values in collection and result will be a collection.
#### Examples
```java
Map<String, Object> testValues = new LinkedHashMap<>();
testValues.put("a", 1);
testValues.put("b", 2);

int res = engine.calc("   decode(.a,  1, 111,  2, 222,  3, 333,  5, 555)   ", testValues, Integer.class);
assertEquals(111, res);

int res = engine.calc("   decode(.b,  1, 111,  2, 222,  3, 333,  5, 555)   ", testValues, Integer.class);
assertEquals(222, res);

int res = engine.calc("   decode(.no,  1, 111,  2, 222, 555)   ", testValues, Integer.class);
assertEquals(555, res);

String str = engine.calc("   'aaa' + decode(null, '', ' ' + 'bbb')   ", testValues, String.class);
assertEquals("aaa", str);
```


## <a name="ifnn"></a> IfNotNull
Return value, if checked value is not null.

#### Incoming parameters
 `collection` path or collection where required to count the number of rows
### Syntax
```
ifNotNull(expressionForCheck, expressionValue)
ifnn(expressionForCheck, expressionValue)
```
#### Incoming parameters
`expressionForCheck` - The expression whose result is checked for null  \
`expressionValue` - The expression that will be the result if the `expressionForCheck` is not null \
#### Output
 Result value with type as `expressionValue`
#### Examples

```java
String str = engine.calc("   'aaa' + ifNotNull(null, ' ' + 'bbb')   ", String.class);
assertEquals("aaa", str);

String str = engine.calc("   'aaa' + ifnn('not null', ' ' + 'bbb'   ", String.class);
assertEquals("aaa bbb", str);
```
