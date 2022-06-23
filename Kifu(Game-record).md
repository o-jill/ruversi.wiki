record of the moves which the players did.

```
# revision 1.0
1 @@ d3 8/8/8/3Aa3/3aA3/8/8/8 b
2 [] c3 8/8/4A3/3B3/3aA3/8/8/8 w

...

50 @@ PS x/x/x/x/x/x/x/x b

...

56 [] h4 h/dBb/eAb/fA1/cAbB/bF/fAa/Ga w
GOTE won. -32
```

- comment:  
  lines which start with #.  
- moves:  
  format in a line: nth turn position RFEN  
  - nth:  
    index of moves.  
  - turn:  
    describes which player moves. @@ or [].  
  - position:  
    column: a(left) ~ h(right).    
    row: 1(top) ~ 8(bottom).  
    PS means pass.  
  - RFEN  
    board position.  
- result:  
  format: winner score  
  - winner:  
    "@@ won." or "[] won." or "DRAW."  
  - score  
    difference of number of stones.  