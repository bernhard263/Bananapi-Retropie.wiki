To install and run Retropie, the following components are needed:
* Mali kernel driver
* Mali binary driver
* A kernel version that is supported by the drivers

Here is the problem: If you install a newer kernel, you need updated versions of the kernel and binary drivers. You cannot just use the old drivers with the new kernel. The manufacturer of the Banana Pi A20 chip (Allwinner) has never released an updated version of these drivers. Part of the Mali kernel drivers (the kernel drivers) are open source and can be downloaded from ARM, however, they are incomplete. They need platform-specific code that must be supplied by the board manufacturer. Without this code, the drivers can be compiled, but will fail to work.

There has been some effort to [...]