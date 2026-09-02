# The Sleuth Kit (TSK) --- Complete CLI Forensics Guide

> A practical command-line guide to The Sleuth Kit (TSK), organized by
> forensic layer and focused on disk-image investigation.

------------------------------------------------------------------------

## Table of Contents

1.  [What is TSK?](#what-is-tsk)
2.  [The TSK Layer Model](#the-tsk-layer-model)
3.  [Basic Investigation Workflow](#basic-investigation-workflow)
4.  [1. Media / Volume Management](#1-media--volume-management)
5.  [2. Image File Layer](#2-image-file-layer)
6.  [3. File System Layer](#3-file-system-layer)
7.  [4. File Name Layer](#4-file-name-layer)
8.  [5. Metadata Layer](#5-metadata-layer)
9.  [6. Data Unit / Content Layer](#6-data-unit--content-layer)
10. [7. File System Journal](#7-file-system-journal)
11. [Important TSK Concepts](#important-tsk-concepts)
12. [Offsets --- The Most Important
    Concept](#offsets--the-most-important-concept)
13. [Complete NTFS Investigation
    Example](#complete-ntfs-investigation-example)
14. [Deleted File Investigation](#deleted-file-investigation)
15. [File Carving Workflow](#file-carving-workflow)
16. [Useful Command Options](#useful-command-options)
17. [Command Cheat Sheet](#command-cheat-sheet)
18. [Common Mistakes](#common-mistakes)
19. [Learning Path](#learning-path)

------------------------------------------------------------------------

# What is TSK?

**The Sleuth Kit (TSK)** is an open-source collection of command-line
digital forensics tools.

TSK can be used to investigate:

-   Disk images
-   Partitions
-   File systems
-   Files and directories
-   File metadata
-   Deleted files
-   Unallocated space
-   Data units / blocks / clusters
-   File-system journals

Common image formats include:

``` text
RAW / DD
E01
AFF
VHD / VMDK
```

TSK is commonly used as the command-line foundation behind forensic
workflows and tools such as Autopsy.

------------------------------------------------------------------------

# The TSK Layer Model

The easiest way to understand TSK is to think in layers.

``` text
                    DISK IMAGE
                        |
                        v
             +----------------------+
             | 1. Volume System     |
             |    mmls / mmstat      |
             +----------------------+
                        |
                        v
             +----------------------+
             | 2. Image File        |
             |    img_stat / img_cat|
             +----------------------+
                        |
                        v
             +----------------------+
             | 3. File System       |
             |    fsstat            |
             +----------------------+
                        |
                        v
             +----------------------+
             | 4. File Name         |
             |    fls / ffind       |
             +----------------------+
                        |
                        v
             +----------------------+
             | 5. Metadata          |
             |    istat / icat      |
             |    ils / ifind       |
             +----------------------+
                        |
                        v
             +----------------------+
             | 6. Data Units        |
             |    blkcat / blkls    |
             |    blkstat / blkcalc  |
             +----------------------+
                        |
                        v
             +----------------------+
             | 7. Journal           |
             |    jls / jcat        |
             +----------------------+
```

## The most important mental model

``` text
Partition
   |
   v
File System
   |
   +---- File Name
   |
   +---- Metadata
             |
             v
          Data Units
             |
             v
         Actual Bytes
```

Remember:

> **Metadata tells you about the file and where its data is. Data units
> contain the actual bytes.**

------------------------------------------------------------------------

# Basic Investigation Workflow

A typical TSK investigation looks like this:

``` text
1. Identify the image
        |
        v
2. Identify partitions
        |
        v
3. Identify the filesystem
        |
        v
4. List files/directories
        |
        v
5. Identify file metadata
        |
        v
6. Examine metadata
        |
        v
7. Extract file content
        |
        v
8. Investigate deleted/unallocated data
        |
        v
9. Examine journal if relevant
```

Typical commands:

``` bash
img_stat image.dd
mmls image.dd
fsstat -o <offset> image.dd
fls -o <offset> image.dd
istat -o <offset> image.dd <metadata_address>
icat -o <offset> image.dd <metadata_address>
blkls -o <offset> image.dd
```

------------------------------------------------------------------------

# 1. Media / Volume Management

This layer deals with **partitions** and the partitioning scheme.

Main commands:

``` text
mmls
mmstat
mmcat
```

------------------------------------------------------------------------

## mmls

### Purpose

`mmls` displays the partition layout of a disk image.

``` bash
mmls image.dd
```

Example:

``` text
DOS Partition Table
Offset Sector: 0

Slot    Start       End         Length
00:     0000000000  0000002047  0000002048
01:     0000002048  0000206847  0000204800
02:     0000206848  0000409599  0000202752
```

The important value is usually:

``` text
Start
```

If a partition starts at sector:

``` text
2048
```

and each sector is:

``` text
512 bytes
```

then the partition byte offset is:

``` text
2048 × 512 = 1,048,576 bytes
```

TSK's `-o` option normally expects the offset in **sectors**, so you
would use:

``` bash
fsstat -o 2048 image.dd
```

### Remember

``` text
mmls = Where are the partitions?
```

------------------------------------------------------------------------

## mmstat

### Purpose

Displays information about the partition/media management system.

``` bash
mmstat image.dd
```

Example:

``` text
dos
```

Possible partition systems include:

``` text
dos
gpt
mac
sun
```

### Remember

``` text
mmstat = What partition system is being used?
```

------------------------------------------------------------------------

## mmcat

### Purpose

Extracts data from a partition/media-management structure.

General form:

``` bash
mmcat image.dd <partition_number>
```

It can be useful when you want the raw contents associated with a
particular partition.

### Remember

``` text
mmcat = CAT data from a media/partition
```

------------------------------------------------------------------------

# 2. Image File Layer

Main commands:

``` text
img_stat
img_cat
```

------------------------------------------------------------------------

## img_stat

### Purpose

Displays information about the forensic image.

``` bash
img_stat image.dd
```

Example:

``` text
Image Type: raw
Size in bytes: 10737418240
```

It helps answer:

-   What type of image is this?
-   How large is it?
-   What image format is being used?

### Remember

``` text
img_stat = information about the image
```

------------------------------------------------------------------------

## img_cat

### Purpose

Outputs the raw contents of an image.

``` bash
img_cat image.dd
```

Usually you would redirect the output:

``` bash
img_cat image.dd > copy.dd
```

### Remember

``` text
img_cat = CAT the image contents
```

------------------------------------------------------------------------

# 3. File System Layer

Main command:

``` text
fsstat
```

------------------------------------------------------------------------

## fsstat

### Purpose

Displays detailed information about the file system.

``` bash
fsstat -o 2048 image.dd
```

For NTFS, it can provide information such as:

``` text
File System Type: NTFS
Cluster Size: 4096
MFT Range:
...
```

For EXT4, it can show filesystem structures such as:

``` text
Block Size
Inode Size
Inode Count
Block Count
```

### Why is this important?

Before analyzing files, you need to know how the filesystem is
organized.

### Remember

``` text
fsstat = How is the filesystem organized?
```

------------------------------------------------------------------------

# 4. File Name Layer

Main commands:

``` text
fls
ffind
```

------------------------------------------------------------------------

## fls

### Purpose

Lists files and directories.

``` bash
fls -o 2048 image.dd
```

Example:

``` text
d/d  5:  Documents
d/d  6:  Pictures
r/r  12: report.docx
r/r  13: photo.jpg
```

The number:

``` text
12
```

is associated with the file's metadata structure.

Depending on the filesystem, this could represent an inode or an NTFS
MFT entry.

------------------------------------------------------------------------

## Recursive listing

``` bash
fls -r -o 2048 image.dd
```

`-r` recursively lists directories.

------------------------------------------------------------------------

## Deleted files

``` bash
fls -d -o 2048 image.dd
```

`-d` shows deleted entries.

A useful approach is:

``` bash
fls -r -d -o 2048 image.dd
```

### Remember

``` text
fls = Find/List file names
```

------------------------------------------------------------------------

## ffind

### Purpose

Finds the file name associated with a metadata address.

General form:

``` bash
ffind -o 2048 image.dd <metadata_address>
```

Example:

``` bash
ffind -o 2048 image.dd 12
```

Possible result:

``` text
/Documents/report.docx
```

Conceptually:

``` text
Metadata address
       |
       v
     ffind
       |
       v
    File name
```

### Remember

``` text
ffind = metadata -> filename
```

------------------------------------------------------------------------

# 5. Metadata Layer

Main commands:

``` text
icat
ils
istat
ifind
```

------------------------------------------------------------------------

# What is metadata?

Metadata is information that describes a file and its location.

Examples:

### NTFS

``` text
MFT entry
```

### EXT4

``` text
inode
```

Metadata can contain information such as:

-   File size
-   Timestamps
-   File type
-   Allocation status
-   Pointers/runs to file data

Important:

> The metadata structure is not necessarily the file's actual content.

Think:

``` text
MFT entry / inode
       |
       +---- file name
       +---- timestamps
       +---- size
       +---- where data is stored
```

Then:

``` text
Data units
       |
       +---- actual file bytes
```

------------------------------------------------------------------------

# istat

### Purpose

Displays detailed information about a metadata structure.

``` bash
istat -o 2048 image.dd 12
```

Example conceptually:

``` text
Metadata Address: 12
Allocated
File Type: Regular
Size: 8192
Created:
Modified:
Accessed:
...
Data Runs:
100-101
```

The exact output depends on the filesystem and TSK version.

### Remember

``` text
istat = Information about metadata
```

------------------------------------------------------------------------

# icat

### Purpose

Extracts the contents associated with a metadata address.

``` bash
icat -o 2048 image.dd 12 > recovered.docx
```

Conceptually:

``` text
MFT entry / inode
        |
        v
       icat
        |
        v
Actual file content
```

If the metadata address belongs to a text file:

``` bash
icat image.dd 12
```

might print:

``` text
Hello World
This is evidence.
```

For a binary file, redirect it:

``` bash
icat image.dd 12 > recovered.jpg
```

### Remember

``` text
icat = metadata address -> file content
```

------------------------------------------------------------------------

# ils

### Purpose

Lists metadata structures.

``` bash
ils -o 2048 image.dd
```

This is useful when investigating metadata structures and allocation
status.

### Remember

``` text
ils = list metadata
```

------------------------------------------------------------------------

# ifind

### Purpose

Finds metadata associated with a specific data unit or other filesystem
object, depending on the mode used.

General concept:

``` text
Data unit / filesystem object
            |
            v
          ifind
            |
            v
     Metadata address
```

Example forms depend on the filesystem and the type of object being
investigated.

### Remember

``` text
ifind = find metadata
```

------------------------------------------------------------------------

# 6. Data Unit / Content Layer

Main commands:

``` text
blkcat
blkls
blkstat
blkcalc
```

This is the layer that often causes confusion.

------------------------------------------------------------------------

# What is a Data Unit?

A **data unit** is a storage unit used by a filesystem.

Examples:

``` text
NTFS  -> cluster
FAT   -> cluster
EXT4  -> block
```

Example:

``` text
Cluster size = 4096 bytes
```

Then:

``` text
Cluster 100 = 4096 bytes
Cluster 101 = 4096 bytes
Cluster 102 = 4096 bytes
```

A file can use multiple data units.

Example:

``` text
report.txt
   |
   +---- Cluster 100
   +---- Cluster 101
   +---- Cluster 102
```

------------------------------------------------------------------------

# Metadata vs Data Units

This distinction is extremely important.

``` text
             FILE
               |
        +------+------+
        |             |
    Metadata        Content
        |             |
      MFT/inode     Clusters
        |             |
        |          actual bytes
        |
        +-- size
        +-- timestamps
        +-- allocation
        +-- location
```

### Simple rule

``` text
Metadata = information about the file

Data units = actual bytes of the file
```

------------------------------------------------------------------------

# blkcat

### Purpose

Displays the contents of a specific data unit/block.

General form:

``` bash
blkcat image.dd <block_number>
```

Example:

``` bash
blkcat image.dd 100
```

Conceptually:

``` text
Block 100
   |
   v
blkcat
   |
   v
raw bytes from Block 100
```

You can redirect it:

``` bash
blkcat image.dd 100 > block100.bin
```

### Remember

``` text
blkcat = show one specific block/data unit
```

------------------------------------------------------------------------

# blkls

### Purpose

Extracts data units from a filesystem image.

A common forensic use is examining **unallocated space**.

``` bash
blkls -o 2048 image.dd > unallocated.raw
```

The result is a raw binary file.

It is not normally a nice text list like:

``` text
Block 100
Block 101
Block 102
```

Instead, the output contains the raw data from the selected data units.

You can then analyze it:

``` bash
strings unallocated.raw
```

or use a carving tool:

``` bash
foremost -i unallocated.raw -o recovered/
```

### Why is this useful?

When a file is deleted:

``` text
File name / metadata
        |
        X deleted
```

but its old data may remain:

``` text
Cluster 100 -> old data
Cluster 101 -> old data
Cluster 102 -> old data
```

If those clusters have not been overwritten, they may contain useful
evidence.

### Remember

``` text
blkls = extract data units
```

------------------------------------------------------------------------

# blkstat

### Purpose

Displays information about a specific data unit.

``` bash
blkstat image.dd 100
```

Conceptually:

``` text
Data unit 100
       |
       v
    blkstat
       |
       v
Information about unit 100
```

### Remember

``` text
blkstat = statistics/information about a block
```

------------------------------------------------------------------------

# blkcalc

### Purpose

Maps data-unit addresses between the original filesystem and an
extracted/unallocated representation.

Conceptually:

``` text
Original image
     |
     | block address
     v
  blkcalc
     |
     v
Corresponding address in another data-unit representation
```

This becomes useful when working with subsets/extractions of filesystem
data.

### Remember

``` text
blkcalc = calculate/map block addresses
```

------------------------------------------------------------------------

# 7. File System Journal

Some filesystems maintain a journal.

The journal records filesystem operations/changes and can sometimes
provide useful forensic evidence.

Main commands:

``` text
jls
jcat
```

------------------------------------------------------------------------

# jls

### Purpose

Lists journal entries.

``` bash
jls image.dd
```

Conceptually:

``` text
Journal
  |
  +-- Entry 0
  +-- Entry 1
  +-- Entry 2
```

### Remember

``` text
jls = list journal
```

------------------------------------------------------------------------

# jcat

### Purpose

Displays/extracts journal contents.

``` bash
jcat image.dd <journal_block>
```

### Remember

``` text
jcat = show journal content
```

------------------------------------------------------------------------

# Offsets --- The Most Important Concept

This is one of the most important things to understand when using TSK.

Suppose:

``` text
Disk image
|
+-- Partition starts at sector 2048
|
+-- NTFS filesystem
```

`mmls` tells you:

``` text
Start = 2048
```

You then use:

``` bash
fsstat -o 2048 image.dd
```

The `-o` value is the partition start offset in **sectors**.

------------------------------------------------------------------------

## Why do we need the offset?

Without the offset, TSK may interpret the entire disk image as if the
filesystem starts at sector 0.

But the filesystem actually starts here:

``` text
Sector 0
    |
    +---- Partition table
    |
    +---- unused / other structures
    |
Sector 2048
    |
    +---- Filesystem starts
```

Therefore:

``` bash
fsstat image.dd
```

may fail or analyze the wrong location.

Instead:

``` bash
fsstat -o 2048 image.dd
```

tells TSK:

> Start analyzing the filesystem at sector 2048.

------------------------------------------------------------------------

# Sector Offset Calculation

If you ever need the byte offset:

``` text
Byte Offset = Sector Offset × Sector Size
```

Example:

``` text
Partition start = 2048 sectors
Sector size = 512 bytes
```

Therefore:

``` text
2048 × 512
= 1,048,576 bytes
```

But for TSK's `-o`, normally use:

``` bash
-o 2048
```

not:

``` bash
-o 1048576
```

------------------------------------------------------------------------

# Complete NTFS Investigation Example

Assume:

``` text
image.dd
```

## Step 1 --- Identify image

``` bash
img_stat image.dd
```

------------------------------------------------------------------------

## Step 2 --- Find partitions

``` bash
mmls image.dd
```

Suppose you find:

``` text
Start: 2048
```

------------------------------------------------------------------------

## Step 3 --- Identify filesystem

``` bash
fsstat -o 2048 image.dd
```

Suppose:

``` text
File System Type: NTFS
Cluster Size: 4096
```

------------------------------------------------------------------------

## Step 4 --- List files

``` bash
fls -o 2048 image.dd
```

Recursive:

``` bash
fls -r -o 2048 image.dd
```

Deleted entries:

``` bash
fls -d -r -o 2048 image.dd
```

Suppose you find:

``` text
r/r  42: secret.txt
```

Here:

``` text
42
```

is the metadata address.

------------------------------------------------------------------------

## Step 5 --- Examine metadata

``` bash
istat -o 2048 image.dd 42
```

You may find:

``` text
File Type: Regular
Size: 5000
Data Runs:
100-101
```

This tells you that the file's data is associated with data units
around:

``` text
100
101
```

------------------------------------------------------------------------

## Step 6 --- Recover file content

``` bash
icat -o 2048 image.dd 42 > secret.txt
```

Now you have:

``` text
secret.txt
```

------------------------------------------------------------------------

# Deleted File Investigation

Suppose:

``` text
fls -d -r -o 2048 image.dd
```

shows:

``` text
r/r * 42: secret.txt
```

The `*` indicates an entry associated with a deleted object in typical
TSK output.

First inspect it:

``` bash
istat -o 2048 image.dd 42
```

Then attempt recovery:

``` bash
icat -o 2048 image.dd 42 > recovered_secret.txt
```

If the metadata/data is no longer sufficient, investigate unallocated
space.

``` bash
blkls -o 2048 image.dd > unallocated.raw
```

Then:

``` bash
strings unallocated.raw
```

or:

``` bash
foremost -i unallocated.raw -o recovered/
```

------------------------------------------------------------------------

# File Carving Workflow

File carving attempts to recover files from raw data without relying
entirely on filesystem metadata.

Typical workflow:

``` text
Disk Image
    |
    v
mmls
    |
    v
Find partition
    |
    v
blkls
    |
    v
Unallocated raw data
    |
    +---- strings
    |
    +---- hex editor
    |
    +---- foremost
    |
    +---- other carving tools
```

### Why carving?

Suppose:

``` text
Filesystem metadata = deleted/damaged
```

but:

``` text
Actual file bytes = still present
```

Carving can sometimes recover the file using signatures/file structure.

Example:

``` text
JPEG
FF D8 FF
...
FF D9
```

A carving tool can use known file signatures and structures to find
possible files.

------------------------------------------------------------------------

# Useful Command Options

## `-o`

Filesystem/partition offset in sectors.

``` bash
fls -o 2048 image.dd
```

------------------------------------------------------------------------

## `-r`

Recursive listing.

``` bash
fls -r image.dd
```

------------------------------------------------------------------------

## `-d`

Show deleted entries.

``` bash
fls -d image.dd
```

------------------------------------------------------------------------

## `-l`

Long listing where supported.

``` bash
fls -l image.dd
```

------------------------------------------------------------------------

## `-p`

Show full paths where supported.

``` bash
fls -p image.dd
```

------------------------------------------------------------------------

# Command Cheat Sheet

  Layer        Command      Main purpose
  ------------ ------------ -----------------------------------
  Volume       `mmls`       List partitions
  Volume       `mmstat`     Identify partition system
  Volume       `mmcat`      Extract media/partition data
  Image        `img_stat`   Image information
  Image        `img_cat`    Output image contents
  Filesystem   `fsstat`     Filesystem information
  Filename     `fls`        List files/directories
  Filename     `ffind`      Find filename from metadata
  Metadata     `ils`        List metadata structures
  Metadata     `istat`      Detailed metadata information
  Metadata     `ifind`      Find metadata address
  Metadata     `icat`       Extract file content
  Content      `blkcat`     Display one data unit
  Content      `blkls`      Extract data units
  Content      `blkstat`    Data-unit information
  Content      `blkcalc`    Map/calculate data-unit addresses
  Journal      `jls`        List journal
  Journal      `jcat`       Display journal content

------------------------------------------------------------------------

# The Most Important Commands to Memorize

If you are starting TSK, focus on these first:

``` text
mmls
fsstat
fls
istat
icat
blkls
```

Their meanings:

``` text
mmls
  ↓
Where are the partitions?

fsstat
  ↓
What filesystem is here?

fls
  ↓
What files are here?

istat
  ↓
What is the metadata for this file?

icat
  ↓
Give me the file's content.

blkls
  ↓
Give me filesystem data units/unallocated data.
```

------------------------------------------------------------------------

# `fls` vs `istat` vs `icat` vs `blkls`

This is one of the most important comparisons.

  Command    Think about
  ---------- --------------------------
  `fls`      **Files**
  `istat`    **Metadata information**
  `icat`     **File content**
  `blkls`    **Data units**
  `blkcat`   **One data unit**

Example:

``` text
                 secret.txt
                      |
                      v
                    fls
                      |
              "secret.txt = 42"
                      |
                      v
                    istat
                      |
              MFT/inode information
                      |
                      v
                    icat
                      |
               actual file bytes
```

For unallocated data:

``` text
              Filesystem
                   |
                   v
                 blkls
                   |
                   v
          unallocated.raw
                   |
                   v
       strings / carving / analysis
```

------------------------------------------------------------------------

# TSK vs Autopsy

TSK and Autopsy are closely related but are not the same thing.

## TSK

Command-line toolkit:

``` text
mmls
fsstat
fls
istat
icat
blkls
...
```

You work directly with commands and outputs.

## Autopsy

Graphical forensic platform built around forensic analysis capabilities
including The Sleuth Kit.

Think:

``` text
TSK
 ↓
CLI forensic commands

Autopsy
 ↓
GUI forensic investigation platform
```

Use TSK when you want:

-   CLI control
-   Scripting
-   Automation
-   Understanding filesystem internals
-   Fast targeted analysis

Use Autopsy when you want:

-   GUI investigation
-   Timeline analysis
-   Keyword searching
-   Artifact analysis
-   Centralized case management

------------------------------------------------------------------------

# TSK vs FTK Imager

These tools have different primary purposes.

## FTK Imager

Commonly used for:

-   Evidence acquisition
-   Creating forensic images
-   Mounting/previewing evidence
-   Hashing
-   Basic evidence examination

## TSK

Commonly used for:

-   Filesystem analysis
-   Partition analysis
-   Metadata analysis
-   Deleted-file analysis
-   Data-unit analysis
-   CLI automation

A common workflow can be:

``` text
FTK Imager
    |
    | acquire/create image
    v
image.dd
    |
    v
TSK
    |
    +-- mmls
    +-- fsstat
    +-- fls
    +-- istat
    +-- icat
    +-- blkls
```

------------------------------------------------------------------------

# Practical Investigation Checklist

Use this checklist when analyzing a disk image.

``` text
[ ] 1. Verify/hash the evidence
[ ] 2. Identify image format
[ ] 3. Run img_stat
[ ] 4. Run mmls
[ ] 5. Identify partition start offset
[ ] 6. Run fsstat with -o
[ ] 7. Determine filesystem
[ ] 8. Run fls
[ ] 9. Search recursively with fls -r
[ ] 10. Search deleted entries with fls -d
[ ] 11. Identify metadata address
[ ] 12. Run istat
[ ] 13. Recover content with icat
[ ] 14. Examine unallocated space with blkls
[ ] 15. Use carving if appropriate
[ ] 16. Examine journal if relevant
[ ] 17. Document commands and findings
```

------------------------------------------------------------------------

# Quick Mental Map

Memorize this:

``` text
IMAGE
  |
  | mmls
  v
PARTITION
  |
  | fsstat
  v
FILESYSTEM
  |
  | fls
  v
FILE NAME
  |
  | istat
  v
METADATA
  |
  | icat
  v
FILE CONTENT
```

And separately:

``` text
FILESYSTEM
     |
     v
DATA UNITS
     |
     | blkcat → one data unit
     |
     | blkls  → extract data units
     |
     | blkstat → information about data unit
     |
     | blkcalc → map data-unit addresses
```

------------------------------------------------------------------------

# Final Memory Trick

``` text
MML → Media / partitions
IMG → Image
FS  → Filesystem
FLS → Files
IST → Information about metadata
ICA → Content of a file
BLK → Blocks / data units
J   → Journal
```

Or remember the investigation as:

``` text
Where is the partition?
        ↓
      mmls

What filesystem?
        ↓
     fsstat

What files?
        ↓
       fls

What is the metadata?
        ↓
      istat

Give me the file.
        ↓
       icat

What raw data units exist?
        ↓
      blkls

What is in this particular block?
        ↓
     blkcat
```

> **Core idea:** TSK lets you move from the whole disk image down to
> partitions, filesystem structures, file names, metadata, and finally
> the actual bytes stored in data units.
