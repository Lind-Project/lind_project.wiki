## Debugging with GDB

We're able to debug any trusted code from Native Client using gdb. This can be done with the following steps

1. Build Lind via `make`
2. Navigate to `lind/repy/repy`
3. Run gdb on the sel_ldr in the bin directory ie `gdb ../bin/sel_ldr`
4. In GDB, set your breakpoints and run via `-r` with the arguments you would have supplied to Lind.
ie. `r -a -- "/lib/glibc/runnable-ld.so" --library-path "/lib/glibc" /hello.nexe

## Tracing Untrusted Code Faults via the PC

## Cage IDs


## Common Errors

**NaClHostDescOpen: fstat failed?!?  errno 9
Using the wrong type of nexe (nacl-x86-32 on an x86-64 or vice versa)
or a corrupt nexe file may be responsible for this error.**

This one seems to come from a branch lagging behind, particularly Native Client. Are you sure your branches are pulled and up to date?