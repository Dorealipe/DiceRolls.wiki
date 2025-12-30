Strings don't need to be properly defined, any text will be marked as a string unless it is a number, a keyword or an operator. To transform those into strings, you should you the **" operator**, which differently from other operators, applies to the next token, transforming it into a string regardless of the content of the string. <br>
### Examples
`>> " 5 #` <br>
'5' <br>
`>> " 8 #` <br>
'8' <br>
`>> STR # 8 # " 9 #` <br>
'STR' 8 '9' <br>