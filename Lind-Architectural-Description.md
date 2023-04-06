
## Description

This wiki serves to be an architectural map of how Lind functions internally. This will serve as a handy guide for developers as the project continues.

## Overall Architecture

![Architecture](https://github.com/Lind-Project/lind_project/blob/ccf457da0427bcb623a36f981b774222872492b0/docs/lind-arch.png)

## Cages

A cage is a representation of a traditional process inside of Lind. It includes the 32-bit memory that is allocated to the cage, as well as data structures that assist in bookkeeping of the cage. These are implemented in both Native Client (NaClApp struct) and RustPOSIX (cage struct).


## Compilation

### NaCl-GCC + Toolchain

**Brief:**

NaCl-GCC, the Native Client compiler, produces binaries with software fault isolation preventing applications from performing system calls or executing arbitrary instructions. 

![Compilation Process](https://github.com/Lind-Project/lind_project/blob/ccf457da0427bcb623a36f981b774222872492b0/docs/rustposix-arch.jpg)

**System Calls:**

The Lind (modified NaCl) toolchain updates system calls to their Lind implementation for the compiled binaries. All Syscalls run through SafePOSIX and are modified to communicate via remote procedure call (RPC) to the RustPOSIX interface.

**glibc*: Lind's modified glibc, the GNU linker, handles system call replacement during compilation and generates an `nexe` file. The Internal Runtime (IRT) handler configures Lind and redirect immediately to Lind's RustPOSIX interface.

**Important Files:**
	
*   `lind_glibc/sysdeps/nacl/irt_syscalls.c` (IRT handler)

## Runtime

### Native Client

**Brief:**

The NaCl runtime environment manages the execution of the compiled `nexe` program. The nap struct is created by the `NaClAppCtor` function, and contains the application state. NaCl Runtime handles file descriptors as well as signals. Before the program is launched, caging setup is prepared in its own thread via `NaClCreateMainThread`/`NaClAppThreadSpawn`.


*   `native_client/src/trusted/service_runtime/nacl_syscall_common.c` (NaCl syscall interception)


**RPC:**

Lind packages system calls and sends them to the RustPOSIX kernel of Lind via the dispatcher.

**Important Files:**

* `native_client/src/shared/platform/lind_platform.c` (NaCl RPC)
* `native_client/src/trusted/service_runtime/`
    *   `sel_main.c` (start of Lind)
        - initializes various environment and runtime variables.    
    * `sel_ldr.c` (NaCl's `elf` file loader)    
    * `nacl_syscall_common.c` (main system call functions) 
    * `nacl_app_thread.c` (NaCl Runtime user thread state)

### RustPOSIX

**Brief:**

RustPOSIX, a re-design of the original [SafePOSIX](https://github.com/Lind-Project/nacl_repy) written in [Repy](https://github.com/SeattleTestbed/docs/blob/master/Programming/RepyV2Tutorial.md), handles system calls delivered via RPC from NaCl. Currently this handles filesystem, network, and system related calls. For detailed information, refer to the [RustPOSIX wiki page](https://github.com/Lind-Project/safeposix-rust/wiki).

**System Calls:**

SafePOSIX system calls are implemented in RustPOSIX.

**Host Operating System:**

The safe system calls are executed via a limited API to request limited resources, such as CPU, memory, storage and network, from the host OS.

**Important Files:**

* `safeposix-rust/src/safeposix/`
    * `dispatcher.rs` (pairing)
        * routes the system call to the appropriate SafePOSIX implementation.
    * `syscalls/`
        * net
        * Sys
        * fs
* `safeposix-rust/src/interface/`
    * `file.rs` - filesystem related calls
    * `comm.rs` - network related calls
    * `timer.rs` - time related calls
    * `misc.rs` - locks, serialization, etc.
