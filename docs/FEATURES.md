# DiskForge 2: all-in-one plan

Date: 2026-12-13. Status: **all 10 stages are built (version 2.1). ✔ works and is tested. ◐ is limited, or tested only on image files and simulated drives. B6 is not built.** The notes after the stage table say what is missing for each ◐.

Revision 2: updated after reading the program files of 13 newly installed disk apps. None of them was run. Additions are marked **NEW**.

Revision 3: CrystalDiskInfo 9.9.5 and GSmartControl 2.0.2 read the same way. Adds H13-H16 and details to existing features. **Total: 114 features, 28 of them marked NEW.**

Goal: every job is done inside DiskForge. The "Other tools" page and all its shortcuts are removed.

Contents: 1 What each app does · 2 How each feature is built · 3 What cannot be built · 4 Order of work · 5 Testing limits · 6 Design and icon · 7 Safety rules · 8 Decisions needed · 9 Sources

**Where to find Format, Repair and Eject (version 2.1).** The row of buttons under the drive list works on the selected drive from every page. The same actions are under each drive on Home. Format and Check and repair are also the first two buttons on Partitions > Partitions, for the selected partition.

| Action | Opens | Limits |
|---|---|---|
| **Format** | Partitions > Format and convert, filled in for that drive or partition | Real disks: off until "Changing real disks" is switched on in Settings, then administrator rights. Never the Windows disk. Image files work now |
| **Repair** (Check and repair) | Partitions > Check and repair, filled in | Checking changes nothing and works on any drive. Repairing follows the same limits as Format |
| **Eject** | Asks, then ejects. Also an eject symbol beside each external drive, and Health > Safe eject for several at once | USB drives and memory cards only. Never the Windows disk or a drive inside the PC. Does not need the Settings switch, because no file or partition is changed |

**Check of all 114 features against the window (version 2.1):** 47 work fully (✔), 65 are limited (◐), B6 is not built and C12 cannot be built. Every built feature has a page in the menu, and the self-test now checks this. Found and fixed: Eject was locked in the code; Format and Repair could only be reached through the Partitions menu; image files had no buttons on the Partitions page; P7 (ext2/3/4) led to the feature list instead of its page; A2 (Jobs) led to Home instead of the activity panel; rows on All features could not be opened; the search did not find single jobs.

## Assumptions

1. **"Native" means DiskForge's own window and code, using functions built into Windows.** It never starts another program, including hidden ones such as `diskpart`, `robocopy` or `format`.
2. No code, artwork or file is copied from the source apps. Open formats (NTFS, ext4, APFS and so on) are written from public documentation.
3. When several apps do the same job, DiskForge has one version of it that covers the best of each.
4. Shop links, licence screens, branding and character skins are not features.
5. A feature that works only on one brand through undocumented commands counts as "cannot be built" (section 3).

## 1. What each app does

Evidence: **G** = read in Ghidra · **B** = text inside the program · **M** = manual or help shipped with the app, or the vendor's own PDF · **I** = the app's own screen text, read from its language files · **W** = web page. Screen text proves the app contains a feature, not how well it works or whether every edition or drive gets it. Numbers such as P3 point to section 2.

| App | What it does | Evidence | Covered by |
|---|---|---|---|
| **Hard Disk Sentinel PRO** | Health and performance %, lifetime estimate, temperature statistics, SMART, live performance, log | M | H1-H6 |
| | Alerts by sound, e-mail and tray; start with Windows | M | H5, H7 |
| | NAS drive monitoring through a status file | M | H9 |
| | Self-tests (short, extended, conveyance), seek test | M | T3, T4 |
| | Surface tests: read, write, write+read, refresh, reinitialize, repair; patterns; several disks at once | M | T1, T2 |
| | Noise and power settings, re-applied at start | M | H8 |
| | Backup projects, schedule, project chains, emergency ("panic") backup, run a command | M | C7-C9 |
| **Crucial / Micron Storage Executive** | Drive status, SMART, thresholds, debug data file | M | H1-H4, H10 |
| | Sanitize, NVMe format, PSID revert | M | E2-E4 |
| | Over-provisioning, self-test | M | P13, T3 |
| | Namespaces, logs, features, raw commands, JSON output | B | X1, X2, X8 |
| | Firmware update, Momentum Cache, Flex Capacity | M | Section 3 |
| **Kingston SSD Manager** 1.5.6.5 | Health, SMART export | M, B | H1-H6, H10 |
| | Secure erase (second, unpartitioned drives only), PSID revert, IEEE 1667 switch, over-provisioning by HPA | M, B | E2, E4, P13 |
| | Firmware update | M, B | Section 3 |
| **Samsung Magician** 8.3.2 | Drive details, SMART, SMART self-test, short and full scan | I | H1-H4, T1, T3 |
| | 1 GB write-and-compare check | I | T8 |
| | Benchmark, TRIM or full optimization, over-provisioning | I | T5, P12, P13 |
| | Secure erase from a USB boot disk, PSID revert, Class 0 / Opal / Encrypted Drive | I | E2, E4, B1 |
| | Data migration with files to exclude | I | C2, C3 |
| | Disk clean-up, partition and volume creation | I | S5, S10, P1 |
| | Compatibility check, host memory buffer status, USB port advice | I | H2, H12 |
| | Firmware, RAPID, Full Power Mode, LED effects, genuine-drive check, portable SSD password and fingerprint, S-Area repair | I | Section 3 |
| **SanDisk Dashboard** | Status, SMART, live performance, short and extended self-test, NVMe event log | B | H1-H6, T3, X2 |
| | TRIM on, off and scheduled daily, weekly or monthly; write cache switch | B | P12, P14 |
| | Sanitize, overwrite, NVMe format, PSID revert, erase USB | B | E1-E4, B1 |
| | RAID controller detection, diagnostic ZIP, Windows crash records linked to storage | B | H1, H10, X5 |
| | Firmware, Game Mode (also automatic per game folder), RGB lighting | B | Section 3 |
| **SANDISK app** 3.5.0 | Manual and automatic folder backup with pause and restore; browse, copy, move, rename, duplicate, delete | B | C6, C7, S7 |
| | Password-protected encrypted vault | B | E7 |
| | Drive password with hint and biometric unlock, secure erase, firmware | B | E2, E4; private parts in section 3 |
| **Seagate Toolkit** 2.50 | Backup, Mirror and Sync Plus plans, restore, file import. The modules download separately and are not on this PC, so details come from the web | I, W | C6, C7, C14 |
| | Format for speed on this PC, low-space warning, write-cache advice | I | P4, H5, P14 |
| | Eject one or all drives and memory cards, names the app blocking the eject | I | H11 |
| | Seagate Secure lock, RAID setup on Seagate enclosures, firmware, Mac driver | I | Section 3 |
| **SeaTools** 5.3.1 (extra) | Short and long self-test, short random-read test, 2-minute read/write test, Fix All short and long | M | T1-T3, T9 |
| | Simple and sanitize overwrite, write same, crypto erase, instant secure erase | M | E1, E2, E4 |
| | Spin-down, Set Max LBA, event and SMART log export, bootable Linux USB | M | H8, P13, H10, B1 |
| | Tunable Capacity, firmware | M | Section 3 |
| **CrystalDiskInfo** 9.9.5 | Health status, SMART with own caution limits, SMART names and meanings for about 60 drive families and controllers | I | H2, H15, H16 |
| | Total reads, writes and NAND writes, wear, power-on hours; current and supported link speed; PCIe version and lanes | I, B | H1, H2, H12 |
| | Graph of any attribute over time, with CSV history files | I, B | H6 |
| | Temperature and health alarms by sound, e-mail and Windows event log; alarm history | I, B | H5, H16 |
| | Tray temperature icons, start with Windows, start delay, refresh from 1 to 60 minutes per drive | I | H7 |
| | Noise and power control, re-applied automatically | I | H8 |
| | Copy or save as text or image, hide serial number; save and exit from the command line | I, B | H10, X8 |
| | USB adapters (JMicron, ASMedia, Realtek and others); drives behind Intel, AMD, MegaRAID and JMicron RAID | B | H3, H14, section 3 |
| | Themes, voices, desktop gadget, 42 language files | I, B | Section 3 (left out) |
| **GSmartControl** 2.0.2 | Identity, health, SMART and NVMe attributes, drive statistics, capabilities; highlights problems and explains each value | M, I | H2, H4, H15 |
| | Turn SMART on or off | M | H13 |
| | Short, extended and conveyance self-tests with progress, time estimate and stop. Selective tests: shows the log only | I, B | T3, H4 |
| | Error, self-test, temperature, error-recovery, connection and directory logs | I | H4 |
| | Save as JSON or text, copy tables as CSV, open saved output as a read-only drive | M, B | H10 |
| | Updatable drive database | M, I | H15 |
| | Add a drive by hand, with its own connection type and options; ignore list; command log | M, I | H3, H14, H10 |
| | Drives behind Intel, Areca, 3ware and MegaRAID controllers in Windows; not SCSI or SAS | M | H14, section 3 |
| **HDDScan** | Read, butterfly, verify and erase tests with map; SMART; self-tests; temperature monitor; noise, power and spin-down; print; command line | G | T1-T4, H2-H8, X8 |
| **Macrorit Disk Scanner** | Surface test, choose area, several disks, log, shut down when finished | B | T1, A2 |
| **HDD Regenerator** | Finds and repairs bad sectors, bootable USB, drive monitoring | M (repair is a vendor claim) | T2, B1; method in section 3 |
| **h2testw** | Fill, verify, endless verify | G | T6 |
| **ValiDrive** | Spot check of 576 regions: read/write errors, speed, missing storage | B, W | T7 |
| **USBFormatTool** | Format, quick format, label, erase, cluster size, low-level format, bootable USB | G | P4, E1, B2 |
| **SD Card Formatter** 5.0.4 (extra) | Quick or overwrite format, label, card information, CHS size adjustment | I | P5 |
| **AOMEI Partition Assistant** 11.0 (extra) | Create, delete, format, resize, move, merge, split, allocate free space, align, quick partition with presets, label, letter, type, serial number, hide, active, initialize, check, defragment, rebuild MBR | M | P1-P12, B3 |
| | Clone disk or partition, move Windows to another disk | M | C1-C3 |
| | Convert NTFS/FAT32, MBR/GPT, primary/logical | M | P8-P10 |
| | Dynamic disks: create, resize and move volumes, add or remove RAID drives, convert to basic | M | P10, P15 |
| | App mover and folder mover, junk, large and duplicate files, space analyzer, shred | M | S1-S6, E5 |
| | Wipe, SSD secure erase | M | E1, E2 |
| | Recover files and partitions, boot repair, UEFI boot entries, bootable media, recovery environment, Windows To Go, portable version | M | R1-R9, B1-B6, A5 |
| | Virtual disks, Hyper-V virtual machines, backup | M | C4-C7, C11, X9 |
| | Disk health, speed test, surface test | M | H2, T1, T5 |
| | BitLocker, users and groups, command line, Windows 11 check | M, W | E6, X6-X8 |
| | Password reset | M | Section 3 |
| **EaseUS Partition Master** (trial, extra) | Same partition, clone and convert jobs as AOMEI; pending list with undo | I | P1-P12, C1-C3, A4 |
| | One-click space and layout adjustment | I | P17 |
| | Change cluster size, FAT32 to exFAT, hide, write protection, RAW partition repair | I | P4, P8, P11, P16 |
| | RAID 5 volumes: create and repair | I | P15 |
| | Smart Diagnosis with suggested fixes, disk health, bad-sector scan | I | H12, H2, T1 |
| | Wipe with certificate | I | E1 |
| | BitLocker manager and recovery-key finder | I | E6, E8 |
| | Boot repair, boot order, WinPE media, Windows ISO download and USB | I | B1-B3, B5, B7 |
| | Junk files, registry entries, privacy traces, startup apps, crash records | I | S5, S10, X5, X10 |
| | AI chat, Windows password clear | I | Section 3 |
| **Acronis True Image for SanDisk** | Disk, partition and file backup; full, incremental, differential; schemes, clean-up, encryption, splitting, validation, nonstop backup | M | C4-C8 |
| | Recover disks and files, to the same or a new disk; search and mount backups | M | C5, C10, C11 |
| | Clone, add new disk, bootable media, start-up recovery | M | C1-C3, P1, B1 |
| | DriveCleanser wipe methods, system report | M | E1, X5 |
| | Active Protection, Try and Decide | M, B | Section 3 |
| **DMDE** | Recovery from NTFS, FAT, exFAT, ReFS, ext2-4, btrfs, HFS+, APFS; full scan; folder rebuild | M | R1-R6 |
| | Partition search and undelete, boot sector restore | M | R7 |
| | RAID builder with automatic detection | M | R8 |
| | Image and clone with error handling, reverse copy, resume log, E01 read | M | C1, C4, R9 |
| | Disk editor with templates and undo, cluster map, NTFS tools, EFS restore, alternate streams | M | X1-X4 |
| **R-Studio** 9.5 (extra) | Recovery from NTFS, FAT, exFAT, ReFS, HFS/HFS+, APFS, ext2-4, XFS, UFS, ISO9660, with journals, deduplication, encrypted and compressed files | M | R1-R6 |
| | RAID 0 to 6 and custom layouts, reverse RAID, automatic detection, consistency check; Storage Spaces, Linux mdadm and LVM, Apple and Intel RAID, CoreStorage, FileVault | M | R8, R16 |
| | Regions, chance estimate, recovery lists, previous file versions, forensic log with checksums | M | R12, R14, R15 |
| | Multi-pass imaging, scan while imaging, several virtual disk formats, mount as virtual drive | M | R9, C4, R13 |
| | Recovery over network and internet, startup disks, hex editor with patterns, wiping, portable version | M | R10, B1, X1, E1, A5 |
| **Disk Drill** 6.4 | Quick and deep scan, lost partitions, RAID, BitLocker, camera and drone video, NAS and Linux over SSH | I | R1-R11 |
| | Saved sessions, chance estimate, filters, labels, previews | I | R11, R12 |
| | Mount found files as a drive | I | R13 |
| | Recovery Vault and Guaranteed Recovery (protection before loss) | I | R17 |
| | Byte-to-byte backup with bad-block map and resume, SMART, hex view | I | C4, R9, H2, X1 |
| | Clean-up, duplicate finder, shredder, free-space erase. Some text is shared with the Mac version, so these may not all be in the Windows app | I | S3, S5, E1, E5 |
| **Lexar Recovery Tool** | TestDisk partition search and PhotoRec file search | B | R5, R7 |
| **Paragon HFS+** | Opens Mac HFS+ disks in Windows | M | R4 reads them inside DiskForge; driver in section 3 |
| **WizTree** | Very fast NTFS scan, treemap, file types, duplicates, filters, CSV, PNG, saved MFT file, phone scan | B | S1-S5 |
| **WinDirStat** 2.9.3 (extra) | Treemap (four layouts), sunburst, flame graph, search, duplicates, permissions, change watcher, saved scans, cloud storage, undelete | B, W | S1-S4, S8, S9, R1-R3 |
| | Compression, sparse files, hard-link merging, hashes, change file dates, shrink virtual disks | B | S7, S3, S11, C11 |
| | Component store, hibernation, shadow copies, old profiles, empty folders, download marks | B | S10 |
| | Storage cost analysis | B | S11 |

**Still unverified:** CrystalDiskInfo ships no manual, only its language file and program text. Seagate Toolkit downloads its backup, mirror and security modules later, so only their names could be read. Nothing here was confirmed by using the apps.

## 2. How each feature is built natively

**Test** column: **A** safe here now · **B** safe here on virtual disk files, needs administrator approval · **C** needs a virtual machine · **D** needs a spare real drive. See section 5.
**Now** column: ✔ in version 1.0 · ◐ partly · empty = not built yet. **NEW** = added in revision 2 or 3.

### Foundation

| ID | Feature | Native method | Now | Test |
|---|---|---|---|---|
| A1 | Safe disk writer | One shared component for every write: checks disk identity, locks and dismounts volumes, blocks the Windows disk, writes a journal so a stopped job can resume or undo | ◐ | B |
| A2 | Jobs | Queue with pause, resume, cancel, time left, log, shut down when finished, several jobs at once | ✔ | A |
| A3 | Background service mode | DiskForge starts itself from Windows Task Scheduler for schedules and monitoring | ✔ | A |
| A4 | Pending changes | Partition edits are only planned until Apply; before/after disk picture; undo | ◐ | B |
| A5 | **NEW** Portable mode | Settings stay next to the program; a button copies DiskForge to a USB stick | ✔ | A |
### Health

| ID | Feature | Native method | Now | Test |
|---|---|---|---|---|
| H1 | Drive list and details | Windows storage queries; add current and maximum link speed | ✔ | A |
| H2 | SMART, NVMe health, drive features | Same, plus NVMe Identify and ATA Identify pages | ✔ | A |
| H3 | USB drives | SCSI-to-ATA and common USB-to-NVMe bridge commands (JMicron, ASMedia, Realtek); automatic, or choose the adapter type by hand | ◐ | D |
| H4 | Error, self-test and temperature logs | ATA and NVMe log pages, with drive statistics, error-recovery times, connection errors and log directory | ◐ | A |
| H5 | Alerts | Windows notification, sound, e-mail (your mail server, password encrypted by Windows) | ✔ | A |
| H6 | Trends and lifetime estimate | Local history, graph of any attribute; estimate from wear over time, shown as an estimate | ✔ | A |
| H7 | Tray, start with Windows | Own tray icon with temperature per drive; refresh interval and start delay; Task Scheduler | ✔ | A |
| H8 | Noise, power, spin-down | ATA Set Features commands, re-applied at start | ◐ | D |
| H9 | Remote and NAS drives | Reads a status file on a shared folder, or another PC running DiskForge | ✔ | A |
| H10 | Reports, debug bundle, open saved data | HTML, text, JSON, CSV, image, print; option to hide serial numbers; opens saved smartctl JSON | ✔ | A |
| H11 | **NEW** Safe eject | Windows eject functions for one, several or all external drives and cards. Buttons under the drive list, on Home and on Safe eject. Refuses the Windows disk, a case that also holds it, drives with a page file and drives inside the PC. Lists programs holding files open; never closes them itself | ◐ | D |
| H12 | **NEW** Drive check-up | One button, read-only: large FAT32 volumes, missing recovery environment, dynamic disks, low space on C:, TRIM off, slow USB port, drive linked below its rated speed, unclear boot entries. Each item links to the right page | ✔ | A |
| H13 | **NEW** SMART on/off | ATA command to turn SMART back on when it is off. Turning it off is possible but warned against. The PC's firmware may change it at restart. Not needed for NVMe | ◐ | D |
| H14 | **NEW** Drives behind RAID controllers | CSMI, a published interface that some Intel and AMD drivers answer. Shows each member drive's health, read-only | ◐ | D |
| H15 | **NEW** Drive knowledge base | DiskForge's own table of what each brand's SMART numbers mean, with a plain explanation and a "not sure" state for unknown models. Can be updated from a file | ✔ | A |
| H16 | **NEW** Own limits and alert history | Temperature and wear limits per drive; list of every alert and recovery; optional entry in the Windows event log | ✔ | A |

### Test

| ID | Feature | Native method | Now | Test |
|---|---|---|---|---|
| T1 | Read surface scan | Own engine; add several disks, exact range, verify command | ✔ | A |
| T2 | Repair: rewrite, refresh, write test | Reads a block, writes it back so the drive can replace weak sectors; write test uses patterns and erases data | ◐ | B, D |
| T3 | Drive self-tests | Short, extended, conveyance and selective, through ATA and NVMe self-test commands, with progress, time left and result | ◐ | A |
| T4 | Seek test | Own engine | ✔ | A |
| T5 | Speed test | Add queue depths, mixed load, saved comparisons, live speed graph | ✔ | A |
| T6 | Fake-capacity test | Add endless verify and verify-only | ✔ | A |
| T7 | Quick fake-capacity check | 576 raw spots: save, write, read back, restore | ◐ | B, D |
| T8 | **NEW** Quick write check | Writes a 1 GB file to free space, reads it back, compares, deletes it | ✔ | A |
| T9 | **NEW** Two-minute check | Random reads across the disk. SeaTools also writes; DiskForge's version only reads, so it is safe for data | ✔ | A |

### Partitions

| ID | Feature | Native method | Now | Test |
|---|---|---|---|---|
| P1 | Initialize, create, delete | Windows disk layout functions | ◐ | B |
| P2 | Grow and shrink NTFS | Windows online shrink and extend | ◐ | B |
| P3 | Move, allocate free space, merge, split, align | Own sector mover with resume journal; merge copies files into a folder, then extends | ◐ | B |
| P4 | Format NTFS, FAT32, exFAT, ReFS; cluster size | Windows format library; own FAT32 formatter above 32 GB | ◐ | B |
| P5 | SD card format | Layout rules published by the SD Association | ◐ | D |
| P6 | Check and repair file system | Windows file-system check library | ◐ | B |
| P7 | ext2/3/4 create, format, check, resize | Own code from public documentation | ◐ | B |
| P8 | FAT32 to NTFS and back; FAT32 to exFAT | To NTFS: Windows conversion library. Back: copy out, format, copy in, with space check | ◐ | B |
| P9 | MBR to GPT and back | Data disk: rewrite the table. Windows disk: also builds the EFI partition and boot entries | ◐ | B, C |
| P10 | Primary/logical, dynamic to basic | Table rewrite; dynamic disks through Windows Virtual Disk Service | ◐ | B |
| P11 | Letter, label, type, serial, hide, active, write protect | Windows volume and disk functions | ◐ | B |
| P12 | TRIM and defragment | Windows defragmentation and TRIM functions; daily, weekly or monthly schedule | ◐ | B |
| P13 | Over-provisioning | Unused space at the end of the SSD; HPA where the drive allows it | ◐ | B, D |
| P14 | **NEW** Write cache switch | Windows disk cache setting, with a warning about power loss | ◐ | D |
| P15 | **NEW** Dynamic volumes and software RAID | Create, extend and repair spanned, striped, mirrored and RAID 5 volumes through Windows Virtual Disk Service | ◐ | B |
| P16 | **NEW** Repair a RAW partition | Restores the boot sector from its backup copy; advises recovery first | ◐ | B |
| P17 | **NEW** One-click space adjustment | Proposes a layout, shows before and after, then uses P3 | ◐ | B |

### Copy and backup

| ID | Feature | Native method | Now | Test |
|---|---|---|---|---|
| C1 | Clone disk or partition | Used data only or every sector; resize to fit; bad-sector handling, reverse pass, resume log | ◐ | B |
| C2 | Clone the running Windows disk | Windows snapshot (VSS), then new boot files and disk IDs | ◐ | B, C |
| C3 | Move Windows to a new SSD | C2 with size plan and alignment | ◐ | C |
| C4 | Disk image | Add compression, encryption (AES-256), splitting, used-data-only, VHDX output, E01 and VMDK reading | ◐ | B |
| C5 | Restore disk, partition or files | Own engine, with check before writing. Restoring over the running Windows disk uses B1 | ◐ | B, C |
| C6 | Folder backup, mirror and sync | Own copy engine with versions; mirror deletions go to a holding folder first | ✔ | A |
| C7 | Full, incremental, differential; schedules; clean-up rules | Own block index; Task Scheduler | ✔ | A |
| C8 | Near-continuous backup | Reads the NTFS change journal every few minutes | ✔ | A |
| C9 | Emergency backup, job chains, own commands before and after | Triggered by health alerts. Only runs commands you type in | ◐ | A |
| C10 | Browse, search and validate backups | Built-in browser; checksums | ✔ | A |
| C11 | Virtual disks: create, mount, convert | Windows virtual disk functions | ◐ | B |
| C12 | Use Acronis backups | Not possible directly: private format. Backups Acronis converted to VHDX will open | | A |
| C13 | Copy photos from a phone | Windows portable device functions | ◐ | D |
| C14 | **NEW** Card import | Copies new photos and videos into dated folders when a card is inserted, with checksum check | ◐ | A |

### Recover

| ID | Feature | Native method | Now | Test |
|---|---|---|---|---|
| R1 | NTFS: deleted files with names | Add folders, compressed files, alternate streams, damaged table scan | ✔ | A |
| R2 | FAT12/16/32 and exFAT with names | Own reader. Windows erases the list of fragments on FAT, so split files may be incomplete, and the first letter of short names is lost | ✔ | A |
| R3 | ext2/3/4 with names | Own reader plus journal. ext4 usually clears the file's location on delete, so success is limited | ✔ | A |
| R4 | HFS+, APFS, btrfs: open, copy out, recover | Own readers; deleted files through older copies left on the disk. Reading only | ✔ | A |
| R5 | Search by file type | Grow from 10 types to about 100, with checks | ✔ | A |
| R6 | ReFS and UFS | ReFS is not documented by Microsoft: best effort, may not cover all versions | ◐ | A |
| R7 | Lost partitions | Scan for boot sectors and copies; open, or write back to the table | ◐ | B |
| R8 | RAID 0, 1, 4, 5, 6, 10, spanned; Windows Storage Spaces | Virtual read-only array with automatic detection of order and block size; missing disk rebuilt from parity. Storage Spaces: simple and mirror first | ◐ | A |
| R9 | Failing disks | Fast pass first, then slow areas, with a resume log and read limits | ◐ | B, D |
| R10 | Recovery from another PC | DiskForge on both PCs, encrypted connection, read-only | ✔ | A |
| R11 | BitLocker drives, previews, split camera video | Unlock with your key through Windows; picture and text preview; video rebuild for common MP4 layouts only | ◐ | B |
| R12 | **NEW** Scan sessions and results | Save and reopen scans, scan a region, filters, labels, chance estimate, recovery list as CSV or JSON, checksum log | ✔ | A |
| R13 | **NEW** Found files as a folder in Explorer | Windows Projected File System, an optional Windows feature. A folder, not a drive letter. Needs a trial build first | ◐ | A |
| R14 | **NEW** Earlier versions of a file | Windows shadow copies, plus found files with the same type and similar size; useful after ransomware | ◐ | A |
| R15 | **NEW** Forensic log | Hardware, times and checksums of every recovered file. No promise of court acceptance | ✔ | A |
| R16 | **NEW** More volume types | Linux mdadm and LVM, XFS, Apple RAID and CoreStorage; RAID consistency map. FileVault only with your password, and last | ◐ | A |
| R17 | **NEW** Deletion protection | Opt-in per folder: records names and locations, or keeps hidden copies for a set time. Reads the NTFS change journal, so a file deleted between checks can be missed | ✔ | A |

### Erase and protect

| ID | Feature | Native method | Now | Test |
|---|---|---|---|---|
| E1 | Wipe disk, partition or free space | Zero, random, multi-pass, custom pattern, verify, certificate | ◐ | B |
| E2 | SSD sanitize, crypto erase, ATA secure erase | Standard NVMe and ATA commands. Windows 11 allows NVMe sanitize; ATA secure erase is often locked by the PC's firmware | ◐ | D |
| E3 | NVMe format | Microsoft allows this only in the rescue environment, so it runs from B1 | ◐ | D |
| E4 | TCG Opal password, PSID revert | Open TCG standard | ◐ | D |
| E5 | Shred files | Overwrite, rename, delete; warns that it is not reliable on SSDs | ✔ | A |
| E6 | BitLocker on, off, unlock, back up key | Windows BitLocker functions | ◐ | B |
| E7 | Encrypted vault | Virtual disk protected by BitLocker | ◐ | B |
| E8 | **NEW** Find my BitLocker key | Searches your own files for a saved key whose ID matches the locked drive. Nothing is uploaded | ✔ | A |

### Space

| ID | Feature | Native method | Now | Test |
|---|---|---|---|---|
| S1 | Fast scan | Read the NTFS file table directly | ◐ | A |
| S2 | Views | Treemap, plus tree list, sunburst and flame graph; PNG export | ✔ | A |
| S3 | Duplicates | Add hard-link merging | ✔ | A |
| S4 | Search, filters, save and compare scans | CSV and JSON | ✔ | A |
| S5 | Junk clean-up | Known safe Windows temporary locations, reviewed before deletion | ✔ | A |
| S6 | Move apps to another drive | Move the folder and leave a link; undo | ✔ | A |
| S7 | File actions | Open, move, recycle, compress, sparse | ✔ | A |
| S8 | Permissions report, live change watcher | Windows security and change functions | ✔ | A |
| S9 | Cloud storage (S3, Azure, WebDAV) | Listing only, using keys you enter | ✔ | A |
| S10 | **NEW** Deeper clean-up | Windows component store, hibernation file, shadow copies, empty folders, download marks. Old user profiles are listed only, and never removed automatically | ◐ | B, C |
| S11 | **NEW** File details | Checksums, change dates, storage cost estimate from a price you enter | ✔ | A |

### Boot and rescue

| ID | Feature | Native method | Now | Test |
|---|---|---|---|---|
| B1 | Rescue USB with DiskForge | Windows image functions and Microsoft's WinPE. WinPE needs Microsoft's free ADK download for .NET support | ◐ | C |
| B2 | Bootable USB from an ISO | Own FAT32/NTFS layout and copy | ◐ | B, C |
| B3 | Boot repair and boot menu editor | Windows boot configuration functions | ◐ | C |
| B4 | Windows To Go | Apply a Windows image and add boot files. Microsoft no longer supports it | ◐ | C |
| B5 | **NEW** UEFI boot entries | List, order, rename, delete, back up and restore, through Windows firmware functions | ◐ | C |
| B6 | **NEW** DiskForge in Windows recovery | Adds it to the PC's recovery environment, with undo | | C |
| B7 | **NEW** Windows USB options | Uses an ISO you supply. Optional Windows 11 requirement bypass, off by default, with a warning that Microsoft does not support it | ◐ | C |

### Expert

| ID | Feature | Native method | Now | Test |
|---|---|---|---|---|
| X1 | Disk editor | Hex and text view, templates, search, undo; read-only until unlocked | ◐ | B |
| X2 | NVMe log, feature and namespace tools | Reading in Windows; namespace changes only from B1. Raw commands limited to reads | ◐ | A, D |
| X3 | Cluster map, NTFS tools | Own NTFS code; the Windows volume is blocked | ◐ | B |
| X4 | EFS file backup and restore | Windows encrypted-file functions | ◐ | A |
| X5 | System report | Hardware, storage and event log, with names removable | ✔ | A |
| X6 | Local users and groups | Windows account functions, for the signed-in administrator | ◐ | C |
| X7 | Windows 11 readiness check | Own checks | ✔ | A |
| X8 | Command line | `DiskForge.exe` options with JSON output | ✔ | A |
| X9 | **NEW** Virtual machines | Create and start Hyper-V machines through Windows management functions | ◐ | C |
| X10 | **NEW** Startup apps and browser traces | Turn startup entries off with undo; clear browser caches after review | ✔ | A |

## 3. What cannot be built, and why

DiskForge will show these limits in the app. It will not open another app for them.

| Feature | Why | What DiskForge does instead |
|---|---|---|
| **SSD firmware update** (Crucial, Kingston, Samsung, SanDisk) | The firmware files and compatibility lists belong to each vendor. A wrong file can destroy the drive | Shows the installed version clearly |
| **RAM cache** (Momentum Cache, Samsung RAPID) | Needs a Windows kernel driver. Microsoft requires a paid company certificate and approval | Nothing. Windows already has a write cache |
| **Mac disks as a drive letter in Explorer** (Paragon, Toolkit) | Same driver requirement | Opens HFS+ and APFS inside DiskForge and copies files out. No writing to them. If R13 works, they can also appear as a read-only folder |
| **Ransomware protection and Try and Decide** (Acronis) | Same driver requirement | Versioned backups, and a restore point before changes |
| **Flex Capacity, Seagate Tunable Capacity, Game Mode, Samsung Full Power Mode, drive lights** | Brand-specific commands I found no public description of | Over-provisioning (P13) covers part of the capacity features |
| **RAID setup inside Seagate/LaCie enclosures** | Commands private to the enclosure | Windows software RAID (P15) |
| **Samsung S-Area repair** | Restores Samsung's own area on portable SSDs with data from Samsung's servers | Nothing. Use Magician if you ever need it |
| **RAID controllers that need the maker's own library or tool** (AMD RAIDXpert2, JMicron RAID boxes, MegaRAID, Areca, 3ware) | CrystalDiskInfo ships AMD and JMicron library files, and GSmartControl can call Areca and 3ware tools. Copying or launching them breaks assumptions 1 and 2 | CSMI controllers through H14; otherwise says the drive cannot be read |
| **Ready-made drive databases** (GSmartControl's `drivedb.h`, CrystalDiskInfo's tables) | Left out: they belong to those projects, and copying them breaks assumption 2 | Own table (H15), smaller at first |
| **Free-form smartctl options** (GSmartControl) | Left out: they only make sense for the smartctl program | Choose the adapter type by hand (H3) |
| **Desktop gadget, voices, character themes** (CrystalDiskInfo) | Left out: Windows no longer has gadgets, and skins are not features (assumption 4) | Tray icon (H7), light and dark themes |
| **Other interface languages** (CrystalDiskInfo has 42 language files) | Possible, but left out for now | English. Text is kept in one file so languages can be added later |
| **AI chat** (EaseUS) | Possible, but needs a paid online service and would send disk details out | Search box and drive check-up (H12) |
| **Registry cleaner** (EaseUS CleanGenius) | Possible, but left out: little benefit and it can break programs | Junk clean-up (S5, S10) |
| **Automatic Windows ISO download** (EaseUS) | I know of no stable public Microsoft download function for apps | You supply the ISO (B2, B7) |
| **Samsung genuine-product check** (cards and SSDs) | Uses Samsung's private check | Fake-capacity tests T6 and T7 |
| **Seagate, Samsung and SanDisk portable drive passwords and fingerprints**, if not TCG Opal | Private protocol | BitLocker or Opal |
| **Acronis `.tib`/`.tibx` files** | Private format | VHDX files open |
| **"Magnetic" sector repair** (HDD Regenerator) | Unproven claim, no known method | Rewrite and reallocate (T2), which is how drives replace bad sectors |
| **True low-level format** | Modern drives do not allow it outside the factory | Full overwrite (E1) or sanitize (E2) |
| **Resetting a forgotten Windows password offline** (AOMEI, EaseUS) | Possible, but I recommend leaving it out: it bypasses the login of any PC the USB is used on | Turning accounts on or off and changing their groups (X6). DiskForge never changes passwords |

**Limited, not impossible:** R3 (ext4 names), R13 (needs a trial build), R17 (can miss quick deletions), R6 (ReFS), R11 (split video), E2 (firmware locks), E3 (rescue only).

## 4. Order of work

Each stage ends with a working app, passing tests and an updated version of this file. The order puts safe, read-only features first and gives every destructive feature a tested foundation.

| Stage | Contents | Why here |
|---|---|---|
| 1. New shell | Remove "Other tools"; new design and icon; A2-A5; X8 | Everything else plugs into it |
| 2. Health and tests | H2, H4-H7, H9-H12, H15, H16, T1 additions, T3, T5, T6, T8, T9, X5, X7 | Read-only, works on your two drives |
| 3. Recovery | R1-R6, R8, R10, R12-R17, E8 | Read-only, tested on image files |
| 4. Safe writer and test lab | A1, C11, automatic virtual disk tests with sudden-stop simulation | Required before any disk change |
| 5. Partitions and format | P1-P4, P6-P8, P10-P17, P9 data disks, R7 | First disk changes, virtual disks only |
| 6. Copy and backup | C1, C2, C4-C10, C13, C14, R9 | Needs stages 4 and 5 |
| 7. Erase, repair and protect | E1, E5-E7, T2, T7, X1, X3, X4, R11 | Destructive by design |
| 8. Space | S1-S11, X10 | Independent; can move earlier if you want it sooner |
| 9. Rescue and Windows disk | B1-B7, C3, C5 for the Windows disk, P9 system disk, X6, X9 | Needs a virtual machine |
| 10. Drive-level commands | E2-E4, H3, H8, H13, H14, X2 changes, P5 | Needs spare real drives |

This is a very large project. The source apps were built by whole companies over many years, so it will take many working sessions. A stage is only called done when its tests pass.

**Stage 2 notes (built 2026-12-12).** Three features stay partial (◐):

- **H4:** DiskForge says whether the error-recovery time can be changed, but does not read its current value. Reading it means writing a request to the drive's log, which stage 2 does not allow. The drive's own temperature history table is not read for the same reason; DiskForge keeps its own history.
- **H11:** the list of programs using a drive works. Ejecting is switched on since version 2.1 and passes on simulated drives, but was not tried on a real USB drive or memory card. Windows decides in the end: if it refuses, DiskForge says so and the drive stays connected.
- **T3:** all four test types are built and pass on simulated drives. None has been started on a real drive yet.

Assumptions: "another PC running DiskForge" (H9) is read through a status file in a shared folder, so no network port is opened. The event log entry (H16) uses the existing Windows source "Application". The Windows 11 check (X7) does not include Microsoft's list of processor models. Port 465 is not supported for e-mail, use 587.

**Stage 3 to 10 notes (built 2026-12-13).** "Image files" means that the job passed on files that look like disks. Changing a real disk is switched off in Settings until you turn it on, and never works on the Windows disk.

| Stage | What ◐ means here |
|---|---|
| 3 Recovery | **R6:** UFS works. For ReFS only detection and search by file type. **R8:** RAID sets work; Storage Spaces are only recognised. **R13:** the folder works as a local web folder and was not opened in Explorer. **R14:** copies of the same kind work; Windows snapshots need administrator rights and are not tested. **R16:** Linux mdadm, LVM and XFS work; FileVault is not built. R3, R17 and deleted files on SSDs have the limits named in section 3 |
| 4 Safe writer | **A1:** tested on image files with a simulated power cut at every write. **C11:** creating and converting works, and Windows accepts the files; attaching needs administrator rights and is not tested |
| 5 Partitions | **P1, P3, P4, P6-P11, P16:** tested on image files. **P13, P17:** only calculate and suggest. **P2, P12, P14** and NTFS or ReFS formatting use Windows functions that need administrator rights, not tested; they are refused on the Windows disk. **P7:** ext can be created, checked and have its start repaired, but not resized. **P9:** data disks only. **P10, P15:** dynamic disks are not built; storage pools are only listed |
| 6 Copy and backup | **C1, C4, C5:** tested on image files. **C2:** not tested, needs administrator rights and a spare disk. **C9:** your own commands before and after a job are not built, because DiskForge never starts another program. **C13:** not tested with a phone. **C14:** import works, but does not start by itself when a card is inserted. **R9:** tested with simulated bad sectors |
| 7 Erase, repair, protect | **E1, T2, T7, X1, X3:** tested on image files and simulated drives. **E6:** the status works; changes are not tested and are refused on the Windows disk. **E7:** the vault is an encrypted file, not a drive letter. **R11:** previews and split MP4 videos work; unlocking was not tested with files. **X4:** certificate backup works; copying really encrypted files is not tested |
| 8 Space | **S1:** tested on images of FAT, exFAT and ext; a live NTFS drive needs administrator rights. **S10:** empty folders and download marks work; update files, hibernation and snapshots are not tested. **S9:** tested against a server on this PC, not a real account |
| 9 Rescue and Windows disk | **B2, B7:** sticks are made on image files and checked; no PC was started from one. Sticks from copied files start on UEFI PCs only. **B1:** needs Microsoft's Windows PE add-on, which is not installed here, so it never ran. **B3, B4, B5, X6, X9:** need administrator rights; B5 passed on simulated firmware, the others only show lists or refuse correctly. **C3:** the size plan works, the move is C2. **B6: not built.** Windows recovery has no .NET, which DiskForge needs, and changing it untested could break the recovery of this PC |
| 10 Drive commands | **E2-E4, H8, H13, X2 namespaces:** passed on simulated drives and **locked**. Reading what a drive can do works on both SSDs. Settings of H8 are not yet repeated at start. **H3, H14:** read-only, passed on simulated adapters. **P5:** tested on image files from 60 MB to 64 GB |

**Technology:** stay on the .NET Framework that comes with Windows, so DiskForge remains one small program with nothing to install. The window moves from WinForms to WPF, which supports dark mode, scaling and smoother layouts. The existing engine is kept.

## 5. What cannot be tested safely here

Checked on this PC: Windows 11 Pro, two SSDs in use (Kingston E:, Lexar C:), an empty card reader (F:), about 704 GB free on E:. Windows Sandbox is off. No virtual machine is set up.

| Group | How it is tested | Features |
|---|---|---|
| **A. Safe now** | Read-only, ordinary files, made-up disk images | Health, most recovery, space, folder backup |
| **B. Virtual disk files** | Windows can attach a file on E: as if it were a real disk. Partitioning, formatting, cloning and wiping can be tested on it without touching real drives. **Needs administrator approval** | Most of P, C, E1, A1 |
| **C. Virtual machine** | Anything that must start Windows | Cloned Windows disk, system MBR/GPT, boot repair, rescue USB, Windows To Go, X6 |
| **D. Spare real drives** | A virtual disk does not understand these commands | Sanitize, secure erase, NVMe format, Opal/PSID, HPA, noise and power, SMART on/off, RAID controllers, USB bridges, SD format, real bad sectors, real fake-capacity sticks |

**Assumptions for handling them:**

- The test program refuses any disk that is not a virtual disk file it created itself. Your two SSDs are never write targets.
- Group C waits until you allow Hyper-V, which is included in Windows 11 Pro, and a Windows test image.
- Group D features are built to the published standard, tested against a simulated drive, and shipped **locked and labelled "Not tested on real hardware"**. Each is unlocked only after it passes on a spare drive you supply. If you have none, it stays locked. Ejecting (H11) is the exception since version 2.1, because it changes no data.
- The short self-test (T3) is safe for data, so it can run on your two SSDs after you agree.
- Real bad sectors are simulated. The result is described as simulated.

## 6. Design and icon

Reviewed from screenshots of every page in version 1.0.

| Finding | Effect on you | Change |
|---|---|---|
| **Must fix.** A disk is chosen again on every page | Easy to act on the wrong disk once DiskForge can erase | One drive panel on the left, always visible, with name, size, letters and health. The Windows disk has a lock mark |
| **Must fix.** Only one job at a time, hidden in the footer | Nothing else works during a long scan | Activity panel with every job, time left, pause and cancel |
| **Must fix.** Surface map uses color only | Hard to read for color-blind users | Add patterns, counts and a text list |
| **Should fix.** Menu is a flat list | More than 100 features would not fit | Groups: Home, Health, Test, Partitions, Copy and backup, Recover, Erase, Space, Rescue, Expert |
| **Should fix.** Empty pages show blank tables | No hint what to do next | Short explanation and one main button |
| **Should fix.** All buttons look alike, no icons, no dark mode, dated lists | Feels unfinished | One icon set, light and dark themes, clear main action, sortable lists |
| **Should fix.** No search | Hard to find a feature by name | Search box (Ctrl+K) that also knows terms like "clone" or "format" |

**What works now and stays:** plain wording, the partition bar, the treemap, notes that explain risk.

**Main screens**

- **Home:** one line per drive with health, temperature, free space, last backup and what needs attention.
- **Partitions:** drag the edges on a disk picture. Changes are listed as pending until Apply.
- **Wizards** for clone, restore and erase: source, target, options, review, run. The review shows both disks side by side and what will be lost.
- Every page has loading, empty, error, no-permission and finished states. Full keyboard use, scaling to 200%, contrast of at least 4.5:1.

**Icon:** a round drive platter seen from above on a dark blue rounded square. The platter's arm is a small forge hammer, with one orange spark where it meets the disk. Original drawing, made by hand at 16, 20, 24, 32, 48, 64, 128 and 256 pixels; the smallest sizes keep only platter and spark. Tray versions add a green, amber or red dot with a different shape for each state.

## 7. Safety rules

Kept from version 1.0:

- Never save recovered files or images to the disk being read.
- Ask before any destructive action.
- Deleted files go to the Recycle Bin.

Added for version 2:

1. The Windows disk cannot be erased, formatted, ejected or used as a clone target. Since version 2.1 this also covers resizing, repairing, trimming, drive letters, write protection, write cache and BitLocker, in the window and on the command line. Checking it stays possible. Clean-up, boot menu and ordinary file jobs can still change files on C:, after asking.
2. Before erasing, DiskForge shows model, serial, size, letters and file count, and you type the disk's name. There is no "don't ask again".
3. The disk's identity is checked again just before the first write, in case disks changed.
4. Table changes save a copy of the old partition table first.
5. Moving or resizing can resume after a power cut. Laptops must be plugged in.
6. DiskForge runs without administrator rights and asks only for jobs that need them.
7. The command line needs the disk's serial number for destructive commands.
8. Changing real disks is off until you switch it on in Settings. Since version 2.1 this also covers jobs that work on a drive letter.

## 8. Decisions needed

1. Administrator approval for tests on virtual disk files.
2. Hyper-V and a Windows test image, for the rescue stick, boot repair and cloned Windows disks.
3. A spare SSD, hard disk, USB stick and memory card that may be erased, to unlock the stage 10 commands.
4. Microsoft's Windows PE add-on for the rescue stick.

## 9. Sources

Local: Micron guide, Hard Disk Sentinel help, DMDE help, Acronis help, HDD Regenerator readme, Paragon help, program text and Ghidra results from the first phase. Added in revision 2, all read from the installed folders: AOMEI manual and dynamic disk manual, R-Studio help, SeaTools user guide, language files of Samsung Magician, EaseUS and Seagate Toolkit, and program text of Disk Drill, SanDisk Dashboard, SANDISK app, Kingston SSD Manager, SD Card Formatter, WinDirStat and ValiDrive. Added in revision 3: CrystalDiskInfo's English language file and program text; GSmartControl's manual, release notes, window files and program text.

Web, read in full or in part:
[AOMEI editions](https://www.diskpart.com/compare-edition.html) ·
[AOMEI Standard](https://www.diskpart.com/free-partition-manager.html) ·
[EaseUS help](https://www.easeus.com/support/partition-master/index.html) ·
[EaseUS Pro](https://www.easeus.com/partition-manager/epm-pro.html) ·
[WinDirStat](https://github.com/windirstat/windirstat) ·
[Kingston guide](https://media.kingston.com/support/downloads/Kingston-SSD-Manager-UserGuide_EN.pdf) ·
[SD Formatter](https://www.sdcard.org/downloads/formatter/faq/) ·
[CrystalDiskInfo](https://crystalmark.info/en/software/crystaldiskinfo/crystaldiskinfo-key-features/) ·
[Disk Drill 6](https://www.cleverfiles.com/help/disk-drill-6.html)

Web, from search results only (page not opened):
[Samsung Magician](https://www.samsung.com/us/computing/memory-storage/magician-software/) ·
[SanDisk Dashboard](https://shop.sandisk.com/topics/upgrades/drive-monitoring-sandisk-dashboard) ·
[SanDisk app](https://www.sandisk.com/support/software/sandisk-memory-zone) ·
[Seagate Toolkit](https://www.seagate.com/manuals/backup-plus-ultra-touch/use-toolkit/) ·
[SeaTools](https://www.seagate.com/manuals/software/seatools-bootable/using-seatools/) ·
[ValiDrive](https://www.grc.com/validrive.htm) ·
[R-Studio](https://www.r-tt.com/RStudio.shtml) ·
[Microsoft: NVMe commands](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/stornvme-command-set-support) ·
[Microsoft: driver signing](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/code-signing-reqs)

AOMEI and EaseUS pages list features for all editions. Which edition has which feature could not be read, and does not matter here.
