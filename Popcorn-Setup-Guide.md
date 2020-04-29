Overview 
--------

This guide describes how to set up a testing environment for Popcorn Linux using QEMU virtual machines. Basically, we will run two VMs - one for x86 and one for arm - on an x86 host, where the host and VMs are connected over Ethernet as shown in the figure below.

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

Prerequisites
-------------
The host machine should have:

- Hardware
  - x86_64 CPU
  - At least 20 GB of storage
  - 8 GB of RAM
- Software
  - Linux (Debian 8 Jessie or Ubuntu 16.04).

Setup Steps
-----------
The setup steps are as following:

- [[Setup QEMU]]
- Setup x86 and ARM VMs - You can setup VMs using either pre-built or custom-built images.
  - [[Using Pre Built Images|Setup VMs using Pre Built Images]]
  - [[Using Pre Built Images Self-hosted|Setup VMs using Pre Built Images Self hosted]]
  - [[Using Custom Built Images Self-hosted|Setup VMs using Custom Built Images]]
- [[Setup Compiler]]
- [[Setup Popcorn Messaging Layer]]
- [[Build and Run Applications]]