Back to [[Home]]

## Overview

This wiki describes how boot a Linux kernel from an SD card with a root NFS (network filesystem). The boot files for the kernel are still stored on an SD card.

## Prerequisites

Your boot sources must be built and the root filesystem must be setup as described in [[Build the Boot Sources]] and [[Create a Root Filesystem]], respectively.

Your SD card must be formatted as described in [[Booting Linux from SD|Booting Linux from SD#setup-the-sd-card-partitions]]. 

## System Configuration

These instructions were run and tested with the following software and hardware:
* Laptop OS: Ubuntu 14.04 (64-bit)
* Board OS: Ubuntu 14.04 (32-bit)
* Board: Zedboard
* Board Architecture: ARM
* Xilinx Tools:
    * Vivado Version: 2015.2
    * Xilinx SDK Version: 2015.2
    * Vivado HLS Version: 2015.2

* U-Boot Version: 
    * Version: 2016.03
    * Branch: master
* Linux
    * Version: 4.4.0
    * Branch: master

For reference, we assume that the following environment variables are defined:
```bash
export SW_DIR=<Path to your software>
export THRS=$((2 * `cat /proc/cpuinfo | grep processor | wc -l`))
```

## Setup the Host Machine to Share Its Network

In this setup, we're going to assume that the Zedboard and the host machine are connected directly to each other via Ethernet with no intermediate router or switch. This means that the host machine will act as a router for the Zedboard, which is often referred to as network sharing. If the Zedboard is connected to a router, or directly to your network, you can skip this step.

Otherwise, we need to setup the host machine to share the network with the Zedboard. Goto **System Settings**, then **Network**, click on **Wired** in the sidebar, and then click on **Options...**. A new window will pop-up for your Ethernet interface. Click on the **IPv4 Settings** tab. Then, click on the **Method** drop-down menu, and select **Shared to other computers**. At the bottom of the page, check the box for **Require IPv4 addressing for this connection to complete**, and then click **Save...**. 

**Note:** This will make your Ethernet port unsuitable for use on normal networks, since it will solely be configured to share the network with whomever is connected to it. Thus, if you want to use your Ethernet port for connecting to the Internet and normal network operations, you need to undo the changes that have been made to the connection settings. 

## Recompiling the Boot Files

No changes are needed to the boot files, so they do not need recompiled. If you haven't already, then compile the boot files as described in [[Build the Boot Sources]]. 

If you haven't already copied the boot files to the SD card, then insert the SD card, and copy the files to it:
```bash
cp "${SW_DIR}/boot_files/boot.bin" "/media/${USER}/boot/boot.bin"
cp "${SW_DIR}/boot_files/system.bit" "/media/${USER}/boot/system.bit"
cp "${SW_DIR}/boot_files/uImage" "/media/${USER}/boot/uImage"
cp "${SW_DIR}/boot_files/devicetree.dtb" "/media/${USER}/boot/devicetree.dtb"
```

Unmount the SD card:
```bash
sync
umount "/media/${USER}/boot"
umount "/media/${USER}/rootfs"
```

## Determine the Host IP Address

Next, we need to determine what the IP address for the host machine is on the network, so that the board knows where to look for the root NFS.

Make sure that your host machine's Ethernet is connect and up and running. Then, extract the IP addresses of your host machine's Ethernet:
```bash
ifconfig eth0 | grep "inet addr" | sed -e 's/\s*\|inet addr:\|Bcast:.*//g'
```

This assumes that your machine only has one Ethernet port, and that it corresponds to the `eth0` interface. This may not be the case if you have a different setup, or more than one Etherent port. Run the command `ifconfig` which will display all network interfaces on the machine. Look for a ethernet interface that has `inet addr` set, and the number following this should be the IP address of your machine on that connection.

In any case, once you determine the IP address, put it an environment variable (this will be referenced later):
```bash
export HOST_IPADDR=<Host IP Address>
```

## Export the Filesystem on the Network Filesystem (NFS) Server

The configuration parameters for the NFS server are stored in `/etc/exports`. These tell the server which directories can be used as NFS, and what settings to configure for them (e.g. read/write vs readonly, etc.).

Add the root filesystem to the exports file:
```bash
sudo bash -c "cat << EOF >> /etc/exports

# Expose the Ubuntu core filesystem to the board
\"${SW_DIR}/ubuntu_14.04_corefs/\" 10.0.0.0/255.0.0.0(rw,sync,no_root_squash,no_subtree_check)
EOF"
```

The above commands assumes that your host computer and the board are directly connected, so it exposes the Ubuntu core filesystem on the `10.x.x.x` local subnet. If you have an alternate configuration, then change the IP address and subnet mask to the appropriate values. For example, if the board and your host machine are connected locally via switch or router, then accepted mask should be `192.168.0.0/255.255.0.0`. Otherwise, if they aren't on the same local network, you will need the exact IP addresses. For security reasons, it is wise to only expose the NFS to the board's exact IP address.

Notify the NFS server of the new filesystem and export it:
```bash
sudo exportfs -ra
sudo service nfs-kernel-server restart
```

## Boot the System

Make sure that the SD card is inserted into the Zedboard, and that the jumpers are in their proper settings. See [[Booting Linux from SD on the Zedboard|Booting-Linux-from-SD-on-the-Zedboard#boot-the-system]] for a review of the setup.

To boot with NFS, we need to inform the kernel of our desire to do so, and tell it where the NFS is located on the network. Thus, we need to update the kernel command line. Create the boot script for performing a root NFS boot:

[nfs_boot_template.script](https://github.com/bperez77/zynq_linux_wiki/blob/master/uboot_scripts/nfs_boot_template.script)
```bash
cat <<EOF > "${SW_DIR}/config/nfs_boot.script"
# Restore the environment variables to their defaults
env default -a

# Set the console and root filesystem we're going to use
setenv console 'ttyPS0,115200'
setenv root '/dev/nfs'

# Set the ip address for the host machine, and the path to the root filesystem on the host machine
setenv hostip "${HOST_IPADDR}"
setenv nfsdir "${SW_DIR}/filesystems/xillinux_corefs/"

# Set the kernel command line arguments for an NFS boot
setenv bootargs "console=\${console} ip=dhcp root=\${root} nfsroot=\${hostip}:\${nfsdir} rw earlyprintk ignore_loglevel nfsrootdebug"

# Save the environment into persistent storage, and reset
saveenv
reset
EOF
```

Connect to the Zedboard's serial console:
```bash
sudo minicom -D /dev/ttyACM0
```

On the Zedboard, press the PS-RST button (BTN7) to reset the system and begin the boot. Press any key to prevent automatic booting. Then, copy and paste the contents of the above file onto the U-Boot console. This will save this as the automatic boot configuration and reset. The system should then boot-up, and you should be dropped into a terminal with the filesystem as the NFS.

## Speeding Up The Boot Process

As you may have noticed, booting with NFS is significantly slower than a pure SD boot. This is mainly due to the fact that DHCP resolution takes a long time. This is especially true if the Zedboard isn't connected to a dedicated DHCP server (e.g. it is connected directly to your laptop). 

To speed up the boot-time, we can tell the kernel what the Zedboard's and host machine's (server's) IP addresses are. If we're on a local network, the IP addresses for both of these machines will almost always be static, so this method will work robustly enough. With the IP addresses specified, the kernel doesn't have to do DHCP resolution, so this will speed up the boot time greatly.

First, connect the Zedboard's Ethernet. Make that the `ip=dhcp` option is specified on the kernel command line. Then, connect to the Zedboard's serial console, and boot up the Zedboard:
```bash
sudo minicom -D /dev/ttyACM0
```

Once you're in the main shell, determine the Zedboard's IP address with `ifconfig`. You can either read out the address under the **eth0** interface, under **ip addr**, or you can parse it out with the command used before:
```bash
ifconfig eth0 | grep "inet addr" | sed -e 's/\s*\|inet addr:\|Bcast:.*//g'
```

In either case, we're going to assume the address is stored in the following environment variable on the host machine (this will be referenced later):
```bash
export ZEDBOARD_IPADDR=<Zedboard's IP Address>
```

Now, on the kernel command line, we need to change the arguments for the `ip=` option. We'll create a new boot script for this on the host machine:

[nfs_boot_staticip_template.script](https://github.com/bperez77/zynq_linux_wiki/blob/master/uboot_scripts/nfs_staticip_boot_template.script)
```bash
cat <<EOF > "${SW_DIR}/config/nfs_staticip_boot.script"
# Restore the environment variables to their defaults
env default -a

# Set the console and root filesystem we're going to use
setenv console 'ttyPS0,115200'
setenv root '/dev/nfs'

# Set the ip address for the host and client machines, and the path to the root filesystem on the host machine
setenv boardip "10.42.0.35"
setenv hostip "10.42.0.1"
setenv nfsdir "/home/bmperez/projects/smart_headlight//filesystems/xillinux_corefs/"

# Set the kernel command line arguments for an NFS boot
setenv bootargs "console=\${console} ip=\${boardip}:\${hostip} root=\${root} nfsroot=\${hostip}:\${nfsdir} rw earlyprintk ignore_loglevel nfsrootdebug"

# Save the environment into persistent storage, and reset
saveenv
reset
EOF
```

To boot in this configuration, copy and paste the contents of this file onto the U-Boot console. The boot time should now be faster.

## References

The instructions for setting up NFS were adapted from the Linux Config wiki - [Wiki Page](http://linuxconfig.org/how-to-configure-nfs-on-linux)

The solution to the NFS root hang at boot was found on the NVIDIA forums - [Forum](https://devtalk.nvidia.com/default/topic/781056/jetson-tk1-boot-from-nfs-system-hangs-up-during-services-boot/)


## Files

[nfs_boot_template.script](https://github.com/bperez77/zynq_linux_wiki/blob/master/uboot_scripts/nfs_boot_template.script) - Template U-Boot script for an NFS boot.

[nfs_boot_staticip_template.script](https://github.com/bperez77/zynq_linux_wiki/blob/master/uboot_scripts/nfs_staticip_boot_template.script) - Template U-Boot script for an NFS boot with static IP addresses.

[zynq_fsbl.elf](https://github.com/bperez77/zynq_linux_wiki/blob/master/boot_files/zynq_fsbl.elf) - Prebuilt FSBL generated from the steps on the wiki.

[u-boot.elf](https://github.com/bperez77/zynq_linux_wiki/blob/master/boot_files/u-boot.elf) - Prebuilt U-Boot binary from the zynq_uboot repostiory.

[boot.bin](https://github.com/bperez77/zynq_linux_wiki/blob/master/boot_files/boot.bin) - Prebuilt bootloader image, which is the result of running `bootgen` on the FSBL and U-Boot binaries.

[system.bit](https://github.com/bperez77/zynq_linux_wiki/blob/master/boot_files/system.bit) - "Empty" bitstream file for programming the FPGA.

[uImage](https://github.com/bperez77/zynq_linux_wiki/blob/master/boot_files/uImage) - Prebuilt Linux kernel image from this repository (zynq_linux).

[devicetree.dtb](https://github.com/bperez77/zynq_linux_wiki/blob/master/boot_files/devicetree.dtb) - Prebuilt device tree binary from this repository (zynq_linux).