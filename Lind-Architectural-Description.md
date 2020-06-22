
## Description

This wiki serves to be an architectural map of how Lind functions internally. This will serve as a handy guide for developers as the project continues.

## Overall Architecture

![Architecture](https://github.com/Lind-Project/lind_project/blob/master/docs/lind-arch.png)

## Compilation

### NaCl-GCC + Toolchain

**Brief:**

NaCl-GCC, the Native Client compiler, produces binaries with software fault isolation preventing applications from performing system calls or executing arbitrary instructions. 

![Compilation Process](https://github.com/Lind-Project/lind_project/blob/master/docs/toolchain.png)

**System Calls:**

The Lind (modified NaCl) toolchain updates system calls to their Lind implementation for the compiled binaries. All Syscalls run through SafePOSIX and are modified to communicate via remote procedure call (RPC) to the Lind server.

**glibc:*
Lind's modified glibc, the GNU linker, handles system call replacement during compilation and generates an `nexe` file. The Internal Runtime (IRT) handler configures Lind and redirect immediately to Lind's RPC server.

**Important Files:**
	
*   `lind_glibc/sysdeps/nacl/irt_syscalls.c` (IRT handler)

*   `lind_glibc/sysdeps/nacl/lind_syscalls.c` (delivery of sycalls to SafePOSIX)

## Runtime

### Native Client

**Brief:**

The NaCl runtime environment manages the execution of the compiled `nexe` program. `LindPythonInit` launches `lind_server` via Repy. The `nap` struct is created by the `NaClAppCtor` function, and contains the application state. NaCl Runtime handles file descriptors as well as signals. Before the program is launched, caging setup is prepared in its own thread via `NaClCreateMainThread`/`NaClAppThreadSpawn`. 


*   `native_client/src/trusted/service_runtime/nacl_syscall_common.c` (NaCl syscall interception)


**RPC:**

Lind packages systems calls and sends them to the Repy portion of Lind via the `CallPythonFunc` function that triggers `LindSyscall` in `lind_server`.

**Important Files:**

*   `native_client/src/trusted/service_runtime/lind_syscalls.c` (SafePOSIX syscalls)
	- implements the `NaClSysLindSyscall` function that appends callArgs to a `PythonList` and then calls `CallPythonFunc`, which sends callArgs to the Repy dispatcher, to execute the syscall.

*   `native_client/src/shared/platform/lind_platform.c` (NaCl RPC)
	- Lind implementation of syscalls via RPC follows the pattern: 
	
	```
	LIND_API_PART1
	callArgs
	LIND_API_PART2
	LIND_API_PART3
	```

*   `native_client/src/trusted/service_runtime/`
    *   `sel_main.c` (start of Lind)
        - initializes various environment and runtime variables.
    *   `sel_ldr.c` (NaCl's `elf` file loader)
    *   `lind_syscalls.c` (SafePOSIX syscalls/RPC)
    *   `nacl_app_thread.c` (NaCl Runtime user thread state)
*   `native_client/src/shared/platform/lind_platform.c` (NaCl RPC)

### Repy + SafePOSIX

**Brief:**

The SafePOSIX implementation, created using Seattle’s Repy, handles system calls delivered via RPC from NaCl. Currently this handles filesystem, network, and sys-related system calls.

**Server:**

The Lind server is initialized at the beginning of NaCl execution, and acts as a micro-visor for the Repy portion of Lind.

**System Calls:**

SafePOSIX system calls are implemented in Repy.

**Host Operating System:**

The safe system calls are executed via a limited API to request limited resources, such as CPU, memory, storage and network, from the host OS.

**Important Files:**

*   `nacl_repy/seattlelib/`
    *   `lind_server.mix` (Lind OS server)
        - accepts RPC calls from NaCl via the `LindSyscall` function.
        - initializes the filesystem and dispatcher.
    *   `dispatcher.repy` (pairing)
        - routes the system call to the appropriate SafePOSIX implementation.
    *   Various `(prefix)_systemcall.repy` with net, sys, and fs as prefixes.
    *   `lind_fs_calls.py` (SafePOSIX filesystem operations)
        - Handles file descriptors and metadata while managing Lind’s obfuscated filesystem.