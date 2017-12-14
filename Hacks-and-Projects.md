## Hacks, Projects, and Other Ideas

Now that you have the code running, here is a whole raft of ideas to
try, starting some single-line code changes to more elaborate projects:

* Modify main.c to display a custom startup message to welcome the user.

* Tweak console.c to display things in a color of your choosing.

* Examine the rtc.c module, and write a little code in main.c
that will display a real-time clock.

* Modify the infinite loop in main.c to display a kernel command
prompt, and read some commands from the user to do things like 
show system statistics, display the current time, reboot, etc.

* Add some functions for drawing lines and shapes to graphics.c, and then use
in main.c to make an interesting status display for your operating system.

* Modify the console code so that it scrolls the display up when you
reach the bottom, rather than clearing and starting over.

* Try writing to an address somewhere into the (unmapped) user address space
above 0x80000000.  Notice how you get a page fault, and the system halts?
Modify the page fault handler to automatically allocate a fresh memory page
and map it into the process each time this happens.

* Implement proper memory resource management.  Create some system calls
that allow each process to request/release memory in an orderly manner,
and map it into the process in a suitable location.  Establish a policy
for how many pages each process can get, and what happens when memory
is exhausted.

* Write some easily-recognizable data to a file, then mount it as a virtual disk
image in your virtual machine of choice.  Use the ATA driver to load and
display the raw data on the virtual disk.

* Write a read-write driver for a Unix-style filesystem with proper inodes
and directory entries.  Copy data from your CDROM filesystem into the Unix
filesystem, which you can now save across boot sessions.

* Implement loadable programs.  Using either a filesystem or just a raw disk
image file, load a user-level program compiled outside the kernel,
and execute it.  The simplest way is to compile straight to binary format
with a load address of 0x80000000, and then fall through process_switch().
A more sophisticated way is to create an A.OUT or ELF format executable,
and then write the code to load that into the kernel.

* Create a display system for multiple processes.  Building on the bitmapped
graphics module, create a set of virtual displays that allow each process
to display independently without interfering with each other.

* Port the system to 64-bit mode.  Start by modifying kernelcore.S to make
a second jump from 32 to 64 bit mode, then update all of the types and
kernel structures to accommodate the new mode.

* Create a driver for the PCI bus, which enumerates all devices and their configurations.

* Create an AHCI driver for SATA disks.

* Create an OHCI or EHCI driver for USB devices.
