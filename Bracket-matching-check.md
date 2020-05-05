# The bracket matching check
Checks the following properties:
1. Closing bracket is aligned with parent element
2. All opening bracket respect the same style namely one of:
    * Same line as parent e.g. `if(true) { /*...*/`
    * Line after parent, but it should also be aligned with parent e.g.
```java
if(true)
{
    /*...*/
```
3. Child element like `else if(...)`, `else` and `catch` statements position related to the closing bracket of the previous block should respect the same style namely one of:
    * Same line as closing bracket e.g. `} else /* ... */`
    * Line after closing bracket, but it should also be aligned with parent e.g.
```java
}
else /*...*/
```