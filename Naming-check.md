# The naming check
Checks the class name, variable name, etc. by group of modifiers (_private_, _public_, etc.) the following way:
* Both start characters are of the same type (i.e. both a letter, a digit, a dollar or an underscore)
* Both end character are neither a dollar nor an underscore, or they are equal
* The rest of the name respect the same convention (see the possible convention below)

***

## Start character property
* `_`
* `$`
* `Upper`
* `Lower`
* `Digit`

## End character property
* `_`
* `$`
* `None`

## Name property
For the rest of the name, we match to the following tree:
![PropertyTree](https://user-images.githubusercontent.com/43452367/80381532-5b3c1d80-88a1-11ea-981e-1974dbccb848.png)

Where a property is equal to another if and only if it is in the same path from root to a leaf e.g. `test` and `testEvenCamelCase` are equal and the inferred property for `test` is CamelCase, but `testEvenCamelCase` and `test_with_underscore` are not equal because there are not in the same path.