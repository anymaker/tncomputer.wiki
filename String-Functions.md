
## String Functions
<table>
<tr><td>[[CharAt            | String-Functions#charat]]</td>           <td>Return one character from position. The first position has index 0</td></tr>
<tr><td>[[EndsWith          | String-Functions#endswith]]</td>         <td>Tests if string ends with the specified suffix.</td></tr>
<tr><td>[[ExtractDigits     | String-Functions#extractdigits]]</td>    <td>Retrieves all digits from a string</td></tr>
<tr><td>[[Format            | String-Functions#format]]</td>           <td>Formats a number into a string by mask</td></tr>
<tr><td>[[IndexOf           | String-Functions#indexof]]</td>          <td>Returns the index within string of the first occurrence of the specified substring.</td></tr>
<tr><td>[[IsBlank           | String-Functions#isblank]]</td>          <td>Checks if string contain only whitespace characters or null</td></tr>
<tr><td>[[IsEmpty           | String-Functions#isempty]]</td>          <td>Checks that the string contains no characters or null.</td></tr>
<tr><td>[[Like              | String-Functions#like]]</td>             <td>Returns true if the condition specified in the template is met, similar to the 'like' operation as in databases</td></tr>
<tr><td>[[LikeRegexp        | String-Functions#likeregexp]]</td>       <td>Return true if the condition specified by the regular expression is true</td></tr>
<tr><td>[[LTrim             | String-Functions#ltrim]]</td>            <td>Remove leading whitespace</td></tr>
<tr><td>[[NormalizeSpaces   | String-Functions#normalizespaces]]</td>  <td>Returned string with normalized spaces</td></tr>
<tr><td>[[PadLeft           | String-Functions#padleft]]</td>          <td>Adds characters to the left of the string until the string reaches the specified length.</td></tr>
<tr><td>[[PadRight          | String-Functions#padright]]</td>         <td>Adds characters to the right of the string until the string reaches the specified length.</td></tr>
<tr><td>[[RemoveSpaces      | String-Functions#removespaces]]</td>     <td>Remove all space characters</td></tr>
<tr><td>[[RemoveWhitespaces | String-Functions#removewhitespaces]]</td><td>Remove all whitespaces characters</td></tr>
<tr><td>Replace</td><td>Returns a string resulting from replacing all occurrences of oldString in this string with newString.</td></tr>
<tr><td>RTrim</td><td>Remove trailing whitespace</td></tr>
<tr><td>StartsWith</td><td>Tests if string starts with the specified prefix.</td></tr>
<tr><td>Substring</td><td>Returns a string that is a substring of this string.</td></tr>
<tr><td>Trim</td><td>Returns a string whose value is this string, with any leading and trailing</td></tr>
<tr><td>TrimToNull</td><td>Returns a string without leading and trailing space or null if string is empty</td></tr>
</table>

## <a name="charat"></a> CharAt
Return one character from position. The first position has index 0.
### Syntax
```
charAt(string, position)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>                                                                   <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>The incoming string from which to extract the character at the given position.</td><td></td>             </tr>
<tr><td>position</td>      <td>int</td>   <td>Yes</td>    <td>The position at which the desired character is located.</td>                       <td></td>             </tr>
</table>

#### Output
Type: java.lang.String \
The string with the desired character.
### Examples
```java
Formula formula = new Formula("charAt('abcdf', 2)");
String  str = engine.calc(formula, String.class);
assertEquals("c", str);
```




## <a name="endswith"></a> EndsWith
Tests if string ends with the specified suffix.
### Syntax
```
endsWith(string, suffix)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>            <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string to test</td><td></td>             </tr>
<tr><td>suffix</td>        <td>String</td><td>Yes</td>    <td>suffix</td>                 <td></td>             </tr>
</table>

#### Output
Type: boolean \
If the string ends with a suffix, then true, otherwise false.
### Examples
```java
Formula formula = new Formula("endsWith('abcdf', 'df')");
boolean isEndsWith = engine.calc(formula, Boolean.class);
assertTrue(isEndsWith);
```





## <a name="extractdigits"></a> ExtractDigits
Retrieves all digits from a string. \
The function does not extract the sign of a number.
### Syntax
```
extractDigits(string)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>    <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td><td>null</td>         </tr>
</table>

#### Output
Type: java.lang.String \
All digits contained in the string.
### Examples
```java
Formula formula = new Formula("extractDigits('1a2b3c-45(6)d')");
String result = engine.calc(formula, String.class);
assertEquals("123456", result);
```





## <a name="format"></a> Format
Formats a number into a string by mask. \
Example: \
&nbsp;&nbsp;number: 12345678901 \
&nbsp;&nbsp;mask:   S(XXX)XXX-XXX XX \
&nbsp;&nbsp;result: +(123)456-789 01 
### Syntax
```
format(value, mask, digitHolder, signHolder)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>             <th>Default Value</th></tr>
<tr><td>value</td>         <td>String</td><td>Yes</td>    <td>Incoming value to format</td><td></td>             </tr>
<tr><td>mask</td>          <td>String</td><td>Yes</td>    <td>Mask to format</td>          <td></td>             </tr>
<tr><td>digitHolder</td>   <td>String</td><td>No</td>     <td>Sign holder</td>             <td>'S'</td>          </tr>
<tr><td>signHolder</td>    <td>String</td><td>No</td>     <td>Digit holder</td>            <td>'X'</td>          </tr>
</table>

#### Output
Type: java.lang.String \
Formatted string.
### Examples
```java
Formula formula = new Formula("format('12345678901', 'S(XXX)XXX-XXX XX')");
String result = engine.calc(formula, String.class);
assertEquals("+(123)456-789 01", result);
```





## <a name="indexof"></a> IndexOf
Returns the index within string of the first occurrence of the specified substring.
### Syntax
```
indexOf(string, substring)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>                                    <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td>                                <td></td>             </tr>
<tr><td>substring</td>     <td>String</td><td>Yes</td>    <td>A substring to search for in an incoming string</td><td></td>             </tr>
</table>

#### Output
Type: int \
Position in the incoming string, or 0 if the substring was not found.
### Examples
```java
Formula formula = new Formula("indexOf('abcdf', 'aaa')");
int pos = engine.calc(formula, Integer.class);
assertEquals(-1, pos);

formula = new Formula("indexOf('abcdf', 'ab')");
pos = engine.calc(formula, Integer.class);
assertEquals(0, pos);

formula = new Formula("indexOf('abcdf', 'bc')");
pos = engine.calc(formula, Integer.class);
assertEquals(1, pos);
```





## <a name="isblank"></a> IsBlank
Checks if string contain only whitespace characters or null.
### Syntax
```
isBlank(string)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>    <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td><td>null</td>         </tr>
</table>

#### Output
Type: boolean \
true when string null or empty or contain white space characters.
### Examples
```java
Formula formula = new Formula("isBlank('abcdf')");
boolean isBlank = engine.calc(formula, Boolean.class);
assertFalse(isBlank);

formula = new Formula("isBlank(null)");
isBlank = engine.calc(formula, Boolean.class);
assertTrue(isBlank);

formula = new Formula("isBlank(' \t\n ')");
isBlank = engine.calc(formula, Boolean.class);
assertTrue(isBlank);
```





## <a name="isempty"></a> IsEmpty
Checks that the string contains no characters or null.
### Syntax
```
isEmpty(string)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>    <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td><td>null</td>         </tr>
</table>

#### Output
Type: boolean \
true when the string contains no characters or null.
### Examples
```java
Formula formula = new Formula("isEmpty('abcdf')");
boolean isBlank = engine.calc(formula, Boolean.class);
assertFalse(isBlank);

formula = new Formula("isEmpty(' ')");
isBlank = engine.calc(formula, Boolean.class);
assertFalse(isBlank);

formula = new Formula("isEmpty('')");
isBlank = engine.calc(formula, Boolean.class);
assertTrue(isBlank);

formula = new Formula("isEmpty(null)");
isBlank = engine.calc(formula, Boolean.class);
assertTrue(isBlank);
```





## <a name="like"></a> Like
Returns true if the condition specified in the template is met, similar to the 'like' operation as in databases.
### Syntax
```
like(string, template)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>                                              <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>The incoming string to test.</td>                             <td></td>             </tr>
<tr><td>template</td>      <td>String</td><td>Yes</td>    <td>expression, where<br>
                                                              character '_' substitute any one characters<br>
                                                              character '%' substitute more than one of any characters.</td><td></td>             </tr>
</table>

#### Output
Type: boolean \
True if the tested string matches the search expression.
### Examples
```java
assertTrue(engine.calc(new Formula("like('abcdfab', 'a%b')"), Boolean.class));
assertTrue(engine.calc(new Formula("like('abcdfabghc', 'a%b%c')"), Boolean.class));
```





## <a name="likeregexp"></a> LikeRegexp
Return true if the condition specified by the regular expression is true
### Syntax
```
likeRegexp(string, template)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>                                              <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>The incoming string to test</td>                             <td></td>             </tr>
<tr><td>template</td>      <td>String</td><td>Yes</td>    <td>regexp expression</td><td></td>             </tr>
</table>

#### Output
Type: boolean \
True if the tested string matches the search regexp expression.
### Examples
```java
assertTrue(engine.calc(new Formula("likeRegexp('abcdfab', '^a.*b$')"), Boolean.class));
assertTrue(engine.calc(new Formula("likeRegexp('abcdfabghc', '^a.*b.*c$')"), Boolean.class));
```





## <a name="ltrim"></a> LTrim
Remove leading whitespace
### Syntax
```
ltrim(string)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>    <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td><td>null</td>         </tr>
</table>

#### Output
Type: String \
String without leading whitespace.
### Examples
```java
Formula formula = new Formula("lTrim('   abcdef')");
String result = engine.calc(formula, String.class);
assertEquals("abcdef", result);

formula = new Formula("lTrim('abcdef')");
result = engine.calc(formula, String.class);
assertEquals("abcdef", result);

formula = new Formula("lTrim(null)");
result = engine.calc(formula, String.class);
assertNull(result);

formula = new Formula("lTrim(' \t\n ')");
result = engine.calc(formula, String.class);
assertEquals("", result);
```





## <a name="normalizespaces"></a> NormalizeSpaces
Returned string with normalized spaces
### Syntax
```
normalizeSpaces(string)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>    <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td><td>null</td>         </tr>
</table>

#### Output
Type: String \
String with normalized spaces.
### Examples
```java
Formula formula = new Formula("normalizeSpaces('a b   cd  f')");
String result = engine.calc(formula, String.class);
assertEquals("a b cd f", result);

formula = new Formula("normalizeSpaces(' a b c d\nf ')");
result = engine.calc(formula, String.class);
assertEquals(" a b c d\nf ", result);
```





## <a name="padleft"></a> PadLeft
Adds characters to the left of the string until the string reaches the specified length.
### Syntax
```
padLeft(string, quantity, sample)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>                                       <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td>                                   <td>null</td>         </tr>
<tr><td>quantity</td>      <td>int</td>   <td>Yes</td>    <td>Total length of the string after adding characters</td><td>null</td>         </tr>
<tr><td>sample</td>        <td>String</td><td>Yes</td>    <td>Added symbols</td>                                     <td>null</td>         </tr>
</table>

#### Output
Type: String \
String with added characters.
### Examples
```java
Formula formula = new Formula("padLeft('AAA', 10, 'B')");
String result = engine.calc(formula, String.class);
assertEquals("BBBBBBBAAA", result);

formula = new Formula("padLeft('AAA', 2, 'B')");
result = engine.calc(formula, String.class);
assertEquals("AAA", result);
```





## <a name="padright"></a> PadRight
Adds characters to the right of the string until the string reaches the specified length.
### Syntax
```
padRight(string, quantity, sample)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>                                       <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td>                                   <td>null</td>         </tr>
<tr><td>quantity</td>      <td>int</td>   <td>Yes</td>    <td>Total length of the string after adding characters</td><td>null</td>         </tr>
<tr><td>sample</td>        <td>String</td><td>Yes</td>    <td>Added symbols</td>                                     <td>null</td>         </tr>
</table>

#### Output
Type: String \
String with added characters.
### Examples
```java
Formula formula = new Formula("padRight('AAA', 10, 'B')");
String result = engine.calc(formula, String.class);
assertEquals("AAABBBBBBB", result);

formula = new Formula("padRight('AAA', 2, 'B')");
result = engine.calc(formula, String.class);
assertEquals("AAA", result);
```





## <a name="removespaces"></a> RemoveSpaces
Remove all space characters
### Syntax
```
removeSpaces(string)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>    <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td><td>null</td>         </tr>
</table>

#### Output
Type: String \
String without space characters
### Examples
```java
formula = new Formula("removeSpaces(' a b c d f ')");
result = engine.calc(formula, String.class);
assertEquals("abcdf", result);
```





## <a name="removewhitespaces"></a> RemoveWhitespaces
Remove all whitespaces characters
### Syntax
```
removeWhitespaces(string)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>    <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td><td>null</td>         </tr>
</table>

#### Output
Type: String \
String without whitespaces characters
### Examples
```java
formula = new Formula("removeWhitespaces(' a b\nc\td f ')");
result = engine.calc(formula, String.class);
assertEquals("abcdf", result);
```