
## Description

This wiki serves to be an architectural map of how Lind functions internally. This will serve as a handy guide for developers as the project continues.

## Overall Architecture

![Architecture](https://github.com/Lind-Project/lind_project/blob/ccf457da0427bcb623a36f981b774222872492b0/docs/lind-arch.png)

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


## File Descriptors in NaCl
There are four items that refer to file descriptors:
* User file descriptor (userfd) which is passed to system call functions as parameter, this is what the running application sees
* NaCl file descriptor index (naclfd) is the index that the NaCl descriptor struct is in, this is found by indexing the cage table by cage id and userfd
* NaCl descriptor (NaClDesc) struct pointer are the Desc structs that NaCl uses internally, these are found in each cage’s DescTable
* Lind file descriptor (lind_fd) is the file descriptor used by RustPOSIX, which is an internal field extracted from inside the NaClDesc

### How the file descriptors are translated
User file descriptor (userfd) is translated into a NaClDesc using GetDescFromCagetable
Lindfd (RustPOSIX) is extracted from the NaClDesc using NaClDesc2Lindfd

### The Cage Table (fd_cage_table)
A 2-dimensional array containing all NaCl_fds which are indexed by the cage number (cage_id) and user_fd.  

