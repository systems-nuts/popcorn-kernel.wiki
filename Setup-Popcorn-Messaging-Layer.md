You can setup popcorn messaging layer using follwing steps:

Overview
---------

Popcorn Linux is comprised of many subsystems and a messaging module. The messaging module contains the network and system configurations (in this example, a machine at 10.4.4.100 is node 0, a machine at 10.4.4.101 is node 1), and the rest of Popcorn subsystems are initialized only after the messaging module is successfully loaded. When we insert the messaging module into the kernel, Popcorn identifies itself (e.g., I am node 0 on x86 as my IP address is 10.4.4.100) and establishes connections to all nodes in the cluster (node 1 in this case). Currently such configurations are hardcoded in the `ip_addresses[]` array in `msg_layer/config.h` in the source code. All kernels in the same Popcorn "cluster" should have the identical configuration.

- Let check the configuration from `linux-x86/msg_layer/config.h`. Edit the IP addresses accordingly if you are using your IP address set:
```{.c}
        ...
const char *ip_addresses[] = {
    "10.4.4.100", /* x86 address */
    "10.4.4.101", /* arm address */
}
        ...
```

Compile and Load Message Layer Module
---------------------------------------

- Compile the message layer module for x86:
```
$ make -C linux-x86 -j 8 msg_layer/msg_socket.ko
        ...
  LD [M]  msg_layer/msg_socket.ko
```

- Copy the module to the x86 VM:
```
$ scp linux-x86/msg_layer/msg_socket.ko popcorn@10.4.4.100:
```
Above step (scp) is not required if you are building module on VM.

- Load the module at the x86 VM:
```
popcorn@x86:~$ sudo insmod ./msg_socket.ko
[   22.155240]  *  0: 10.4.4.100
[   22.156029]     1: 10.4.4.101
[   22.156744]
```

- The message implies the Popcorn cluster is comprised of two nodes; node 0 at 10.4.4.100 and node 1 at 10.4.4.101, and the * in front of 0 indicates this is node 0.

- Let's do the same for the ARM VM:
```
$ cp linux-x86/msg_layer/config.h linux-arm/msg_layer/
$ ARCH="arm64" make -C linux-arm -j 8 msg_layer/msg_socket.ko
```
```
$ scp linux-arm/msg_layer/msg_socket.ko popcorn@10.4.4.101:
```
Above step (scp) is not required if you are building module on VM.


- Load the module on the ARM VM:
```
popcorn@arm:~$ sudo insmod ./msg_socket.ko
[   48.433928]     0: 10.4.4.100
[   48.434146]  *  1: 10.4.4.101
[   48.434278]
[   48.465160]   1 identified as arm
[   48.465382]   0 identified as x86
popcorn@arm:~$
```

- You could see the similar message from x86 console
```
[  132.347344]   0 identified as x86
[  132.348349]   1 identified as arm
```

Congratulation! Now, the VMs are connected over the messaging layer, and ready to [[migrate threads|Build and Run Applications]]!

Self-hosted Installation
----------------------------

Please note that this version of the Popcorn messaging layer doesn't have to be compiled with static IP addresses but the address(es) can be provided when loading the messaging layer module

- Compile the messaging layer on each VM
- Similarly, load the messaging layer on x86 first
```
$ cd /root/linux-x86/msg_layer/
$ sudo insmod ./msg_socket.ko ip=x86_IPADDR,ARM_IPADDR
```
- and then on ARM
```
$ cd /root/linux-arm/msg_layer/
$ sudo insmod ./msg_socket.ko ip=x86_IPADDR,ARM_IPADDR
```

Use /proc/popcorn_peers to list all the nodes connected
