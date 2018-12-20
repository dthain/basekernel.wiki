## How to Build Basekernel on Linux

Basekernel can be built on most Linux systems simply by running `make`.
However, to avoid potential system-dependent behavior changes, you will
want to use a cross-compiler. A cross-compiler is a compiler intended to
run on one system, but compile code for a different one. In this case,
your computer is the former system ("host"), and basekernel is the
latter system ("target").

The following script will build a suitable cross-compiler
for Basekernel in the `cross` subdirectory:

```
./build-cross-compiler.sh
```

This may take a long time to run, so go get a cup of coffee.
You only need to do this once before building basekernel.

Once the build is complete, add the cross compiler to your PATH:

```
export PATH="$PWD/cross/bin:$PATH"
```

Also change `Makefile.config` to point to the cross-compiler instead
of the default build of gcc.

And then build Basekernel itself:

```
make
```

## How to Build Basekernel on macOS

Although less tested, it is possible to build basekernel on macOS.
First build the cross-compiler in the instructions above and modify
Makefile.config to use the cross-compiler.

And also the `mkisofs` tool, which substitutes for `genisoimage`:

```
[port|brew] install cdrtools
```

Change `Makefile.config` from `export ISOGEN=genisoimage` to `export
ISOGEN=mkisofs`

Then build Basekernel as usual:

```
make
```

## Running Basekernel in a Virtual Machine

Once the build is complete, you should see a file `basekernel.iso`
which is a bootable CD-ROM image containing the boot program,
Basekernel itself, and a small number of sample programs.
You can browse the contents of this CD-ROM using any standard utility.

To execute the operating system, use a virtual machine technology
like VMWare, VirtualBox, or QEMU, and direct it to use that image.

For example, if you are using QEMU, this command-line should do it:

```
qemu-system-i386 -cdrom basekernel.iso
```

You should see something like this:

<img src=https://raw.githubusercontent.com/dthain/basekernel/master/screenshot.png align=center>

After some initial boot messages, you will see the kernel shell prompt.
This allows you to take some simple actions before running the first
user level program.  For example, read the boot messages to see
which atapi unit the cdrom is mounted on.  Then, use the <tt>mount</tt> command
to mount the cdrom filesystem on that unit:

<pre>
mount atapi 2 cdromfs
</pre>

Use the <tt>list</tt> command to examine the root directory:

<pre>
list /
</pre>

And use the <tt>run</tt> command to run a program:

<pre>
run /bin/saver.exe
</pre>

If you want to try it on a real machine, burn the CD-ROM image
to a physical disc and reboot the machine.  It may or may not work!

## Compatibility

Basekernel compilation on linux has been tested with the following compilers:  

| Compiler | Status                   |
|----------|--------------------------|
| GCC 4.7  | :heavy_check_mark: Works |
| GCC 5.4  | :heavy_check_mark: Works |
| GCC 6.3  | :heavy_check_mark: Works |
| GCC 7.1  | :heavy_check_mark: Works |
| GCC 8.2  | :heavy_check_mark: Works |

Basekernel has been tested with the following VM hypervisors:

| VM Package    | Status                      | Notes                                          |
|---------------|-----------------------------|------------------------------------------------|
| qemu          | :heavy_check_mark: Works    | No known issues                                |
| VirtualBox    | :warning: Works with issues | Mouse does not work, struct copies fail        |
| VMware Player | :x: [Fails](https://github.com/dthain/basekernel/issues/38)                   | No suitable video mode found at boot           