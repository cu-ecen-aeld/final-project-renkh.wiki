## Overview

The goal of this project is to create a Yocto image for the AAEON box that supports NVIDIA Jetson, ROS2 and has the ability to send local updates to the box using RAUC. The motivation for this project is to create a Linux distribution that supports NVIDIA L4T Tegra drivers which includes the kernel image, bootloader, and NVIDIA drivers without needing to install NVIDIA's provided SDK. Using Yocto, I can leverage the system features of Jetson AGX Xavier but also have the flexibility to add my own applications and send updates to the box. In short, I'm hoping to use this exercise to learn how to develop a Yocto image for "unsupported" hardware. The AAEON box is the closest hardware I have to running Jetson, but the goal is to get it working on Syslogic or NVIDIA Jetson AGX Xavier Developer Kit which is hard to come by.

![meta-layers](wiki/img/meta-layers.png)

## Target Build System

AAEON BOXER-8240AI - Embedded BOX PC with AGX Xavier. Link to the website https://www.aaeon.com/en/p/ai-embedded-box-pc-nvidia-jetson-agx-xavier-boxer-8240ai 

I am planning to enable all of the I/O ports.

## Open Source Projects Used

* https://github.com/OE4T/meta-tegra
* https://github.com/ros/meta-ros
* https://github.com/rauc/meta-rauc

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

N/A

## Shared Material

N/A

## Source Code Organization

Yocto Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-renkh

## Team project members:

Renat Khalikov - all