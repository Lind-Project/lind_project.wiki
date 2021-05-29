# Development Cycle

## General Information
For more information about the implementation of syscalls, see: https://github.com/Lind-Project/lind_project/wiki/Adding-SafePOSIX-Implementation-of-Syscalls

## GlibC (Lind_GlibC)



## Native Client (native_client)


## Repy + SafePOSIX:

Here, the work is pretty trivial. One only has to change syscall numbers to match the numbers sent from native_client in "seattlelib/dispatcher.repy" if a change in syscall numbers is present. This might be needed as lind_syscall and NaClSyscall paths had different numbering protocols previously - making it impossible to keep the numbers exact if we want GlibC to NaCl and NaCl to Posix numbers to be the same.

For more information about which syscalls are implemented where, and what the possible future numbering options are, please see: https://docs.google.com/document/d/1eQNzDjIALaQ2R94gxeVRZP4Usktiq32vDkTnbiwapZc/edit?ts=608b0f8d#heading=h.auo4xy3dw5s2

# Examples
The syscall path unification is carried out in the "unified_syscalls" branches of GlibC, NaCl, and Repy. The same branch in "lind_project" contains the test cases added for these developments.

## Example 1 - gethostname()

## Example 2 - socket()