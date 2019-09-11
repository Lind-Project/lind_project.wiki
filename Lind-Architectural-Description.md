
## Description

This wiki serves to be an architectural map of how Lind functions internally. This will serve as a handy guide for developers as the project continues.

## Compilation


### NaCl-GCC + Toolchain

**Brief:**

NaCl-GCC, the Native Client compiler, produces binaries with software fault isolation preventing applications from performing system calls or executing arbitrary instructions. 

**System Calls:**

The Lind (modified NaCL) toolchain updates system calls to their Lind implementation for the compiled binaries. Some syscalls, such as `fork` and `exec`,  are modified on the native client side to handle program execution with aspects such as caging. Syscalls that run through SafePOSIX are modified to communicate via RPC to the Lind Server.

**glibc:*
Lind's modified glibc handles system call replacement during compilation. The Internal Runtime (IRT) handler configures Lind to use NaCl's syscall replacement or redirect immediately to the Lind RPC.


**Note:**

For implemented system calls, both lind_platform.h files (noted below) must match.

**Relevant Files:**



*   `native_client/src/trusted/service_runtime/lind_syscalls.c` (SafePOSIX syscalls)
*   `native_client/src/trusted/service_runtime/nacl_syscall_common.c` (NaCl Syscalls ie fork, exec, etc)
*   `native_client/blob/lind/src/shared/platform/lind_platform.c` (RPC)
*   `native_client/blob/lind/src/shared/platform/lind_platform.h`
*   `lind_glibc/sysdeps/nacl/irt_syscalls.c` (IRT handler - chooses between NaCl and lind)
*   `lind_glibc/sysdeps/nacl/lind_syscalls.h`
*   `lind_glibc/sysdeps/nacl/lind_syscalls.c`
*   `include/lind_platform.h`


## Runtime


### Native Client

**Brief:**

The NaCl run-time environment manages the execution of the compiled nexe program. In `sel_main` various environment and run-time variables are initialized. LindPythonInit launches `lind_server` via Repy. The `nap` struct is created by the `NaClAppCtor` function, and contains application state. NaCl runtime handles file descriptors as well as signals. Caging setup is prepared before the program is launched in its own thread via `NaClCreateMainThread`/`NaClAppThreadSpawn`.

**RPC:**

Lind packages systems calls and sends them to the Repy lind server via the function `CallPythonFunc` this triggers `LindSyscall` which is documented below.

**Relevant Files:**



*   `native_client/src/trusted/service_runtime/`
    *   `nacl_test_injection_main.c`
    *   `sel_main.c`
    *   `sel_ldr_standard.c`
    *   `Sel_ldr.c`
    *   `lind_syscalls.c` (SafePOSIX syscalls/RPC)
*   `native_client/blob/lind/src/shared/platform/lind_platform.c` (RPC)


### Repy + Safe POSIX

**Brief:**

The Safe POSIX implementation, created using Seattle’s Repy, handles system calls delivered via RPC from NaCl. Currently this handles filesystem, network, and sys related system calls.

**Server:**

The lind server is initialized at the beginning of NaCl execution, and acts as a micro-visor for the Repy portion of Lind. The Lind server accepts RPC calls from NaCl via the `LindSyscall` function, which calls the dispatcher to route the system call to the appropriate SafePosix implementation.

**System Calls:**

SafePOSIX system calls are implemented in Repy. Filesystem calls live inlind_fs_calls.py. There are 

**Filesystem:**

Filesystem operations are mainly handled through the SafePOSIX implementation in `lind_fs_calls.py`. This handles file descriptors and metadata while managing Lind’s obfuscated filesystem.

**Relevant Files:**



*   `nacl_repy/blob/develop/seattlelib/`
    *   `lind_server.mix`
    *   `dispatcher.repy`
    *   Various `prefix_systemcall.repy` with net, sys, and fs as prefixes.
    *   `lind_fs_calls.py`