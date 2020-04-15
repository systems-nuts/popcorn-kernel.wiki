You can write applications that support migration as described below.

Add migration points in code
----------------------------

Programmers can instruct threads to be relocated to a specified node by putting migration points. In the NPB example above, such migration points can be found from `migration_points.patch` file.

The migration can be triggered by calling the following function:
```
#include "migrate.h"

void migrate(int nid, void (*callback)(void *), void *callback_data);
```

`callback` is invoked with `callback_data` as the argument *after* the thread is migrated. You can pass `NULL` if you are not interested in the callback. The execution is resumed at the next line of the `migrate` function on node `nid`.

Build and run
-------------

The compiler toolchain provides a template Makefile for building the multi-ISA binary. The template file can be found at `popcorn-compiler/util/Makefile.pyalign.template`. Copy the file to your project directory and edit accordingly.

- In most cases, it is sufficient to put source files into `SRC` and set the executable name to `BIN`. For example:

```
BIN := test

SRC := hello.c world.c
```

- Build multi-ISA binaries

```
$ make
```

- You will find `$(BIN)_aarch64` and `$(BIN)_x86-64` in the directory, which are the executables.
```
$ ls
... test_aarch64   test_x86-64  ...
```

- The executable should be at the same absolute path arcoss the machines.

```
$ scp test_x86-64 test_aarch64 popcorn@10.4.4.100:
$ scp test_x86-64 test_aarch64 popcorn@10.4.4.101:
```

- Make `test` point to the proper-ISA executable on each machine:
```
popcorn@x86:~$ cp test_x86-64  test
popcorn@arm:~$ cp test_aarch64 test
```

- Now, you can run the executable with `${BIN}` which is `test` in this example.

Limitations
-----------

- Bring back migrated-away threads to their original node before exiting from the program.

- A migrated thread should be brought back to the original node to be relocated to other node. For example, to migrate a thread which was created at node 0 and is running at node 1, the thread should be migrated back to node 0 before it is migrated to node 2 again.

- You can do file I/O at any location, but file descriptors are not synchronized between migrated threads. This means, console is not migrated and printf() might not work neither. To check the execution progress, we recommend to `open()` a file at an absolute path, `write()` to the file, and `close()` for each print-out. File operations (e.g., `fopen(), fwrite()`) might not work neither.

- You cannot create a thread while the thread is running at a remote node.

- Networking is not supported.