## Overview
_basekernel.iso_ is the disk image that is booted onto a virtual machine to run Basekernel. To build it, the Makefile in the root directory builds and combines the library, user programs, and kernel image.

## Building the Library
The root Makefile first runs make inside the library subdirectory. In the library's Makefile, all of the .c files are compiled into object files. Then, the library object files are archived into one archive file, _baselib.a_. An archive file is basically a file built from one or more object files and their metadata. Archive files are portable and compressible.(https://en.wikipedia.org/wiki/Archive_file).

Another object file called _user-start.o_ is also compiled in the library Makefile. _user-start.o_ is the starting point for all user programs.

## Building User Programs 
After the library is built, the root Makefile calls make for the Makefile inside the user directory. This Makefile compiles and builds the user programs into executables linked with _baselib.a_ and _user-start.o_.

## Building basekernel.img
The root Makefile will then run make inside of the kernel directory to build _basekernel.img_. In this Makefile, all of the .c and .S files are compiled into object files. Then, _bootblock.elf_ is made by running `ld` on _bootblock.o_. From _bootblock.elf_, the binary _bootblock_ is made. _bootblock_ is the code the BIOS will use to load basekernel into memory and start running it. _kernel.elf_ is made by running `ld` on all of the kernel object files (all of the other object files besides _bootblock.o_). Then, from _kernel.elf_, the binary _kernel_ is made. _kernel_ contains the majority of the Operating System code. Finally, _bootblock_ and _kernel_ are concatenated together to form _basekernel.img_. Zeros are added at the end of _basekernel.img_ to make the file 1474560 lines.

## Putting It All Together
After the library, user programs and _basekernel.img_ are built, the root Makefile then starts to put everything together. First, the Makefile creates _image_, _image/boot_ and _image/bin_ directories. Then, it copies the _kernel/basekernel.img_ into the _image/boot_ directory. After this, it copies all of the user programs into the _image/bin_ directory.

Then, using a program like genisoimage (the default for Basekernel), basekernel.iso is created from the image directory. genisoimage "takes a snapshot of a given directory tree, and generates a binary image which will correspond to an ISO9660 and/or HFS filesystem when written to a block device".(https://linux.die.net/man/1/genisoimage) After basekernel.iso is created, you are ready to boot Baskernel on a virtual machine.