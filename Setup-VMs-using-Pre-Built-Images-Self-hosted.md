This installation accounts for the Popcorn Linux compiler residing in the x86 VM.

Prerequisites
-------------
- Install required utilities:
```
$ sudo apt-get install build-essential libssl-dev libncursesw5-dev git curl bc
```

- Download following files and place them in the same directory on the host. Rename the kernel source file accordingly after downloading.

| Item              | Filename                  | URL                                                           |
| ----------------- | ------------------------- | ------------------------------------------------------------- |
| x86 VM image      | x86.img.zip               | http://popcornlinux.org/sosp19-tutorial/x86.img.zip          |
| x86 VM md5        | x86.img.md5               | http://popcornlinux.org/sosp19-tutorial/x86.img.md5          |
| ARM VM image      | arm.img.zip               | http://popcornlinux.org/sosp19-tutorial/arm.img.zip          |
| ARM VM md5        | arm.img.md5               | http://popcornlinux.org/sosp19-tutorial/arm.img.md5          |
| QEMU EFI          | qemu_efi.fd               | http://popcornlinux.org/sosp19-tutorial/qemu_efi.fd          |

- The directory should be as follows:
```
$ ls
arm.img.zip   arm.img.md5   x86.img.zip   x86.img.md5 qemu_efi.fd
```
- Unzipping the images, and eventually check each of them with its md5 file
```
$ unzip x86.img.zip
$ unzip arm.img.zip
```

Set up x86 virtual machine
--------------------------

- Start the x86 virtual machine with:
```
$ sudo qemu-system-x86_64 --enable-kvm -m 2048 -smp 4 \
    -hda x86.img \
    -netdev tap,id=x86nic,ifname=tap0 -device e1000,netdev=x86nic,mac=52:54:00:12:34:60 \
    -nographic
```

- A VM will be started using the current terminal as its console. If the host does not support KVM, remove `-enable-kvm` option. The password for popcorn and root are "popcorn" by default. Also, popcorn account is in the sudoer list.

- Check the network status:
```
popcorn@x86:~$ uname -a
Linux ubuntu 4.4.137-popcorn+ #3 SMP ...

popcorn@x86:~$ sudo ifconfig
eth0      Link encap:Ethernet  HWaddr 00:da:bc:de:00:13
          inet addr:10.4.4.100  Bcast:10.4.4.255  Mask:255.255.255.0
        ...
```

- If the network interface is not shown, check `/etc/udev/rules.d/70-persistent-net.rules` so that ATTR{address} field matches to the MAC address given as the qemu option (`macaddr=00:da:bc:de:00:13` in above). Also, you can edit `/etc/network/interface` to change the IP address.

- You should be able to ssh to the VM from the host (the default password for popcorn/root is "popcorn"):
```
$ ssh popcorn@10.4.4.100
        ...
popcorn@x86:~$
```

- Now, the x86 VM is up and ready to use!

Set up ARM virtual machine
--------------------------

- Starting the VM on a terminal:
```
$ sudo qemu-system-aarch64 -cpu cortex-a57 -smp 4 -m 2048 -M virt -bios qemu_efi.fd \
    -drive if=none,file=arm.img,id=hd0 -device virtio-blk-device,drive=hd0 \
    -netdev tap,id=armnic,ifname=tap1 -device e1000,netdev=armnic,mac=52:54:00:12:34:63  \
    -nographic 
```

- To enter the VM user 'root' and password 'popcorn'
```
popcorn@arm:~$ uname -a
Linux ubuntu 4.4.137-popcorn+ #5 SMP ...

popcorn@arm:~$ sudo ifconfig
eth0      Link encap:Ethernet  HWaddr 00:da:bc:de:02:11
          inet addr:10.4.4.101  Bcast:10.4.4.255  Mask:255.255.255.0
        ...
```

- Likewise x86, check MAC addresses in `/etc/udev/rules.d/70-persistent-net.rules` and the qemu option if the network interface is not shown up.
