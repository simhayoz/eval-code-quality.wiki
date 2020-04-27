# The indentation check
Do the following checks:
* Checks that the following elements in a file are aligned left:
  * Package
  * Import
  * Non-inner class
* Checks same indentation for every statements within the same block and that it is more indented than parent
* Checks that the indentation difference of every block is the same

***

## Example
```java
public class Test {
  void test() {
  System.out.println();
  }
}
```
Will trigger an error on the line of the `System.out.println();` statement as it is not more indented than parent.

```java
public class Test {
  void test() {
      System.out.println();
  }
}
```
Will trigger an error because there is multiple possible indentation difference (2 or 4).

```java
public class Test {
  boolean test() {
    System.out.println();
    System.out.println();
     return true;
  }
}
```
Will trigger an error on the line of the `return true;` statement as it has a different indentation that what was inferred from the other statements in the same block.
