Any variable will instantly be replaced with it's value.
# = Operator and Variable Definition
Variables can be defined by writing `value name =`. <br>
To reinstate a variable you should use the [" operator](Strings-and-"-operator) to turn the variable name into a string, other wise.
## Examples
```
3 a =
a #
5 " a =
a #
```
3 <br>
5
```
3 a =
a #
5 a =
```
3 <br>
VARIABLE_DEFINITION_ERROR: Invalid variable name: 3
# del Keyword and Variable deletion
The del key word is used to delete a variable, and the [" operator](Strings-and-"-operator) should be used here too, and it will give out an error if that variable is unexistent.
## Example
```
16.8f n =
n #
" n del
n #
n del
```
16.8 <br>
n
VARIABLE_DELETION_ERROR: Can't find variable 'n' in vars