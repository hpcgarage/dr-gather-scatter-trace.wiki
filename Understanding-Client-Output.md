This article uses output from a truncated PENNANT run. You may view the full output [here](https://github.com/huangvincent170/dr-gather-scatter-trace-examples/blob/main/pennant-verbose.trace).

Note that the trace has greatly increased verbosity for clarity, and includes details on every gather/scatter instruction, pattern identification, non-aggregated patterns, and aggregated patterns. The default client only includes the aggregated pattern summary, shown below.

## Output Overview
Upon running the dynamorio client, your output may look similar to the following:

```opcode: vgatherdpd
0 base: 000000000000
0 index: 000000000000000000000000000000000000000002fffffffefffffc40000003be
1 base: 000000000000
1 index: 00000000000000000000000000000000000000000500000000fffffc42000003c0
occurrences: 511114

opcode: vpgatherdd
0 base: 000001fbcec0
0 index: 0000000000000000
1 base: 0000003f6fc0
1 index: 0000000000000000
2 base: 0000003f6fc0
2 index: 0000000000000000
3 base: 0000017cef40
3 index: 0000000400000004
occurrences: 258060

opcode: vpgatherdd
0 base: 0000003f6fc0
0 index: 0000000000000000
1 base: 000001bc5f00
1 index: 0000000000000000
2 base: 000001fbcec0
2 index: 0000000400000004
occurrences: 258060
```

## Instructions to Patterns


The final output is an aggregated view of the patterns found throughout the run.
A pattern is defined by it's opcode, the initial base + index, and the deltas between 
```
opcode: vpgatherdd
initial base: 7fe3954ea3c0
initial index: 0000000000000003
deltas:
0 base: 0000003f6fc0
0 index: 0000000000000000
1 base: 000001bc5f00
1 index: 0000000000000000
2 base: 000001fbcec0
2 index: 0000000400000004
occurrences: 255
```