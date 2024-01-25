

# **Lind: Secure Lightweight Cloud Computing**

Lind is a single-process sandbox that provides an option to safely execute programs. Lind executes applications using software fault isolation and a unikernel to limit the potential of reaching bugs or security flaws in the application.

Lind is an attempt to provide a new secure lightweight cloud computing environment in the form of a new library operating system. The goal of the project is to create a lightweight cloud runtime environment for x86, using [Native Client (NaCl)](https://en.wikipedia.org/wiki/Google_Native_Client) and [Rust](https://www.rust-lang.org/). The project will implement a useful subset of the POSIX API within NaCl to run through Repy. This wiki page details the motivation and design of Lind, and explains how you can start using it yourself.

In Old Norse, Old High German and Old English a “lind” is a shield constructed with two layers of linden wood. Linden wood shields are lightweight, and do not split easily, an appropriate metaphor for a sandboxing system which employs two technologies.




## **Motivation**



---


The motivation for this system is to expand NaCl’s access to the system to commonly used functionality like sockets and simple file I/O, while still providing the necessary spatial and performance isolation, as well as portability to make running untrusted applications possible. We think when coupled with NaCl’s safe execution, this makes a safe and powerful environment for some class applications which have complex compute requirements, but simple system access needs.


## **Design**



---

### **How is Lind implemented?**
We constructed a prototype architecture for the Lind sandbox to satisfy the isolation and performance requirements. Efficient computation and providing a broad array of system services are the two goals of the Lind sandbox. For computation, Lind leverages ​Google Native Client (NaCl) execution environment. NaCl allows the efficient execution of legacy code in the form of x86 and ARM binaries that are built with a lightly modified compiler tool chain. For operating system access, Lind provides a subset of the POSIX API which is sufficient for many programs. The POSIX API, which itself is difficult to secure, is constructed using Rust which provides performance isolation and memory safety.


Lind is designed to minimize its footprint within the TCB. To do that, most of the Lind code runs within NaCl Rust.

We’ve used Rust to build a library OS. The libOS runs an RPC server which allows it to service calls from the NaCl instance. Within the NaCl instance, we load a modified glibc where each system call of interest is redirected to the libOS. The initial version of Lind will focus on networking and file I/O. So for example, the fopen system call is marshaled and sent via RPC to the Rust-POSIX libOS. The  libOS opens the file on behalf of the NaCl program (with all the restrictions Rust programs have on their file operations).


### **Faking System Calls**

One nice property of the Lind design is that we can pick which system calls we will support with Lind. System calls broadly fall into a few categories. First, system calls which we leave alone. Those are calls like brk. Second, some calls are emulated, for example open. Third, some calls will be faked. Faked calls are those which there will be no direct analog for in Rust. For instance file system permission related calls will be faked because the libOS does not have access to the global file system, only their own local file system.


### **Library OS**

One part of Lind is the library OS built with Rust. Though in the early stages of development, we intend to make a component based system, where components satisfy different subsystems requests. The intent is to allow custom steps including transparent in memory file systems, or over network file systems. Finally, we intend to support process migration, so that will be designed into the OS base.


### **Why Rust**

Calls within SafePOSIX are protected by Rust’s memory safety model. The Rust programming language is designed for safety while maintaining high-performance. It can also guarantee memory safety without garbage collection, which it achieves by using a borrow checker to validate references. This allows it to achieve the performance of languages without garbage collection, such as C/C++. Rust is especially valuable for safe concurrency.
Rust is designed to be memory safe, and it does not permit null pointers, dangling pointers, or data races in safe code. It instead uses an Option type to determine if a value is Some or None. Rust also introduces added syntax to manage lifetimes, and the compiler reasons about these through its borrow checker. According to developers at Google, 70% of software bugs are memory safety issues. We are using Rust for the development of SafePOSIX to control those issues.

![](https://raw.githubusercontent.com/Lind-Project/lind_project/wiki-updates/docs/lind-arch.png)

Conceptional view of the Lind library OS.

### **How is Lind different from other Sandboxing and Software Fault Isolation techniques?**

Most existing sandboxing techniques like ​Microsoft's Drawbridge, ​Apple's Sandbox and ​Docker project require some kernel modifications which reduces the portability of applications. In comparison, Lind completely exists in the user space without requiring any kernel changes, thereby increasing the portability of the solution.

There are different granularities of isolation. Object based isolation in a programming language might not isolate CPU or file system between each object. A purpose built virtual machine on the other hand offers perfect isolation, but is expensive and inefficient. Lind is a tradeoff of the two extremes. It is designed to run compiled binary applications on many platforms, while monitoring and controlling the resource usage of a process through flexible polices, allowing a per-application policy approach to building systems.

Because Lind relies on ​Google Native Client and RustPOSIX, each having a very small trusted computing base (TCB), the resulting trusted computing base of Lind is very small. Because of a small TCB, we can be more confident of the absence of security bugs in Lind itself.



### **Goals**



*   Minimal additions to the NaCl TCB.
*   Use safe Rust where possible
*   Individually verify unsafe Rust code blocks


### **Trust Domains**

Code can be broken down into trusted and untrusted. The majority of the untrusted Lind code is sandboxed by NaCl or RustPOSIX. In Lind, the TCB (trusted code base) is the native client sel_ldr and the Rust libOS.The whole system runs in 2 or more process:

*   One or more NaCl sel_ldrs
*   The RustPOSIX libOS

![](https://seattle.poly.edu/raw-attachment/wiki/Lind/LindDesignDocument%20%281%29.png)




## **How programs are built and run**

Lind programs are standard C programs (or anything else gcc compiles to x86); however, they must be compiled with the Native Client GCC implementation, and linked with a special version of glibc built for Lind. The native client gcc is a slightly modified gcc which produces x86 code that can be verified. The Lind glibc redirects system calls normally sent to the OS back into the Lind python runtime. Besides that, building applications for Lind is no different than building standard programs with GCC.

### Lind filesystem
- Lind offers a custom filesystem, the actual file data for which is stored in the `lind_project/lind/lindenv/fs` directory
- It relates to the files that lind can access within the sandbox.
- Files inside the lind filesystem can also be be traversed, copied, updated, deleted using the `lindfs` command
- In the external fs, they are stored in non-encrypted form, thus file contents of files inside lindfs can also be directly accessed from outside. For example: `linddata.1961` represents the `test.txt` from inside the lind filesystem:

```bash
[1:0 0:430] 04:11:42 Thu Jan 25 [lind@26dfeb0d33b6: +1] ~/lind_project/lind/lindenv/fs                                                          
@(1:430) $ ls -l linddata.1961                                                                                                                  
-rw-r--r-- 1 lind lind 51 Jan 19 02:07 linddata.1961                                                                                            
3677/32022MB    11.58 4.70 2.45 6/1392 496      (0)                                                                                             
[1:0 0:431] 04:11:57 Thu Jan 25 [lind@26dfeb0d33b6: +1] ~/lind_project/lind/lindenv/fs                                                          
@(1:431) $ cat linddata.1961                                                                                                                    
This is a test of the wonderful fork call in lind.3572/32022MB  9.02 4.93 2.64 21/1420 522      (0)                                             
[1:0 0:432] 04:12:50 Thu Jan 25 [lind@26dfeb0d33b6: +1] ~/lind_project/lind/lindenv/fs                                                          
@(1:432) $ lindfs ls /test.txt                                                                                                                  
/test.txt                                                                                                                                       
1781/32022MB    7.68 5.18 2.83 3/1378 549       (0)                                                                                             
[1:0 0:432] 04:13:30 Thu Jan 25 [lind@26dfeb0d33b6: +1] ~/lind_project/lind/lindenv/fs                                                          
@(1:432) $ lind /bin/cat /test.txt                                                                                                
                                                                                                                                                
executing: [sel_ldr -a -- "runnable-ld.so" --library-path "/lib/glibc" /bin/cat /test.txt]                                        
[551,3629352960:04:13:39.654914] BYPASSING ALL ACL CHECKS                                                                                       
This is a test of the wonderful fork call in lind.1816/32022MB  6.81 5.08 2.82 5/1382 578       (0)
```

- Files in the external filesystem are labeled using `linddata+<inode of file inside lind fs>` For example, the inode of the `test.txt` file is `1961` inside the lind fs as can be seen below using the `lind /bin/ls -i <filename>` command -
```bash
[1:0 0:436] 04:15:48 Thu Jan 25 [lind@26dfeb0d33b6: +1] ~/lind_project/lind/lindenv/fs 
@(1:436) $ lind /bin/ls -i /test.txt

executing: [sel_ldr -a -- "runnable-ld.so" --library-path "/lib/glibc" /bin/ls -i /test.txt]
[754,2334926848:04:16:01.003393] BYPASSING ALL ACL CHECKS
1961 /test.txt
```
    
- More implementation details can be found in - `lind_project/src/safeposix-rust/src/safeposix/filesystem.rs`