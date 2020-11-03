Release's of DynamoRIO come with some pre-compiled client libraries to help users get started quickly. One of these is Memtrace, which captures every read and write instruction executed by a program and dumps them to a file. Memtrace ships with a few versions, in both x86 and generic versions. The one that we have used so far is `libmemtrace_x86_binary.so`. There is also a text client, `libmemtrace_x86_text.so`, that will generate text output, but this will generate larger traces and will be take much longer to import into Python, so we won't be using it. 

# Generating a Trace

You should move to the `bin64/` directory within the DynamoRIO root directory. From there you can run

```
./drrun -c ../samples/bin64/libmemtrace_x86_binary.so -- /path/to/your/app args args
```

This will generate a trace in the directory with the library, e.g. `../samples/bin64/libmemtrace_x86_binary.so`. The trace will be named something like `memtrace.APPNAME.xxxxxx.0000.log`, where APPNAME is your application's name and `xxxxxx` is some 6 digit string. 

# Reading the Trace in Python

The binary version of the library (as opposed to the text version) generates a trace in a binary format that must be read in by specifying the layout of the data in the file. In python, this can be accomplished with Numpy as follows:

```
import numpy as np
def traceToInts(filename):
    dt = np.dtype([('isWrite', '?'), ('pad', 'S7'), ('VA', 'u8'), ('size', 'u8'), ('IP', 'u8')])
    return data = np.fromfile(filename, dtype=dt)
```

The important line here is the np.dtype line, where we specify what the data looks like. The data that comes out from Memtrace is a boolean representing whether the access is a read or a write, 7 bytes of padding, a virtual address, the size of the access, and the instruction pointer that generated the access. This code will put all of this data into a Numpy array for further processing. 