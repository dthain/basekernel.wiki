Basekernel has a filesystem abstraction and simple linux-like filesystem implementation called `kevinfs`

## The filesystem interface

### Universal structs (fs.h)

This is what all external code refers to when working with filesystems:

|Name | Details|
|-------------| ----- |
| `fs` | the top-level entry for a type of filesystem, which is used for initializing or mounting a filesystem|
| `fs_volume` | an instance of a mounted filesystem |
| `fs_dirent` | an instance of a record on a volume |
| `fs_file` | a pointer to a dirent with additional location and state information for reading and writing|

So, within kernel code, a file operation might look like:

    int unit_no = 0;
    char buffer[1000];
    const struct fs *filesystem_type = fs_get("fs_name");
    struct fs_volume *v = fs_volume_mount(filesystem_type, unit_no);
    struct fs_dirent *root = fs_volume_root(v);
    struct fs_dirent *d = fs_dirent_namei("/EXAMPLE.TXT")
    struct file *f = fs_file_open(d, FS_FILE_READ);
    while(fs_file_read(f, buffer, 1000) > 0)
      // do something with read text
    fs_close(f);

### Internal structs (fs.c)

|Name | Details|
|-------------| ----- |
| `fs_block_map` | the "location" when iterating through a file; a property of `fs_file` |

### Implementation-only structs (fs_ops.h)

Only modules implementing a filesystem should care about these:

|Name | Details|
|-------------| ----- |
| `fs_volume_ops` | everything that can be done to a volume (unmount, get root) |
| `fs_dirent_ops` | everything that can be done to a dirent (make dir/file, read block, write block, unlink, link, readdir, open, close, resize) |

### Abstracted functionality (fs.c)

Reading and writing is not directly implemented by individual filesystems; they are compositions of individual block implementations by those filesystems:

- `fs_file_read` uses a dirent's `read_block` in conjunction with `fs_block_map` info.
- `fs_file_write` is similar to `fs_file_read`, but also uses a dirent's `resize` when more blocks are needed.

## Creating a filesystem implementation

A filesystem implementation should include "fs_ops.h" needs three basic things:

- A declaration of `fs_volume_ops` with pointers to the correct functions
- A declaration of `fs_dirent_ops` with pointers to the correct functions
- A function that creates an `fs` struct and registers it with the global filesystem directory using `fs_register()`

Then, you should call the last function in `main.c` to make sure that the filesystem definition is registered on startup. (We should really have a macro that does this automatically without)

Structs `fs_dirent` and `fs_volume` have `void*` fields called `private_data` that can remember data important to the implementation itself.

## User-level filesystem interface

Users can mount filesystems as a name and switch between them using `chdir()`

### Current syscalls (syscall_handler.c)

This is the current interface for user-level programs

|Name | Details|
|-------------| ----- |
| `open` | gets a file, or opens a new one if it doesn't exist, and returns a file pointer |
| `close` | deallocates a file pointer |
| `mount` | mounts a device as a certain type of filesystem and assigns it a name |
| `read` | reads a specified number of bytes to a buffer |
| `write` | writes a specified number of bytes to a buffer |
| `chdir` | changes the current directory |

Right now, `chdir` is used to specify the context of the file-based syscalls (open, close, read, write), and those syscalls do not take a full filename with a device name, i.e. `C:/filename`.

There are plenty more things we need to include, but this is enough for basic demo purposes.

### Relevant process properties (process.h)

|Name | Details|
|-------------| ----- |
| `fdtable` | an array of `file` pointers by fd (the array indices)|
| `mounts` | a list of device names and the volume it is referring to|
| `cwd` | the current working directory for the process |

## kevinfs

A very simple inode-like filesystem implementation. The original implementation included guards for atomic transactions, but if we move forward with that, this would fit best in the abstract implementation (`fs.c`), not each specific driver.

Anyway, the way it works:

### Disk structure

|| Superblock || inode bitmap || inodes || free block bitmap || free blocks

When a partition is formatted, the superblock is a constant size, and the ratio of each sector size is determined based on an average file size of 4KB. The `kevinfs_superblock` contains the location of the start of each sector, plus some metadata (number of blocks and inodes). All the bitmaps are zeroed out. Finally, an empty directory is initialized.

### Inodes (kevinfs.h)

The struct `kevinfs_inode` is pretty straightforward:

    struct kevinfs_inode {
        uint32_t inode_number;

        uint32_t is_directory;
        uint32_t sz;
        uint32_t link_count;

        uint32_t direct_addresses[FS_INODE_MAXBLOCKS];
        uint32_t direct_addresses_len;
    };

There is no indirect addressing, which will definitely be necessary if we want larger filesizes. Right now the max number of blocks is 10, and the block size is 512B...so...5KB file sizes.

This struct is what is actually written to disk about a file.

### Directories (kevinfs.c)

There are two structures: `kevinfs_dir_record` and `kevinfs_dir_record_list`. The former is what is actually written to disk for a directory, the latter is a wrapper that helps with a few things, which will be clear in a bit. Entries in a directory are stored in alphabetical order, yet on disk new records are appended to the end of the file. This means that a limited amount of blocks need to be rewritten during directory operations. `kevinfs_dir_record_list` not only has the head of a linked list of directory entries, but a hashmap of changed files so that it's easy on write to identify the few blocks that need to be changed.

### Dirents and Volumes (kevinfs.c)

In `kevinfs`, `kevinfs_dirent` and `kevinfs_volume` are wrappers for the aforementioned data structures (`kevinfs_inode` and `kevinfs_superblock`, respectively). The purpose of these structures is to provide additional context that shouldn't written to disk. For `kevinfs_dirent`, that is the `kevinfs_volume` that it is a part of, and for `kevinfs_volume`, it is the root inode number and the device that it represents.

### Ata interface (kevinfs_ata)

Where the actual disk-writing happens. This was useful when `kevinfs` was transactional, but it seems like it could be consolidated into `kevinfs`, turned into a helper library, or a bit of both. The operations are reading/writing blocks, writing the `kevinfs_superblock` to disk or reading one, and performing bit operations on bitmaps.

## What can be done?

- Device structs instead of unit numbers.
- Creation of "KObjects" for processes to point to, which can be files, devices, or other things.
- User-level programs that take arguments (copy argument1 to argument2).
- More rigorous testing.
- Better way to specify fs registration on startup without having to change `main.c`.

## Other notes

`cdromfs`, though it stores filenames on disk as all capital letters, appears to have lowercase filenames from a user's perspective.  It matches lowercase filenames with uppercase ones on lookups, and makes uppercase files lowercase on read_dirs.

## Relevant examples

See programs: write.c, copy.c