This article uses output from a truncated PENNANT run. You may view the full output [here](https://github.com/huangvincent170/dr-gather-scatter-trace-examples/blob/main/pennant-verbose.trace).

Note that the trace has greatly increased verbosity for clarity, and includes details on every gather/scatter instruction, pattern identification, non-aggregated patterns, and aggregated patterns. The default client only includes the aggregated pattern summary, shown below.

## Assembly Instructions
The client will identify all gather/scatter instructions and track the values of the relevant registers.
Specifically, for gathers we are interested in the base and index registers for the source,
and for scatters we are interested in the base and index registers for the destination.

Example:
```
opcode: vgatherdpd
dest: 000000000000000000000000000000000000000000000000000000000000000000
source base: 7fe38fb888c0
source idx: 000000000000000000000000000000000000000003000000020000000100000000
source mask: 00000000ffff
```

## Pattern Identification
The client will store up to `MAX_PATTERN_QUEUE` instructions for each opcode,
after which it will attempt to identify patterns in the instructions.
A pattern is defined by the difference between the base register values (base delta),
the difference between the index register values (index delta), 
the size of the base register,
and the size of the index register.
The client will then attempt to match the pattern as many times as possible,
until the next instruction no longer fits the instruction.
After which, it will attempt to identify a new pattern.

<details>
<summary>Example (Dropdown)</summary>
<br>

```
opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3954ea3c0
source idx: 0000000000000003
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3974a7280
source idx: 0000000000000003
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3970b02c0
source idx: 0000000000000003
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe396cb9300
source idx: 0000000000000003
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3954ea3c0
source idx: 0000000400000007
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3974a7280
source idx: 0000000400000007
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3970b02c0
source idx: 0000000400000007
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe396cb9300
source idx: 0000000400000007
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3954ea3c0
source idx: 000000080000000b
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3974a7280
source idx: 000000080000000b
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3970b02c0
source idx: 000000080000000b
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe396cb9300
source idx: 000000080000000b
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3954ea3c0
source idx: 0000000c0000000f
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3974a7280
source idx: 0000000c0000000f
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3970b02c0
source idx: 0000000c0000000f
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe396cb9300
source idx: 0000000c0000000f
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3954ea3c0
source idx: 0000001000000013
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3974a7280
source idx: 0000001000000013
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3970b02c0
source idx: 0000001000000013
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe396cb9300
source idx: 0000001000000013
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3954ea3c0
source idx: 0000001400000017
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3974a7280
source idx: 0000001400000017
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3970b02c0
source idx: 0000001400000017
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe396cb9300
source idx: 0000001400000017
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3954ea3c0
source idx: 000000180000001b
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3974a7280
source idx: 000000180000001b
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3970b02c0
source idx: 000000180000001b
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe396cb9300
source idx: 000000180000001b
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3954ea3c0
source idx: 0000001c0000001f
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3974a7280
source idx: 0000001c0000001f
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3970b02c0
source idx: 0000001c0000001f
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe396cb9300
source idx: 0000001c0000001f
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3954ea3c0
source idx: 0000002000000023
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3974a7280
source idx: 0000002000000023
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3970b02c0
source idx: 0000002000000023
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe396cb9300
source idx: 0000002000000023
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3954ea3c0
source idx: 0000002400000027
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3974a7280
source idx: 0000002400000027
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3970b02c0
source idx: 0000002400000027
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe396cb9300
source idx: 0000002400000027
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3954ea3c0
source idx: 000000280000002b
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3974a7280
source idx: 000000280000002b
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3970b02c0
source idx: 000000280000002b
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe396cb9300
source idx: 000000280000002b
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3954ea3c0
source idx: 0000002c0000002f
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3974a7280
source idx: 0000002c0000002f
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3970b02c0
source idx: 0000002c0000002f
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe396cb9300
source idx: 0000002c0000002f
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3954ea3c0
source idx: 0000003000000033
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3974a7280
source idx: 0000003000000033
source mask: 00000000ffff

opcode: vpgatherdd
dest: 0000000000000000
source base: 7fe3970b02c0
source idx: 0000003000000033
source mask: 00000000ffff

matched pattern!
found: 
0 base: 000001fbcec0
0 index: 0000000000000000
1 base: 0000003f6fc0
1 index: 0000000000000000
2 base: 0000003f6fc0
2 index: 0000000000000000
3 base: 0000017cef40
3 index: 0000000400000004
```

</details>

Pattern:
```
0 base: 000001fbcec0
0 index: 0000000000000000
1 base: 0000003f6fc0
1 index: 0000000000000000
2 base: 0000003f6fc0
2 index: 0000000000000000
3 base: 0000017cef40
3 index: 0000000400000004
```

In the above example (See dropdown), we can observe the base register value first increasing by 0x000001fbcec0,
while the index register value does not change.
The next two instructions see the base register value increase by 0x0000003f6fc0,
and the index register value again remains unchanged.
The last instruction has the base register increase by 0x0000017cef40,
while the index register increases by 0x0000000400000004.
We can see this pattern repeat several times. (Note that a pattern must repeat at least twice for it to be identified)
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