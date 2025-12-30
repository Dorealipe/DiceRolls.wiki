Dice are created with the format dX, where X is a positive number. Dice can be rolled to choose a value in the range(1, X+1) 
## ! Operator
The ! Operator can be used to roll a die, but if the value it receives isn't a dice, it will return the value itself.
## Examples
```
d6 ! #
d20 ! #
```
RandomValue(1,6) <br>
RandomValue(1,20)