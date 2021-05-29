# Development Cycle

## General Information
This wiki is aimed to provide a general guide for the transition of syscalls to the NaClSyscalls path from the lind_sysclls path. In the explanations, basic knowledge about the implementations of Posix syscalls is assumed. In general, the process is consisted of checking the functionality in the files used in the lind_syscall path and imitating this functionality in the NaClSyscall path with an adequate updated format.

For more information about the implementation of syscalls, see: https://github.com/Lind-Project/lind_project/wiki/Adding-SafePOSIX-Implementation-of-Syscalls

## GlibC (Lind_GlibC)
Here, the main task is to reach out to NaCl in irt_syscalls.c with the NACL_SYSCALL functionality rather than in nacl_syscall_common.c. For this, there are 6 files of interest:

**elf/Versions**: Here, the related "lind_X" declaration must be deleted, and the relevant "__nacl_irt_X" call must be added if not already present.

---------------

**sysdeps/nacl/nacl_syscalls.h**: A NaCl syscall number must be assigned to the syscall and a relevant function must be defined just like in the examples.

---------------

**sysdeps/nacl/irt_syscalls.c**: A nacl_irt_X call must be implemented here that calls NACL_SYSCALL(X) if not already present. In the case of syscalls where such a function is present, the change of lind_X(...) to  NACL_SYSCALL(X) (...) should be enough.

---------------

**sysdeps/nacl/lind_syscalls.h**: Here, the previously used syscall numbers in the lind_syscall path and the definition of the related lind_X function must be deleted.

**sysdeps/nacl/lind_syscalls.c**: Here, the previously used lind_X function implementations must be deleted.

---------------

**sysdeps/nacl/X.c**: Some syscalls already refer directly to irt_syscalls.c from these main files, and no change is needed here for those cases. For the syscalls that skip irt_syscalls.c and direct directly not the lind_syscalls, implementations must be changed to direct to the new function in the irt_syscalls.c path instead.

## Native Client (native_client)

Further information will be added here shortly. For the time being, changes in the examples can be examined. Relevant files:


**src/shared/platform/lind_platform.h**:

**src/shared/platform/lind_platform.c**:

---------------

**src/trusted/service_runtime/include/bits/nacl_syscalls.h**:

---------------

**src/trusted/service_runtime/nacl_syscall_common.h**:

**src/trusted/service_runtime/nacl_syscall_common.c**:

---------------

**src/trusted/service_runtime/nacl_syscall_handlers_gen.py**: The new function to be used (NACL_sys_X) should be added here just like in examples.

### Reference file for lind_syscall implementations:

https://github.com/Lind-Project/native_client/blob/develop/src/trusted/service_runtime/lind_syscalls.c

This file can be left untouched. The contents of this file are mainly important to see the hooks used for pre/post-processing and cleanup for every syscall. The macros and hook functions are therefore relevant for the task of moving syscalls. A summary of the relevant information can be found at https://docs.google.com/document/d/1eQNzDjIALaQ2R94gxeVRZP4Usktiq32vDkTnbiwapZc/edit?ts=608b0f8d#heading=h.auo4xy3dw5s2, which is not enough for implementation purposes but can still convey the general scheme and ideas.

## Repy + SafePOSIX:

Here, the work is pretty trivial. One only has to change syscall numbers to match the numbers sent from native_client in "seattlelib/dispatcher.repy" if a change in syscall numbers is present. This might be needed as lind_syscall and NaClSyscall paths had different numbering protocols previously - making it impossible to keep the numbers exact if we want GlibC to NaCl and NaCl to Posix numbers to be the same.

For more information about which syscalls are implemented where, and what the possible future numbering options are, please see: https://docs.google.com/document/d/1eQNzDjIALaQ2R94gxeVRZP4Usktiq32vDkTnbiwapZc/edit?ts=608b0f8d#heading=h.auo4xy3dw5s2

# Examples
The syscall path unification is carried out in the "unified_syscalls" branches of GlibC, NaCl, and Repy. The same branch in "lind_project" contains the test cases added for these developments.

## Example 1 - gethostname()

## Example 2 - socket()