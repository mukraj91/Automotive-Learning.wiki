### Digging Into Android Device Startup :


* Understanding of HW

* Bootloader
* Linux kernel
* init
* Zygote 
* System Server
* Home Application




***
### Understanding of HW 
Parts : 

* Data Sheet 
* Technical Reference Manual(TRM)
* BIOS
* SOC(System on chip)
* Bootloader
* DTSi 
* Interface(I2C, UART, GPIO, CAN, SPI)
* Peripherals Bring-up 


***

### Bootloader 

_BootUp Sequence :_

Program Counter is pointed to Reset Vector(Address in the ROM memory) --> which is Pointing to the ROM code

- Program Counter(PC) will directly point to the ROM code(a software which is flashed in the ROM memory)
- ROM code is the base code which will gets executed first at system startup

Functionality of ROM code
- configure memory
- configure CPU
- detect and load valid bootloader image then it will get invoked

Bootstrap pin  -->
we have to configure 0 or 1 for a specific flag(need to discover) which will tell ROM where the bootloader is 

Bootloader resides in different memory
- Boot from Memory
  - XIP(Execute in place), NOR
  Code Shadowing
   - NAND, EMMC, UFS etc

Note : 
- In case of NOR memory no need to copy bootloader into SRAM(Static Read Access Memory)
- In case of NAND, EMMC, UFS
  - It has to copy bootloader into SRAM(Static RAM)
  
Boot can happen from different peripherals
- Like Network/USB/UART

Once the bootloader will get loaded PC will point to bootloader images and it will start executing

Memory and there usages
1. ROM -> Boot ROM code
2. NOR(XIP) -> Boot loader execution
3. SRAM -> Boot loader execution
4. DRAM(Dynamic RAM) -> Kernel and other user process execution
5. NAND/EMMC/UFS/etc. -> To host boot loader and other images

Note: 
- SRAM is very fast compare to DRAM 
- DRAM is cheaper than SRAM
- SRAM is part of Soc
- NOR is a separate memory which is having XIP(Execute in place) capability, not all NOR memory have XIP capabilities.
- ROM is also a part of Soc


Bootloader can get executed in two stages

First Stage : 

1. When bootloader image hosted in XIP(NOR memory)
2. When bootloader can be accommodated in SRAM
     (after copying complete bootloader image from NAND, EMMC/UFS/etc memory if it get fitted within the size of SRAM)
  --> Bootloader will execute in first stage.

Two Stage : 

--> If bootloader is bigger in size compare to SRAM size then bootloader has to split into 2 stages
1.  Minimal bootloader which will first get loaded into SRAM
   --> minimal bootloader has to initialize DRAM 
   --> then the actual bootloader has to get loaded into DRAM 
   --> after that execution of bootloader will start from DRAM

So in 1st stage minimal bootloader will initialize the DRAM and then the actual bootloader will get loaded into DRAM
and in 2nd stage bootloader will start executing from DRAM.

**actual code of the bootloader has to be copied into DRAM 

Functions of Bootloader  
1. Initialize clock and memory
2. Locates and loads kernel images into DRAM (kernel image will get loaded into DRAM and will start executing)
3. Sets the boot argument
   e.g ACPI configuration, DTB configuration 
4. passes control to kernel image
Note : (ACPI configuration)Advanced Configuration and Power Interface is an open standard that operating systems can use to discover and configure computer hardware components, to perform power management, auto configuration, and status monitoring.

Note ACPI configuration, DTB configuration, Device tree configuration will be sent to kernel 

bootloader passes these information to the kernel.
kernel will use that information to identify different peripherals present in the system.

Kernel do's
- initialize peripherals like LCD, HDMI, Display etc
- mount root file system
once the root file system mounted kernel will get access to init binary
- Starts the first user space process init





Link:
https://source.android.com/docs/core/architecture/partitions/generic-boot


***



![boot-se](https://github.com/mukraj91/Automotive-Learning/assets/39798684/fd1291fc-6d88-46d8-af30-04007e8d76ef)

![init](https://github.com/mukraj91/Automotive-Learning/assets/39798684/e38083bd-5f93-429b-9fc2-f38fc98b742f)

![zy](https://github.com/mukraj91/Automotive-Learning/assets/39798684/5a9aecfc-3b2e-40d6-80b7-faafa21d2c60)

![lunch](https://github.com/mukraj91/Automotive-Learning/assets/39798684/a5c5f7d0-81da-4fe9-8f01-195ce85622c3)

![bbot-comp](https://github.com/mukraj91/Automotive-Learning/assets/39798684/d5c1d1a1-a3df-4fb4-ac73-5d096d45b95d)


![cra](https://github.com/mukraj91/Automotive-Learning/assets/39798684/a01e6214-0616-4ca6-a6cc-75e113f623a2)


![hm-ac](https://github.com/mukraj91/Automotive-Learning/assets/39798684/366faa44-0165-4775-b077-08b622e275cf)


### Bootloader in Hypervised environment
* first it loads dtb configurations i.e. sys_dtb and then ivi_dtb
* loads hyp binaries into memory[DRAM]
* loads sys_kernel and then loads ivi_kernel


### Android image Discussion : 

* DTB configuration 
* Device tree configuration
* What is Super image, and how super image working ?
* What is vbmeta image
* What is SRAM and DRAM 
* What is fstab? 
fstab contains filesystem information of the device. It is a configuration table designed to ease the burden of mounting and unmounting file systems to a machine. It is a set of rules used to control how different filesystems are treated each time they are introduced to a system. It can be viewed in this path **/etc/fstab**
* What is init_boot
before A13 boot.img contained generic RAMDISK along with GKI. A13 onwards now boot.img will only have gki and generic RAMDISK will be a separate
image by name init_boot.img. init_boot.img contains contains only first stage **init** and property file that contains timestamp information.
* What is vendor_boot.img
vendor_boot.img contains vendor h/w specific kernel configuration and vendor drivers.


* (Cold boot and Warm boot)





# Miscellaneous Concepts:

* System level work issue
* DTS Configuration
* Device tree
* Difference tools for debugging and profiling in android.

* dumpsys -> Tool runs on the device and dumps interesting information about the status of system services.
   https://android.googlesource.com/platform/docs/source.android.com/+/76b1a6f/src/tech/input/dumpsys.md
* coredump -> A [core dump](https://en.wikipedia.org/wiki/Core_dump) is a file containing a process's address space (memory) when the process terminates unexpectedly.https://wiki.archlinux.org/title/Core_dump
* logcat -> Android framwork log 
* adb -> Connect console 
* gdb
* dmesg -> Kernel log 
* jtag debugging 
* systrace -> The systrace tool helps analyze the performance of your application by capturing and displaying execution times of your applications processes and other Android system processes
 https://stuff.mit.edu/afs/sipb/project/android/docs/tools/help/systrace.html
* watchdog -> https://linuxhint.com/linux-kernel-watchdog-explained/
* Thread c++ print odd & even. https://gist.github.com/jmurudi/7a2fc49e855cb0b308d19f277c7e12b7

* Linker file 
https://medium.com/@mkklyci/an-introduction-to-linker-files-crafting-your-own-for-embedded-projects-60ad17193229

What is a kernel panic?
A kernel panic is one of several Linux boot issues
Tt is a situation when the kernel can't load properly and therefore the system fails to boot.

