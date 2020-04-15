Overview of Compiler
--------------------

The Popcorn compiler is built on top of clang+LLVM and builds binaries suitable for migration between heterogeneous-ISA systems. It requires a modified version of clang & LLVM and several supporting tools/libraries for building these binaries. These will be installed and used by a Makefile included with the compiler to generate multi-ISA binaries. For more information, see the READMEs in the repository (and sub-folders), which describe how the compiler, libraries and tools operate. We assume in this document the Popcorn cluster is comprised of two nodes; node 0 is running x86 at 10.4.4.100, and node 1 is running ARM at 10.4.4.101.


Install the Compiler
--------------------

- Firstly, we'll install several prerequisites:
```
$ sudo apt-get install build-essential flex bison subversion cmake zip
```

- Should have gcc installed for *both* x86-64 and ARM64. If you have followed from installing VM, the compiler suites will be already installed on the host. Otherwise, refer to Internet documetns for installing the crossbuild suite.

- Should install g++ compiler on Ubuntu
```
$ sudo apt-get install x86_64-linux-gnu-g++
```

- Download following files and place them in the same directory on the host.

| Item               | Filename                | URL                                      |
| ------------------ | ----------------------- | ---------------------------------------- |
| Compiler toolchain | popcorn-compiler-20180718.zip | https://drive.google.com/open?id=1mgO684vkVHEwCbOB1WOEdNe3ALJFOLPS |
| Example - NPB      | NPB3.3-SER-C-FLAT.zip   | https://drive.google.com/open?id=1oyFep7igjRaJvl3nx7BRREphcF8Y1dvD |


- Untar the compiler repository and look at the contents
```
$ tar -xzf popcorn-compiler.tar.gz
$ cd popcorn-compiler
$ ls
common  INSTALL  install_compiler.py  ISSUES  lib  patches  README  tool  util
```


- Install the Popcorn compiler toolchain. `/usr/local/popcorn` is the default path where the toolchain is installed. Change `<MYID>` with your login ID:
```
$ sudo mkdir -p /usr/local/popcorn
$ sudo chown <MYID> /usr/local/popcorn
$ ./install_compiler.py --install-all --threads 8
```
- Or install into a directory of your choosing (denoted as `<POPCORN PATH>`)
```
$ ./install_compiler.py --install-path <POPCORN PATH> --install-all --threads 8
```

- The compiler, including supporting libraries and tools, is now installed at `<POPCORN PATH>`. You can use the the provided Makefile in "popcorn-compiler/util/Makefile.pyalign.template" to build applications. The makefile template expects that the entire application's source is contained in a single directory.


Example: NPB Benchmark Suite
------------------------------------

We provide a port of NPB benchmark suite modified to run core computation on a remote node. The modified benchmark is comprised of 9 programs (bt, cg, ep, ft, is, lu , mg, sp, and ua) and three workloads (S, A, and B).

- Untar the source code and have a look at the contents:
```
$ tar -xzf npb-popcorn.tar.gz
$ cd npb-popcorn
$ ls
bt  dc  ft  lu        mg                      setclass.sh  ua
cg  ep  is  Makefile  migration_points.patch  sp
```

- Set the workload to run using make `make {S | A | B}`
```
$ make A    # Set the benchmark suite to run using workload A
```

- Or `.setclass.sh {S | A | B}`
```
$ ./setclass.sh S  # Set to use workload S
```

- Build the benchmark suite
```
$ make
```

- You will find `<PROGRAM>_aarch64` and `<PROGRAM>_x86-64` on each `<PROGRAM>` directory. To run the programs, place them in the Popcorn nodes. Taking "ep" as an example:
```
$ cd ep
$ scp ep_aarch64 ep_x86-64 popcorn@10.4.4.100:
$ scp ep_aarch64 ep_x86-64 popcorn@10.4.4.101:
```

- Set executables for each ISA.

```
popcorn@x86~$ cp ep_x86-64 ep
popcorn@arm~$ cp ep_aarch64 ep
```
- **DO NOT** use soft-link nor hard-link for setting up the executable. Popcorn is so fragile for now that doing that may disallow the thread migration.

- Now, you can run the program on node 0:
```
popcorn@x86:~$ ./ep
```

- By default, kernels print out many debug messages to ensure the program execution and to help debugging. You can turn off them by unsetting `CONFIG_POPCORIN_DEBUG_PROCESS_SERVER`, `CONFIG_POPCORN_DEBUG_PAGE_SERVER`, and `CONFIG_POPCORN_DEBUG_VMA_SERVER` from the kernel configuration (e.g., `.config`) or  `Popcorn Distributed Execution Support/Log debug messages for Popcorn` from the menuconfig.

You can also write your own [[applications with migration support|Write Applications with Migration Support]].