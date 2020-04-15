You can build and run applications on either host or the VMs using following steps:

NPB Benchmark Suite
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
This step is not required if you are building applications on VMs.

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