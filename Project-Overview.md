# Client Output

In this section we examine and explain the output of the gather/scatter (G/S) trace client on the Spatter and LULESH apps.
The client identifies G/S patterns within apps,
which we define as a series of gather or scatter instructions with a recognizable "pattern" within their data accesses.
### Pattern Definition
A pattern is defined by the following properties:

1) Its instructions are all reads (gathers) or writes (scatters).

2) The zeroed index addresses that each instruction accesses are the same. These index addresses are referred to as an "index pattern".  
"Zeroed" in this context means that all indices for that instruction have their value decreased
by the smallest index.

3) The instructions are relatively sequential.  
"Relatively" in this context means that a gather pattern will ignore non-gather instructions,
and a scatter pattern will ignore non-scatter instructions.
This means that there may be other instructions which execute between each G/S instruction tracked by the pattern.

4) Each instruction's base address follows a cyclic pattern of base deltas.
These base deltas are referred to as a "base delta pattern".  
For example, if a given pattern defines a base delta pattern of {16, 32}  
Then if the first instruction's base address is x,  
the second's should be x+16,  
the third's should be x+16+32,  
the fourth's should be x+16+32+16,  
and so on and so forth.  

### Spatter Output
```
~/DynamoRIO-Linux-8.0.18895/bin64/drrun -noinject -c ~/dr-gather-scatter-trace/client/build/libcount_client.so -- ~/spatter/build_omp_intel_dynamorio/spatter -pUNIFORM:8:1 -t1

Running Spatter version 0.4
Compiler: SPAT_C_NAME ver. "2021.3.0.20210609"
Compiler Location: "/net/tools/intel/oneapi/2021.3/compiler/2021.3.0/linux/bin/intel64/icc"
Backend: OPENMP
Aggregate Results? YES

Run Configurations
[ {'name':'UNIFORM', 'kernel':'Gather', 'pattern':[0,1,2,3,4,5,6,7], 'delta':8, 'length':1024, 'agg':10, 'wrap':1, 'threads':1} ]

config  time(s)      bw(MB/s)
Client Gather Scatter Pattern Identification is running
thread init 8398
thread exit 8398
gather
index patt
0       8       16      24      32      40      48      56
base deltas
64
occurrences
1023    1023    1023    1023    1023    1023    1023    1023    1023    1023    1023

total number of occurrences:
11253
```

### Client Output Meaning

Above we see the client's interpretation of the Spatter app performing a length 8 STREAM-like gather operation.  

We see the client reports a single gather pattern which has an index pattern of 0,8,16,24,32,40,48,56.  
This means all gather instructions observed within the pattern had an index register value which accessed memory addresses of the form
x,x+8,x+16,x+24,x+32,x+40,x+48,x+56, where x is the smallest address accessed.  

The client reports a base delta pattern of 64.  
This means that if the first instruction had a base address of y,
then the second instruction had a base address of y+64, and the third instruction had a base address of y+64+64,
and so on an so fourth.  

The client reports a series of 1023 occurrences 10 times for the pattern.  
This means a complete cycle of the base delta pattern occurs 1023 times before it is "interrupted"
by a gather which either  
1) does not match the pattern's index pattern, or  
2) does not match the pattern's base delta pattern  
(or both).

### Spatter/Client Discrepancies 

Note that while Spatter accesses indices 0,1,2,3,4,5,6,7 of an array, the client reports an index pattern with 0,8,16,24,32,40,48,56.
This is because the client reports the memory addresses accessed, and therefore since Spatter uses 8 byte floats for its operations,
the indices have been scaled by 8. The difference between base delta pattern the client reports and the delta Spatter reports is due to the same reason.

Also note Spatter reports a length of 1024, which means 1024 gather instructions should be expected.
However, since the client reports occurrences upon completion of the base **delta** cycle,
that means for x instructions, there will only be x-1 deltas, which is why the client reports
occurrences of length 1023.

# Code Overview
### `dr_client_main()`
Initializes `dr_mgr` and registers the
`event_thread_init()`, `event_app_instruction()`, `event_thread_exit()`, and `event_exit()` handler functions 
for the dynamorio `thread_init_event`, `bb_instrumentation_event`, `thread_exit_event`, and `exit_event` events
respectively.
It also initializes any resources necessary for multithreading purposes (mutexes, thread-local storage field).

### `event_thread_init()`
Handler function for thread initialization, upon which the function allocates memory within dynamorio
for a per-thread data structure. Also sets some default values within the per-thread data structure. 

### `event_app_instruction()`
Handler function for encountering an instruction within the instrumentation step of dynamorio's instrumentation insertion analysis phase.
See [`drmgr_register_bb_instrumentation_event()`](https://dynamorio.org/group__drmgr.html#ga83a5fc96944e10bd7356e0c492c93966) for details.
While the handler function is called for every instruction in the block, a check is inserted to ensure logic only runs for the first instruction of the block. The function then iterates through all instructions and inserts a clean call to `read_instr_reg_state()` if the instruction is a gather or a scatter.

### `read_instr_reg_state()`
The main "meat and bones" of the client, and is used for identifying and recording patterns.
The function first computes the zeroed index addresses and the base address of the instruction by
using [`instr_compute_address_ex()`](https://dynamorio.org/dr__ir__instr_8h.html#ad78a69d6d54664001ebfee25847a3983) to compute the addresses accessed by the g/s instruction.
These addresses are then zeroed by having the smallest address subtracted from all of the indices.
The smallest address is then added to the base address.  
The following flow chart outlines the logic following computing the index addresses and base address.

![](https://raw.githubusercontent.com/hpcgarage/dr-gather-scatter-trace/9dc9ebf582d3c98a6efc2511cb6fc18bb2ed7f1f/docs/presentations/figs/decision-tree.png)

**Base Delta Queue and the Pattern Matching Algorithm**    

The pattern matching algorithm `match_base_delta_pattern()` requires a large sample of base deltas in order to accurately identify base delta patterns,
and therefore if no base delta pattern exists, each base delta is added to a queue as it is encountered.
The number of base deltas required before pattern identification is adjustable via the `MAX_BASE_DELTA_PATTERN_QUEUE` constant.
The algorithm relies brute forces all possible base delta pattern lengths from 1 up to `MAX_BASE_DELTA_PATTERN_PERIOD`,
and selects the pattern with the longest total match length. Note that a pattern must cycle at least twice to be considered,
and in the event of a tie, the shorter period is chosen.  

Example:
```
Base Delta Queue: [16,16,32,16,16,32,16,16,32,16,16,32]
MAX_BASE_DELTA_PATTERN_PERIOD: 6
period 1 matches: [16, 16]
period 2 matches: 
period 3 matches: [16,16,32,16,16,32,16,16,32,16,16,32]
period 4 matches: 
period 5 matches: 
period 6 matches: [16,16,32,16,16,32,16,16,32,16,16,32]

Periods 2,4,5 did not match and thus are not chosen.
Period 1 has a shorter total match length than period 3 or 6, so it is not chosen.
Period 6 has a equal total match length to period 3, but it is larger so it is not chosen.
Period 3 is chosen.
The base delta pattern is set to [16,16,32].
```

**Soft reset vs Hard reset:**  

There are three scenarios which end a pattern: a base delta pattern mismatch, an index pattern mismatch, and the termination of the target app.
When a base delta pattern exists, base deltas are added to the queue and are not cleared until there are enough elements to match the entire base delta pattern to the queue. Therefore when there is a base delta pattern mismatch and need to end the current pattern and identify a new one,
we need to keep the existing elements within the queue in case they are part of the next pattern. The above flowchart refers to this as a "soft reset"
since the pattern is cleared but the queue retained.  

However, in the other two scenarios this is not necessary since base deltas are only added to the queue if their indices match the index pattern,
so the remaining elements in the base delta queue could not possibly be part of the next pattern. Therefore in these scenarios,
both the pattern and queue are cleared, which the flowchart refers to as a "hard reset".  

Addendum: Clearing the base delta queue actually continuously pops the first element of the queue and then executes the pattern identification algorithm, in case there are other pattern(s) remaining in the queue at the time of a hard reset.

Upon the completion of a pattern and the subsequent reset, information about the pattern (index pattern, base delta pattern, number of occurrences) is added to a global data structure.  

### `event_thread_exit()`
Handler function for the termination of a thread.
Performs a hard reset on all data patterns the thread was responsible for, and cleans up any resources the thread used.

### `event_exit()`
Handler function for the termination of the target app.
Prints out information regarding the patterns found, and performs cleanup functions.