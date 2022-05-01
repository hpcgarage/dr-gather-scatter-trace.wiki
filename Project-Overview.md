# Client Output

In this section we examine and explain the output of the gather/scatter (G/S) trace client on the Spatter and LULESH apps.
The client identifies G/S patterns within apps,
which we define as a series of gather or scatter instructions with a recognizable "pattern" within their data accesses.
### A pattern is defined by the following properties:
1) Its instructions are all reads (gathers) or writes (scatters).
2) The zeroed index addresses that each instruction accesses are the same. These index addresses are referred to as an "index pattern".  
"Zeroed" in this context means that all indices for that instruction have their value decreased
by the smallest index.
3) The instructions are relatively sequential.  
"Relatively" in this context means that a gather pattern will ignore non-gather instructions,
and a scatter pattern will ignore non-scatter instructions.
This means that there may be other instructions which execute between each G/S instruction tracked by the pattern.
3) Each instruction's base address follows a cyclic pattern of base deltas.
These base deltas are referred to as a "base delta pattern".  
For example, if a given pattern defines a base delta pattern of {16, 32}  
Then if the first instruction's base address is x,  
the second's should be x+16,  
the third's should be x+16+32,  
the fourth's should be x+16+32+16,  
and so on and so forth.  
