# Introduction

This document is an alternative to the current official instruction of installing AOSC OS.

# Overview

We take several steps:

- Create a Bootable USB Drive
- Boot the Machine with the USB Drive
- Get OS-Install
- Use OS-Install to Install a Variant of AOSC OS

# Step 1: Create a Bootable USB Drive

You need a running OS before everything. It can be Linux, Mac OS X, Windows, or something else (e.g. FreeBSD). This manual supposes that you are running Linux already.

Download a small Linux system image ("Live CD image ISO"). If you do not have a specific choice in mind already, you may want [Gentoo Live CD](https://gentoo.org/downloads/) or [GParted Live](https://gparted.org/livecd.php). The Gentoo Live CD image is medium-sized, and contains necessary tools to install AOSC OS. GParted Live is larger by about 50%, but offers a graphical interface which allows better experience when editing partitions.

Insert the USB drive into your machine. The device will be noticed by the running OS. Use `lsblk` command to get the device path (e.g. `/dev/sdb`) of the USB drive.

Suppose that the Live CD image has been downloaded to the current working directory and is named `LiveCD.iso`. Use `sudo dd if=LiveCD.iso of=/dev/sdb bs=4M status=progress` to burn the disk image to the USB drive. Remember to replace `/dev/sdb` to the actual path of your USB drive.

If the command above does not produce any error, you may continue.

If you prefer to install AOSC OS on a new partition instead of overriding the existing OS, it is easier to do it now than later.

# Step 2: Boot the Machine with the USB Drive

Restart you computer. Find a way to boot from the USB drive.

If you are using a modern PC, generally, pressing F12 when the manufacturer logo appears on the screen will lead you to the boot options selection menu. Select the USB drive as the boot device.

Soon, after some logs on the screen, you will see a terminal.

# Step 3: Get OS-Install

Suppose that you are automatically logged in as `root`. If not, run `sudo su` to become `root`.

As root, run:

```shell
curl https://neruthes.xyz/os-install/install.sh | sh
```

Soon you will see a hint message on the screen. You may also read it again by executing `cat ~/README.md`.

# Step 4: Use OS-Install to Install a Variant of AOSC OS

This is the last chance to configure partitions if you did not do it at Step 1. OS-Install cannot handle partitioning for you. You have to manage partitions with `fdisk` or `parted`.

Now run:

```shell
os-install
```

You will enter an interactive program.

OS-Install will ask you whether you need to manage partitions. Answer `n`.

OS-Install will ask you to select a boot mode. Modern devices use EFI mode. If you do not know what BIOS is, select EFI by answering `1`.

OS-Install will ask you which partition to install at. Specify the partition you want.

OS-Install will ask you where to install bootloader. If using EFI mode, you should select a partition. If using BIOS mode, you should select the disk which the partition is located at.

OS-Install will ask you whether you need to download the system tarball now. Answer `y`.

OS-Install will ask you to select a variant. Read https://aosc.io/downloads/ to make a decision.

OS-Install will ask you to select an architecture. If you are using a modern PC, you should select `amd64`.

OS-Install will ask you to select a mirror. You may choose your nearest mirror, according to your knowledge in geography.

OS-Install will ask you to give your full name, username, and password.

OS-Install will ask you to name the computer by giving it a hostname.

The installation wizard has completed. You may restart your computer to boot into AOSC OS.