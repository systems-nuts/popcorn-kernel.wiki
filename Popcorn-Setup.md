# TODO
-------
Explain the main requirements to install this: Linux Ubuntu
Divide into Emulator setup, up to networking (Setting Up QEMU)

then you can either use the pre-built images
or create your own images (pre-built VM images, build VM images)

then you can either have the compiler in the host or in the x86 virtual machine
(self-hosted compiler, host compiler)

Overview 
--------

This guide describes how to set up a testing environment for Popcorn Linux using QEMU virtual machines. Basically, we will run two VMs - one for x86 and one for arm - on a x86 host, where the host and VMs are connected over Ethernet as shown in the figure below.

```
--------------   --------------
|   Node 0   |   |   Node 1   |
|            |   |            |
|    x86     |   |    arm     |
| 10.4.4.100 |   | 10.4.4.101 |
--------------   --------------
|  qem-x86   |   |  qemu-arm  |
-------------------------------
|  linux-x86       linux-arm  |
|                             |   ------------
|         host (x86)          |   | Gateway  |
|          10.4.4.10          |---| 10.4.4.1 |--- Internet
-------------------------------   ------------

```
To simplify the testing, we will compile the kernel at the host (not inside of the VMs) and boot VMs using the kernel on the host's file system. We will use pre-built VM images for x86 and ARM. See [[Build VM Images|Build VM Images]] if you want to build your own VM images. The examples and commands are based on Debian 8 Jessie, but you may use Ubuntu 16.04 as well.