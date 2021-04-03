
## String Functions
<table>
<tr><td>[[CharAt            | Computing-Functions-Strings#charat]]</td>           <td>Return one character from position. The first position has index 0</td></tr>
<tr><td>[[EndsWith          | Computing-Functions-Strings#endswith]]</td>         <td>Tests if string ends with the specified suffix.</td></tr>
<tr><td>[[ExtractDigits     | Computing-Functions-Strings#extractdigits]]</td>    <td>Retrieves all digits from a string</td></tr>
<tr><td>[[Format            | Computing-Functions-Strings#format]]</td>           <td>Formats a number into a string by mask</td></tr>
<tr><td>[[IndexOf           | Computing-Functions-Strings#indexof]]</td>          <td>Returns the index within string of the first occurrence of the specified substring.</td></tr>
<tr><td>[[IsBlank           | Computing-Functions-Strings#isblank]]</td>          <td>Checks if string contain only whitespace characters or null</td></tr>
<tr><td>[[IsEmpty           | Computing-Functions-Strings#isempty]]</td>          <td>Checks that the string contains no characters or null.</td></tr>
<tr><td>[[Like              | Computing-Functions-Strings#like]]</td>             <td>Returns true if the condition specified in the template is met, similar to the 'like' operation as in databases</td></tr>
<tr><td>[[LikeRegexp        | Computing-Functions-Strings#likeregexp]]</td>       <td>Return true if the condition specified by the regular expression is true</td></tr>
<tr><td>[[LTrim             | Computing-Functions-Strings#ltrim]]</td>            <td>Remove leading whitespace</td></tr>
<tr><td>[[NormalizeSpaces   | Computing-Functions-Strings#normalizespaces]]</td>  <td>Returned string with normalized spaces</td></tr>
<tr><td>[[PadLeft           | Computing-Functions-Strings#padleft]]</td>          <td>Adds characters to the left of the string until the string reaches the specified length.</td></tr>
<tr><td>[[PadRight          | Computing-Functions-Strings#padright]]</td>         <td>Adds characters to the right of the string until the string reaches the specified length.</td></tr>
<tr><td>[[RemoveSpaces      | Computing-Functions-Strings#removespaces]]</td>     <td>Remove all space characters</td></tr>
<tr><td>[[RemoveWhitespaces | Computing-Functions-Strings#removewhitespaces]]</td><td>Remove all whitespaces characters</td></tr>
<tr><td>[[Replace           | Computing-Functions-Strings#replace]]</td>          <td>Returns a string resulting from replacing all occurrences of oldString in this string with newString.</td></tr>
<tr><td>[[RTrim             | Computing-Functions-Strings#rtrim]]</td>            <td>Remove trailing whitespace</td></tr>
<tr><td>[[StartsWith        | Computing-Functions-Strings#startswith]]</td>       <td>Tests if string starts with the specified prefix.</td></tr>
<tr><td>[[Substring         | Computing-Functions-Strings#substring]]</td>        <td>Returns a string that is a substring of this string.</td></tr>
<tr><td>[[ToString          | Computing-Functions-Strings#tostring]]</td>         <td>Convert any value to String</td></tr>
<tr><td>[[Trim              | Computing-Functions-Strings#trim]]</td>             <td>Returns a string whose value is this string, without leading and trailing whitespace characters</td></tr>
<tr><td>[[TrimToNull        | Computing-Functions-Strings#trimtonull]]</td>       <td>Returns a string without leading and trailing whitespace characters or null if string is empty</td></tr>
</table>
<br>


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
<br>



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
<br>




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
<br>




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
<br>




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
<br>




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
<br>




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
<br>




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
<br>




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
<br>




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
<br>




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
<br>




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
<br>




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
<br>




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
<br>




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
<br>




## <a name="replace"></a> Replace
Returns a string resulting from replacing all occurrences of oldString in this string with newString.
### Syntax
```
padRight(string, oldString, newString)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>    <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td><td>null</td>         </tr>
<tr><td>oldString</td>     <td>String</td><td>Yes</td>    <td>The old string</td> <td>null</td>         </tr>
<tr><td>newString</td>     <td>String</td><td>Yes</td>    <td>The new string</td> <td>null</td>         </tr>
</table>

#### Output
Type: String \
String with replaced characters.
### Examples
```java
Formula formula = new Formula("replace('abcdefbcgh', 'bc', 'BC')");
String res = engine.calc(formula, String.class);
assertEquals("aBCdefBCgh", res);
```
<br>




## <a name="rtrim"></a> RTrim
Remove trailing whitespace
### Syntax
```
rtrim(string)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>    <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td><td>null</td>         </tr>
</table>

#### Output
Type: String \
String without trailing whitespace.
### Examples
```java
Formula formula = new Formula("rTrim('abcdef   ')");
String result = engine.calc(formula, String.class);
assertEquals("abcdef", result);
```
<br>




## <a name="startswith"></a> StartsWith
Tests if string starts with the specified prefix.
### Syntax
```
startsWith(string, prefix)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>            <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string to test</td><td></td>             </tr>
<tr><td>prefix</td>        <td>String</td><td>Yes</td>    <td>Prefix</td>                 <td></td>             </tr>
</table>

#### Output
Type: boolean \
If the string starts with a prefix, then true, otherwise false.
### Examples
```java
Formula formula = new Formula("startsWith('abcdf', 'ab')");
boolean isEndWith = engine.calc(formula, Boolean.class);
assertTrue(isEndWith);

formula = new Formula("startsWith('abcdf', 'df')");
isEndWith = engine.calc(formula, Boolean.class);
assertFalse(isEndWith);
```
<br>




## <a name="substring"></a> Substring
Returns a string that is a substring of this string. \
Without any exception when the index goes out of bound. \
The start and length can be less than zero. In this case, the calculation is carried out from the end.
### Syntax
```
substring(string, start, length)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>        <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>The incoming string</td><td></td>             </tr>
<tr><td>start</td>         <td>int</td>   <td>Yes</td>    <td>The start position</td> <td></td>             </tr>
<tr><td>length</td>        <td>int</td>   <td>Yes</td>    <td>Length of substring</td><td></td>             </tr>
</table>

#### Output
Type: java.lang.String \
A substring from the incoming string.
### Examples
```java
Formula formula = new Formula("substring('abcdefgh', 0, 2)");
String res = engine.calc(formula, String.class);
assertEquals("ab", res);

formula = new Formula("substring('abcdefgh', 2, 5)");
res = engine.calc(formula, String.class);
assertEquals("cdefg", res);

formula = new Formula("substring('abcdefgh', 2, 50)");
res = engine.calc(formula, String.class);
assertEquals("cdefgh", res);

formula = new Formula("substring('abcdefgh', 20, 50)");
res = engine.calc(formula, String.class);
assertEquals("", res);

formula = new Formula("substring('abcdefgh', -5, 2)");
res = engine.calc(formula, String.class);
assertEquals("de", res);

formula = new Formula("substring('abcdefgh', -5, -2)");
res = engine.calc(formula, String.class);
assertEquals("bc", res);

formula = new Formula("substring('abcdefgh', -50, 2)");
res = engine.calc(formula, String.class);
assertEquals("", res);

formula = new Formula("substring('abcdefgh', -5, 20)");
res = engine.calc(formula, String.class);
assertEquals("defgh", res);

formula = new Formula("substring('abcdefgh', 5, -20)");
res = engine.calc(formula, String.class);
assertEquals("abcde", res);
```
<br>




## <a name="tostring"></a> ToString
Convert any value to String
### Syntax
```
toString(string)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>    <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td><td>null</td>         </tr>
</table>

#### Output
Type: String \
The value as string.
<br>




## <a name="trim"></a> Trim
Returns a string whose value is this string, without leading and trailing whitespace characters
### Syntax
```
trim(string)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>    <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td><td>null</td>         </tr>
</table>

#### Output
Type: String \
String without leading and trailing whitespace characters.
### Examples
```java
Formula formula = new Formula("trim('   abcdef   ')");
String  result = engine.calc(formula, String.class);
assertEquals("abcdef", result);
```
<br>




## <a name="trimtonull"></a> TrimToNull
Returns a string without leading and trailing whitespace characters or null if string is empty
### Syntax
```
trimToNull(string)
```
#### Incoming parameters
<table>
<tr><th>Parameter Name</th><th>Type</th>  <th>require</th><th>Description</th>    <th>Default Value</th></tr>
<tr><td>string</td>        <td>String</td><td>Yes</td>    <td>Incoming string</td><td>null</td>         </tr>
</table>

#### Output
Type: String \
String without leading and trailing whitespace characters or null if string is empty.
### Examples
```java
Formula formula = new Formula("trimToNull('   abcdef  ')");
String result = engine.calc(formula, String.class);
assertEquals("abcdef", result);

formula = new Formula("trimToNull(null)");
result = engine.calc(formula, String.class);
assertNull(result);

formula = new Formula("trimToNull(' \t\n ')");
result = engine.calc(formula, String.class);
assertEquals(null, result);

formula = new Formula("trimToNull('    ')");
result = engine.calc(formula, String.class);
assertEquals(null, result);
```
<br>