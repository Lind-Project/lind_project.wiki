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

## Linking GLIBC into GDB

Find your relative glibc load address as detailed in the previous section. The easiest way to do this is run the program with high verbosity and break on NaClSysOpen. You'll eventually see an open of libc such as `/lib/glibc/libc.so.990e7c45`. Note the FD it yields, and look down the log a bit to see a corresponding mmap using that FD number. Where this maps is the relative address. You should also note the offset it uses.

Find the text address of your glibc by using `readelf`. ie. `readelf /lib/glibc/libc.so.990e7c45`. Note the text adddress with the offset you just recorded subtracted. IE if the text address is 0x0010700, and your offset is 0x0010000, use 0x700.

Now combine the base address for the cage you're failing in, the relative glibc address, and the modified text address. Ie a base address of 0x4d2b00000000, a relative glibc address of 0x011f0000, and a text address of 0x700 would yield an address of 0x4d2b011f0700.

Now, in GDB, break before where your segmentation fault or the spot where you want to debug occurs. Input the command `add-symbol-file local-glibc-path calculated-load-address`. Note that this is the local address and not the SafePOSIX address that we noted in the earlier load.

For example:
`add-symbol-file /home/lind/lind_project/lind/repy/lib/glibc/libc.so.990e7c45 0x4d2b011f0700`

You should now be able to put breakpoints in gdb for glibc.

## Cage IDs

Often seemingly inexplicable problems have been found out to be due to corrupted cage ID transmission. Make sure your cage IDs match from their NaCl RPC stubs in lind_platform.c with their interception in the SafePOSIX dispatcher (dispatcher.repy), either by enabling debugging in SafePOSIX or adding print statements.

## Common Errors

**NaClHostDescOpen: fstat failed?!?  errno 9
Using the wrong type of nexe (nacl-x86-32 on an x86-64 or vice versa)
or a corrupt nexe file may be responsible for this error.**

This one seems to come from a branch lagging behind, particularly Native Client. Are you sure your branches are pulled and up to date?