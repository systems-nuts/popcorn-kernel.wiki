Prerequisites
---------------------
The host machine should have:
- Hardware
    - x86_64 CPU
    - At least 20 GB of storage
    - 8 GB of RAM
- Software
    - Linux (Debian 8 Jessie or Ubuntu 16.04).
    - QEMU. Installation instructions are available [[here|https://www.qemu.org/download/]].

Prepare for the setup
---------------------
- Update apt repository and install required utilities:
```
$ sudo apt-get update
$ sudo apt-get install build-essential libssl-dev libncursesw5-dev git curl bc
```

- Download following files and place them in the same directory on the host. Rename the kernel source file accordingly after downloading.

| Item              | Filename                  | URL                                                           |
| ----------------- | ------------------------- | ------------------------------------------------------------- |
| Kernel source     | popcorn-kernel.tar.gz     | https://github.com/ssrg-vt/popcorn-kernel/archive/linux-4.4.137.tar.gz |
| x86 VM image      | x86.img                   | https://drive.google.com/open?id=0B7RfKPGm2YZsaURxTVh5ZTMyTk0 |
| arm VM image      | arm.img                   | https://drive.google.com/open?id=0B7RfKPGm2YZsaF9rdkZTLVAxX3M |

- The directory should be as follows:
```
$ ls
arm.img     popcorn-kernel.tar.gz   x86.img
```

- Unzipping the kernel source will give a bare git repository `popcorn-kernel.git`
```
$ tar -xzf popcorn-kernel.tar.gz
```

- You can also directly clone from the source from github:
```
$ git clone https://github.com/ssrg-vt/popcorn-kernel.git
```

Set up the host network interface
---------------------------------

To provide network interfaces to the host and VMs at the same time, we make the host's NIC as a bridged interface and tap VMs' NICs to the bridged interface. We assume the host uses 10.4.4.10, x86 VM 10.4.4.100, and ARM VM 10.4.4.101 in 10.4.4.0/24 subnet. Change `address`, `netmask`, `gateway` and `dns-nameservers` fields accordingly if you want to use other IP addresses/subnet.


- Install bridge-related utilities:
```
$ sudo apt-get install bridge-utils
```

- Edit `/etc/network/interfaces` to setup the host's eth0 as a bridged interface:
```
$ sudo vim /etc/network/interfaces
        ...
auto eth0
iface eth0 inet manual

auto br0
iface br0 inet static
    address 10.4.4.10
    netmask 255.255.255.0
    gateway 10.4.4.1
    dns-nameservers 8.8.8.8
    bridge_ports eth0
    bridge_stp off
    bridge_fd 0
    bridge_maxwait 0
        ...
```

- Allow IP forwarding at the host
```
$ sudo vi /etc/sysctl.conf
...
net.ipv4.ip_forward = 1
...

$ sysctl -p /etc/sysctl.conf 
```

- Reload the NIC configuration.
```
$ sudo /etc/init.d/networking restart
```

- NIC configuration should be like:
```
$ brctl show
 bridge name        bridge id                STP enabled       interfaces
 br0                8000.0cc47adec9ca        no                eth0

$ sudo ifconfig
br0       Link encap:Ethernet  HWaddr 0c:c4:7a:de:c9:ca
          inet addr:10.4.4.10  Bcast:10.4.4.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
        ...

eth0      Link encap:Ethernet  HWaddr 0c:c4:7a:de:c9:ca
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
        ...
```

- Also, the host should be able to connect to the Internet as it was.