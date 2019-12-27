## Debugging with GDB

We're able to debug any trusted code from Native Client using gdb. This can be done with the following steps

1. Build Lind via `make`
2. Navigate to `lind/repy/repy`
3. Run gdb on the sel_ldr in the bin directory ie `gdb ../bin/sel_ldr`
4. In GDB, set your breakpoints and run via `-r` with the arguments you would have supplied to Lind.
ie. `r -a -- "/lib/glibc/runnable-ld.so" --library-path "/lib/glibc" /hello.nexe`

## Tracing Untrusted Code Faults via the PC

When an error occurs in Untrusted code, Lind supplies a message such as:
`** Signal 11 from untrusted code: pc=2fb4012970e3`

This program counter value can be used to trace the source of the error. This PC is made up of the Cage Location (first 4 digits) and the actual program counter (last 8 digits). The Cage Location can be discarded for the purpose of debugging.

You can use `addr2line` to pinpoint the location your code is failing. For example `addr2line -f -e executable_address 0xPC` can be run and will show where your error occurs.

However, if the code is failing in a loaded library (commonly glibc), you'll have to first find the address in the library. To do this, print out the log of the Lind run at high verbosity (-v -v -v -v), and search for where the library was loaded. You should find an open call that links the library name to a file descriptor. Then, there should be a succeeding `mmap` call that loads that fd into a portion of memory.

You can find the library pc by subtracting the given program pc from the offset where your library was loaded into memory. Then run `addr2line` on the compiled library with that new PC.

## Cage IDs


## Common Errors

**NaClHostDescOpen: fstat failed?!?  errno 9
Using the wrong type of nexe (nacl-x86-32 on an x86-64 or vice versa)
or a corrupt nexe file may be responsible for this error.**

This one seems to come from a branch lagging behind, particularly Native Client. Are you sure your branches are pulled and up to date?