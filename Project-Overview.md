## Overview

The goal of this project is to create a Yocto image for the AAEON box that supports NVIDIA Jetson. The motivation for this project is to create a Linux distribution that supports NVIDIA L4T Tegra drivers which includes the kernel image, bootloader, and NVIDIA drivers without needing to install NVIDIA's provided SDK. Using Yocto, I can get the customization and flexibility to have full control of the build process, integration with larger Yocto ecosystem to add packages like meta-ros and meta-rauc, as well as having a well-defined system that is easily up-gradable and maintainable. In short, I'm hoping to use this exercise to learn how to develop a Yocto image for "unsupported" hardware. The AAEON box is the closest hardware I have to running Jetson, but the goal is to get it working on Syslogic or NVIDIA Jetson AGX Xavier Developer Kit which is hard to come by.

![meta-layers.png](https://github.com/cu-ecen-aeld/final-project-renkh/blob/master/img/meta-layers.png)

## Target Build System

Yocto

## Hardware Platform

AAEON BOXER-8240AI - Embedded BOX PC with AGX Xavier. Link to the website https://www.aaeon.com/en/p/ai-embedded-box-pc-nvidia-jetson-agx-xavier-boxer-8240ai 

Supports:
* 512-core Volta GPU with Tensor Cores
* RJ-45 x 4 for PoE (802.11af, total 60W)
* DB-9 x 1 for RS-232/422/485, CANBUS x 1
* 40-pin header, Mic in and Line out
* M.2 E key, M key and SATA storage

meta-tegra layer does not support the AAEON box so tweaks to the BSP layer is required. I am targeting the **mickeldore** release branch with [L4T R35.3.1/JetPack 5.1.1](https://github.com/OE4T/meta-tegra/wiki/JetPack-5.1.1-L4T-R35.3.1-Notes) for this project.

I am planning to support this board by using the **mickeldore** release branch and tweaking the BSP layers to support AAEON. This support is possible because AAEON is similar to the supported boards like **Jetson AGX Xavier development kit**. In addition to that, the AAEON box also:

* supports NVIDIA AGX Xavier - which is one of the supported releases for **mickeldore** branch. 
* has a 8-core ARM v8.2 64bit CPU
* has a 512-core Volta GPU with Tensor Cores
* similar I/O interfaces and ports
* software support for NVIDIA Jetpack 4.5 and above

## Open Source Projects Used

* https://github.com/OE4T/meta-tegra

## Previously Discussed Assignments

* Assignment 2: Cross compiler
* Assignment 3 part 2: Using crosscompile toolchain
* Assignment 6 part 2: Yocto environment bring up
* Assignment 7 part 2: Yocto Kernel Driver Builds

## Previously Discussed Content

* System Programming
* * Linux filesystems
* * Processes and threads 
* * Users and groups
* * Error handling
* * Logging and syslog
* Processes
* * Process management
* * Daemons
* Basics of embedded linux
* Introduction to device drivers
* Introduction to kernel modules
* Introduction to Yocto
* Kernel debugging

## New Content

Updating the kernel and the bootloader

One of the bigger challenges with the meta-tegra layer will be updating the device across different release branches. The process requires reflashing the bootloader between new releases of L4T because of various inter-dependencies between the bootloader, the kernel, and library components. Because of this, partitioning of the device is likely and is not easily supported by RAUC without some work. One major downside to this is breaking the A/B update mechanism of RAUC. There is a brief period of time when reflashing the device, that a sudden power cut or loss of data can cause the device to "brick" or be left in an unknown state. I will not be solving that in this project but will use this as a learning opportunity to document good strategies and any possible pitfalls.

## Shared Material

N/A

## Source Code Organization

Link to the final project: https://github.com/cu-ecen-aeld/final-project-renkh

Link to the Schedule page: https://github.com/users/renkh/projects/1/views/1?groupedBy%5BcolumnId%5D=45831270

## Team project members:

Renat Khalikov - all

## Future Work
Adding meta-ros and meta-rauc layers.