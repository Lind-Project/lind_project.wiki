# Development Cycle

## General Information
This wiki is aimed to provide a general guide for the transition of syscalls to the NaClSyscalls path from the lind_sysclls path. In the explanations, basic knowledge about the implementations of Posix syscalls is assumed. In general, the process is consisted of checking the functionality in the files used in the lind_syscall path and imitating this functionality in the NaClSyscall path with an adequate updated format.

For more information about the implementation of syscalls, see: https://github.com/Lind-Project/lind_project/wiki/Adding-SafePOSIX-Implementation-of-Syscalls

Please note that the letter X will be used as a generic name for the syscall to be moved/implemented. (NACL_sys_X, lind_X, X.c, ...)

## GlibC (Lind_GlibC)
Here, the main task is to reach out to NaCl in irt_syscalls.c with the NACL_SYSCALL functionality rather than in nacl_syscall_common.c. For this, there are 6 files of interest:

**elf/Versions**: Here, the related "lind_X" declaration must be deleted, and the relevant "__nacl_irt_X" call must be added if not already present.

---------------

**sysdeps/nacl/nacl_syscalls.h**: A NaCl syscall number must be assigned to the syscall (NACL_sys_X) and a relevant function must be defined just like in the examples.

---------------

**sysdeps/nacl/irt_syscalls.c**: A nacl_irt_X call must be implemented here that calls NACL_SYSCALL(X) if not already present. In the case of syscalls where such a function is present, the change of lind_X(...) to  NACL_SYSCALL(X) (...) should be enough.

---------------

**sysdeps/nacl/lind_syscalls.h**: Here, the previously used syscall numbers in the lind_syscall path and the definition of the related lind_X function must be deleted.

**sysdeps/nacl/lind_syscalls.c**: Here, the previously used lind_X function implementations must be deleted.

---------------

**sysdeps/nacl/X.c**: Some syscalls already refer directly to irt_syscalls.c from these main files, and no change is needed here for those cases. For the syscalls that skip irt_syscalls.c and direct directly not the lind_syscalls, implementations must be changed to direct to the new function in the irt_syscalls.c path instead.

## Native Client (native_client)

**src/shared/platform/lind_platform.h**: Here, the function needed to undertake the RPC (lind_X) must be defined. Also, a macro "LIND_safe_T_X" (where "T" can be sys/net/fs) should be defined as an integer signifying the syscall number to be recognized on the other end of POSIX RPC. For ease of maintenance in the future, it is recommended that this syscall number is the same as the one used for NACL_sys_X.


**src/shared/platform/lind_platform.c**: Here, the function needed to undertake the RPC (lind_X) must be implemented. This is straightforward and requires the calling of "LIND_API_PART.." macros, the definition of "callArgs", and the optional copying of returned data into a buffer if the information is to be copied to a given buffer (COPY_DATA(..., ...)). Please see the wiki page about syscall implementation for more information.


---------------

**src/trusted/service_runtime/include/bits/nacl_syscalls.h**: A NaCl syscall number must be assigned to the syscall (NACL_sys_X) to match the GlibC counterpart.

---------------

**src/trusted/service_runtime/nacl_syscall_common.h**:  Here, the function NaClSysX must be defined to match the structure defined in nacl_syscall_handlers_gen.py (explained below.) 

**src/trusted/service_runtime/nacl_syscall_common.c**: Here, the function NaClSysX must be implemented. Such a function should:

1) Print out NaCl logs for debugging purposes: Every function should at least log the cage id, input variables, and syscall name. 

2) Define, build, and delete needed variables/structures and carry out needed memory manipulations to imitate the effects of hooks in lind_syscalls.c if they are required for the specific syscall. Here, it is best to translate the functionality of the macros/functions used in lind_syscalls.c without defining those macros explicitly for simplicity of maintenance.

3) Call the function that handles the POSIX RPC: A call must be made to one of the functions pointed by the NaClDescVtbl (more information available at native_client/src/trusted/desc/nacl_desc_base.h ) if the syscall is related to one of the functions pointed there. Such a call goes through many loops but finally lands on the functions calling the Posix implementations. Otherwise, a direct calling of the "lind_X" function from lind_platform.c should be carried out.

4) Make necessary checks for memory and resource access issues and RPC errors and return the relevant error codes.

---------------

**src/trusted/service_runtime/nacl_syscall_handlers_gen.py**: The new function to be used should be described here just like in examples (NACL_sys_X, NaClSysX, ... inputs ...).

### Reference file for lind_syscall implementations:

https://github.com/Lind-Project/native_client/blob/develop/src/trusted/service_runtime/lind_syscalls.c

This file can be left untouched. The contents of this file are mainly important to see the hooks used for pre/post-processing and cleanup for every syscall. The macros and hook functions are therefore relevant for the task of moving syscalls. A summary of the relevant information can be found at https://docs.google.com/document/d/1eQNzDjIALaQ2R94gxeVRZP4Usktiq32vDkTnbiwapZc/edit?ts=608b0f8d#heading=h.auo4xy3dw5s2, which is not enough for implementation purposes but can still convey the general scheme and ideas.

## Repy + SafePOSIX:

Here, the work is pretty trivial. One only has to change syscall numbers to match the numbers sent from native_client in "seattlelib/dispatcher.repy" if a change in syscall numbers is present. This might be needed as lind_syscall and NaClSyscall paths had different numbering protocols previously - making it impossible to keep the numbers exact if we want GlibC to NaCl and NaCl to Posix numbers to be the same.

For more information about which syscalls are implemented where, and what the possible future numbering options are, please see: https://docs.google.com/document/d/1eQNzDjIALaQ2R94gxeVRZP4Usktiq32vDkTnbiwapZc/edit?ts=608b0f8d#heading=h.auo4xy3dw5s2

# Examples
The syscall path unification is carried out in the "unified_syscalls" branches of GlibC, NaCl, and Repy. The same branch in "lind_project" contains the test cases added for these developments.

## Example 1 - gethostname(): 

This is a  simple function whose implementation did not require the implementation of hooks at nacl_syscall_common.c. The implementation of this syscall can be studied to see the general structure.

## Example 2 - socket(): 

This is a more complicated function whose implementation required the implementation of both a pre-hook and a post-hook at nacl_syscall_common.c. The implementation of this syscall can be studied to see how hooks in lind_syscalls.c can be translated to nacl_syscall_common.c.