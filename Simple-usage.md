# Simple usage

Calculating with extract values by code from any objects such as plain object and Map or List instances

```java
import a2u.tn.utils.computer.calcobj.ObjCalcEngine;

public class Main {
  private static ObjCalcEngine engine = new ObjCalcEngine();

  private int     fieldA = 123;
  private String  fieldB = "BBB";
  private Main    fieldC;

  public static void main(String[] args) {
    Main startObj = new Main();
    startObj.fieldC = startObj;

    System.out.println(engine.calc("  '1: ' + .fieldA  ",                           startObj));
    System.out.println(engine.calc("  '2: ' + .fieldB  ",                           startObj));
    System.out.println(engine.calc("  '3: ' + .fieldC  ",                           startObj));
    System.out.println(engine.calc("  '4: ' + .fieldC.fieldA * 10  ",               startObj));
    System.out.println(engine.calc("  '5: ' + .fieldA + .fieldC.fieldA  ",          startObj));
    System.out.println(engine.calc("  '6: ' + (.fieldA + .fieldC.fieldA)  ",        startObj));
    System.out.println(engine.calc("  '7: ' + .fieldB + ' -> ' + .fieldC.fieldA  ", startObj));
  }

  @Override
  public String toString() {
    return fieldA + ", " + fieldB;
  }
}
```
Output
```
1: 123
2: BBB
3: 123, BBB
4: 1230
5: 123123
6: 246
7: BBB -> 123
```