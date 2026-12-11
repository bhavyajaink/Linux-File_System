# EXT File Systems: Forensic Analysis

Teaching material for the **EXT3** and **EXT4** Linux file systems, built for digital forensics students. It combines interactive byte-by-byte guides, two analysis reports per file system, and downloadable sample disk images with a planted case to investigate.

## Description

A course-style hub that explains how EXT3 and EXT4 store data at the byte level and shows how to investigate a deleted file with real tools. Each file system comes with the same case, so students can compare how EXT3 (block pointers, second-precision times) and EXT4 (extents, nanosecond times, creation time) behave. All report output comes from real `debugfs`, `dumpe2fs` and Sleuth Kit commands run on the sample images.

## What is included

For each file system (EXT3 and EXT4):

| # | Item | What it is |
|---|------|------------|
| 1 | Byte-by-byte analysis | Interactive tabbed guide. Click any byte of the superblock, group descriptor, inode, directory block and journal to see its field, offset and value. Includes decoders (feature flags, inode location, mode, timestamps). |
| 2 | Forensic analysis report (debugfs) | Step-by-step investigation using `debugfs`, `dumpe2fs`, `xxd` and `dd`, with the real output of each command. |
| 3 | Analysis by Sleuth Kit | The same case analysed with `fsstat`, `fls`, `istat`, `jls`, `jcat`, `icat`, `blkcat`, `ifind`, `blkstat` and `mactime`. |
| 4 | Sample image | Raw `.dd` partition image (64 MiB, 1 KiB blocks), delivered as a ZIP. |

The pages are shown inside the hub page. Only the sample images can be downloaded.

## The case in the sample images

User `alice` (UID 1000) has three files in `/home/alice`: `notes.txt` (inode 14), `secret.txt` (inode 15, 5000 bytes) and `todo.md` (inode 16).

- `secret.txt` was **deleted on 2026-11-22 16:45:30 UTC**.
- Its name and inode number survive in **directory slack**.
- Its live inode is cleared (links 0, size 0, no block pointers or extents).
- The **journal still holds a pre-deletion copy** of the inode table block, which leads to the original data blocks (EXT3: blocks 4647 to 4651; EXT4: one extent starting at block 4389).
- The recovered file is 5000 bytes with SHA-256 `e2f362523caf5a5c5e15f86ca99b2d642b894458669a9e4195063a5ec3d29770`.
- `notes.txt` carries a **planted timestamp anomaly**:
  - EXT3: modification time is later than the inode change time.
  - EXT4: all nanosecond fields are zero and the creation time is later than the modification time.

## Sample image details

| Image | Type | Block size | Inode size | Journal |
|-------|------|-----------|------------|---------|
| `ext3_sample.dd` | EXT3 (no extents) | 1024 | 128 | inode 8, needs recovery |
| `ext4_sample.dd` | EXT4 (extents, 64bit, flex_bg, metadata_csum) | 1024 | 256 | inode 8, needs recovery |

### Integrity hashes (of the unzipped `.dd` files)

| File | MD5 | SHA-256 |
|------|-----|---------|
| `ext3_sample.dd` | `48c1108ad1a26b5a328e26fde011f56c` | `3dd4907f4278ce21fee1472c14c39ca5bd7e4ab5010e7e3ec65590479144ec19` |
| `ext4_sample.dd` | `d015f460e6ff27ca092afd98422f2dd9` | `a11ba773bc168ac50a3d82debaaf329712c50bf64db80cf1dd2e99cb8f47d987` |

## Getting started

1. Download a sample ZIP and unzip it to get the raw `.dd` file.
2. Check the hash (`sha256sum ext4_sample.dd`).
3. **Work on a copy.** Do not mount the image read-write and do not run `fsck`. The image is flagged as needing journal recovery, and replaying the journal destroys the evidence used to recover the deleted file. If you must mount it, use `mount -o ro,noload`.
4. Analyse it with a hex editor, `debugfs` or Sleuth Kit, following the report pages.

### Quick commands

```bash
# debugfs
debugfs -R "ls -d /home/alice" ext4_sample.dd
debugfs -R "stat <15>" ext4_sample.dd
debugfs -R "logdump -a" ext4_sample.dd

# Sleuth Kit (partition image, no -o offset needed)
fls -r -d -p ext4_sample.dd
istat ext4_sample.dd 15
jls ext4_sample.dd
jcat ext4_sample.dd 8 2 | xxd -s 512 -l 64
blkcat ext4_sample.dd 4389 5 | head -c 5000 > recovered_secret.txt
```

For EXT3 use `jcat ... | xxd -s 768 -l 64` (128-byte inodes) and `blkcat ext3_sample.dd 4647 5`.

## Topics covered

- Volume layout, block groups, superblock, group descriptors, bitmaps, inode tables
- Inodes, block pointers (EXT3) and extent trees (EXT4)
- Timestamps: MAC times, deletion time, nanoseconds and creation time (EXT4), timestomping indicators
- Directory entries and deleted-name recovery from slack
- Journaling (JBD and JBD2), reading journal blocks and recovering old metadata
- What deletion changes on each file system and which recovery options remain
- Timeline building with `mactime`

## Limitations

- The images are **synthetic**, created with `e2fsprogs`. The effect of the Linux kernel on deletion (cleared size and pointers) was applied explicitly, so real systems may behave differently by kernel version and mount options.
- File system "last written" dates reported by tools reflect when the samples were built, not the dates in the story.
- The timestamp anomalies are investigative leads, not proof. Copying files with preserved times can also produce them.
- Journal-based recovery only works while the journal has not been replayed or overwritten and the data blocks have not been reused.

## Tools used

`e2fsprogs` (`mkfs.ext3`, `mkfs.ext4`, `debugfs`, `dumpe2fs`), Sleuth Kit 4.12.1, `xxd`, `dd`, `sha256sum`.
