### Digging Into Android Device Startup :

* Bootloader
* Linux kernel
* init
* Zygote 
* System Server
* Home Application




***


## Bootloader 

BootUp Sequence :

Program Counter is pointed to Reset Vector(Address in the ROM memory) --> which is Pointing to the ROM code

- Program Counter(PC) will directly point to the ROM code(a software which is flashed in the ROM memory)
- ROM code is the base code which will gets executed first at system startup

Functionality of ROM code
- configure memory
- configure CPU
- detect and load valid bootloader image then it will get invoked

bootstrap pin** --
** we have to configure 0 or 1 for a specific flag(need to discover) which will tell ROM where the bootloader is 

Bootloader resides in different memory
- Boot from Memory
  - XIP(Execute in place), NOR
  Code Shadowing
   - NAND, EMMC, UFS etc


***



![boot-se](https://github.com/mukraj91/Automotive-Learning/assets/39798684/fd1291fc-6d88-46d8-af30-04007e8d76ef)

![init](https://github.com/mukraj91/Automotive-Learning/assets/39798684/e38083bd-5f93-429b-9fc2-f38fc98b742f)

![zy](https://github.com/mukraj91/Automotive-Learning/assets/39798684/5a9aecfc-3b2e-40d6-80b7-faafa21d2c60)

![lunch](https://github.com/mukraj91/Automotive-Learning/assets/39798684/a5c5f7d0-81da-4fe9-8f01-195ce85622c3)

![bbot-comp](https://github.com/mukraj91/Automotive-Learning/assets/39798684/d5c1d1a1-a3df-4fb4-ac73-5d096d45b95d)


![cra](https://github.com/mukraj91/Automotive-Learning/assets/39798684/a01e6214-0616-4ca6-a6cc-75e113f623a2)


![hm-ac](https://github.com/mukraj91/Automotive-Learning/assets/39798684/366faa44-0165-4775-b077-08b622e275cf)









