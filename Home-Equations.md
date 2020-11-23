## Equations
### Any parameter passed to a command is an equation  
Equations tokens are space-separated and all values are either an operator or an operand.

#
It can be as simple as  
`wait|30`  
or as complex as  
`wait|10 / SQRT ( n / 10 ) + 1`  

#
Recursive equations are also allowed:  
`val1|val1 + ( PLYRX - val1 ) * 0.01`
