# SimpleFS

A small educational file system in C, stored in a single 256 KiB disk image.
Term project for the CSE321 (Operating Systems) lab, Summer 2026, Group 10.

It has two command-line programs:

- **`simplefs_builder`** creates and formats an empty image.
- **`simplefs_adder`** copies a file from the current directory into the image's root directory.

## Build

Requires a C11 compiler.

```sh
gcc -Wall -Wextra -std=c11 simplefs_builder.c -o simplefs_builder
gcc -Wall -Wextra -std=c11 simplefs_adder.c -o simplefs_adder
```

## Usage

```console
$ ./simplefs_builder --image disk.img
SimpleFS image created successfully: disk.img

$ ./simplefs_adder --input disk.img --file test1.txt
test1.txt added successfully to disk.img
```

Running the builder on an existing image overwrites it.

There is no read command, so use `xxd` to inspect the image:

```sh
xxd -s 4096  -l 8   disk.img   # inode bitmap
xxd -s 8192  -l 8   disk.img   # data bitmap
xxd -s 16384 -l 256 disk.img   # root directory entries
xxd -s 20480 -l 64  disk.img   # block 5: contents of the first file added
```

## Disk layout

The image has 64 blocks of 4096 bytes.

| Block | Contents |
|-------|----------|
| 0 | Superblock: magic number (`0x53465331`) and layout metadata |
| 1 | Inode bitmap |
| 2 | Data bitmap |
| 3 | Inode table: 32 inodes of 128 bytes |
| 4–63 | Data region: 60 blocks, with block 4 holding the root directory |

Each inode stores a type, link count, size and three direct block pointers.
Each directory entry is 64 bytes: inode number, type and name.

## How adding a file works

1. Check the image's magic number, and the source file's size and name length.
2. Reject the file if its name is already in the root directory.
3. Find the first free inode and the first free data blocks (first-fit).
4. Copy the contents, padding the last block with zeros.
5. Write the inode, both bitmaps and the directory entry, then grow the root directory's size by 64 bytes.

## Error handling

Each of these prints a message and exits with status 1:

| Case | Message |
|------|---------|
| Duplicate name | `Error: file already exists in SimpleFS.` |
| File over 12,288 bytes | `Error: file is too large for SimpleFS.` |
| Name over 58 characters | `Error: file name is too long for SimpleFS.` |
| Missing source file | `Error: source file not found.` |
| Missing image | `Error: file-system image not found.` |

## Limitations

- Up to 31 files, each at most 12,288 bytes (three direct blocks).
- One flat root directory, with no subdirectories.
- No reading back, deleting or renaming files.
- No links, permissions, journaling, checksums or mounting.

## Files

| File | Purpose |
|------|---------|
| `simplefs.h` | On-disk structures and constants |
| `simplefs_builder.c` | Image formatter |
| `simplefs_adder.c` | File adder |
| `test1.txt`, `test2.txt`, `test3.txt` | Sample input files |

## Authors

- **Shibly Nomany Khan**: `simplefs_builder.c`
- **Sudip Saha**: `simplefs_adder.c`

The header, program skeletons and specification were provided by the course.
