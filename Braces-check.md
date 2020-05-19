# The braces check
Checks the following properties:
1. Closing brace is aligned with parent element
2. All opening brace respect the same style namely one of:
    * Same line as parent e.g. `if(true) { /*...*/`
    * Line after parent, but it should also be aligned with parent e.g.
```java
if(true)
{
    /*...*/
```
3. Child element like `else if(...)`, `else` and `catch` statements position related to the closing brace of the previous block should respect the same style namely one of:
    * Same line as closing brace e.g. `} else /* ... */`
    * Line after closing brace, but it should also be aligned with parent e.g.
```java
}
else /*...*/
```