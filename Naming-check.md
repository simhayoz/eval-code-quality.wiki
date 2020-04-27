# The naming check
Checks the class name, variable name, etc. by group of modifiers (_private_, _public_, etc.) the following way:
* Both start characters are of the same type (i.e. both a letter, a digit, a dollar or an underscore)
* Both end character should not be a dollar or an underscore, or be equal
* The rest of the name respect the same convention

Thus we have the following properties:

For the start character:
* `_`
* `$`
* `Upper`
* `Lower`
* `Digit`

For the end character:
* `_`
* `$`
* `None`

For the rest of the name, we match to the following tree:
