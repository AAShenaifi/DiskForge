<p align="center">
  <img src="docs/images/logo.png" alt="DiskForge logo" width="128" height="128">
</p>

<p align="center">
  <img src="docs/images/home.png" alt="DiskForge home page with four drives" width="760">
</p>

<h1 align="center">DiskForge</h1>

<p align="center">
  <b>One Windows program for drive health, testing, partitions, backups, file recovery, erasing and disk space.</b><br>
  Native code only: DiskForge never starts another program to do its work.
</p>

<p align="center">
  <a href="https://github.com/aashenaifi/DiskForge/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/aashenaifi/DiskForge?label=release"></a>
  <a href="LICENSE"><img alt="License: GPL-3.0 with attribution term" src="https://img.shields.io/badge/license-GPL--3.0%20%2B%20attribution-blue"></a>
  <img alt="Platform: Windows 10 and 11" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6">
  <img alt=".NET Framework 4" src="https://img.shields.io/badge/.NET%20Framework-4.x-512BD4">
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#why-diskforge">Why DiskForge</a> ·
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#safety">Safety</a> ·
  <a href="#limits">Limits</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#releases-and-updates">Releases</a>
</p>

---

> This repository holds DiskForge's **releases and documentation**. The source code is not published here.

## What DiskForge is

DiskForge is a desktop program for Windows 10 and 11, written in C# (WPF, .NET Framework 4). It combines jobs that usually need a
dozen separate tools: reading SMART and NVMe health, surface and fake-capacity tests, partition changes, disk images and backups,
recovering deleted files from many file systems, wiping, and finding what fills a disk.

Two design rules shape it:

- **Native.** Everything is DiskForge's own code, using functions built into Windows. It never runs `diskpart`, `format`,
  `robocopy` or any other program behind the scenes. Open formats (NTFS, ext4, APFS and others) are implemented from their
  public documentation.
- **Safe by default.** Changing real disks is switched off until you turn it on, the Windows disk is blocked for destructive jobs,
  and every write goes through one guarded place in the code. See [Safety](#safety).

The same engine drives the window and a full command line, so everything you can do with the mouse you can also script.

> **Status.** DiskForge is version 2.2 and still growing. Its plan lists 114 features: 47 are **available**, 65 are **partly
> available**, 1 is not built yet and 1 cannot be built. The **All features** page in the app (or `DiskForge features`) shows the
> state of each one. The full plan is in [docs/FEATURES.md](docs/FEATURES.md).

## Quick start

1. Download `DiskForge.exe` from the [latest release](https://github.com/aashenaifi/DiskForge/releases/latest).
2. Run it. There is no installer. If Windows SmartScreen warns you, choose **More info** > **Run anyway** (the program is not
   code-signed).
3. Pick a drive on the left. **Home** shows the health, temperature and free space of every drive. Press **Ctrl+K** to search for
   any feature.

Changes to real disks are off until you turn them on in **Settings**, so looking around is safe. On the command line:

```bat
start /wait "" DiskForge.exe drives
DiskForge.exe health --disk 0 --json
DiskForge.exe help
```

More in [Installation](#installation) and [Usage](#usage).

## Why DiskForge

- **One program instead of a dozen.** Drive health, tests, partitions, disk images and backups, file recovery, wiping and disk
  space are in one window.
- **Native code only.** DiskForge never runs `diskpart`, `format`, `robocopy` or any other program behind the scenes.
- **Safe by default.** Changes to real disks are off until you turn them on, the Windows disk is blocked for destructive jobs, and
  every write goes through one guarded place. See [Safety](#safety).
- **The window and the command line do the same things.** One engine drives both, and every command can answer in JSON.
- **Signed updates.** A new version is installed only if it matches its SHA-256 checksum and the DiskForge release signature, and
  the old version comes back if the new one does not start.
- **Portable if you want.** One empty file next to the program keeps all settings and logs beside it.

## Features

The groups below follow the app's menu. Feature IDs (such as `H2`) match the **All features** page.

| Group | What it covers |
|---|---|
| **Health** | Drive list and details; SMART, NVMe health and drive features; USB drives through their adapter (with administrator rights); error, self-test and temperature logs; alerts by tray balloon, sound and e-mail; trends and a lifetime estimate; drive check-up; safe eject; drives of other PCs and NAS units; reports and a debug bundle |
| **Test** | Read-only surface scan; seek, speed and two-minute checks; fake-capacity test for USB sticks and cards; the drive's own self-tests; repair and write tests |
| **Partitions** | Plan changes and see the result before anything is written: create, delete, resize, move, format (NTFS, FAT32, exFAT, ReFS, ext2/3/4), check and repair, MBR and GPT conversion, letters, labels, TRIM and defragment, undo journal |
| **Copy and backup** | Disk images with verification; clone and rescue copies of failing disks; folder backups (full, incremental, differential) with schedules; mirror and two-way sync; photo and card import; virtual disks (VHD, VHDX and others) |
| **Recover** | Deleted files with names on NTFS, FAT and exFAT, ext2/3/4; HFS+, APFS and btrfs; search by file type without a file system; lost partitions; RAID 0/1/4/5/6/10, spanned sets, LVM and mdadm; BitLocker volumes (read-only); deletion protection; forensic log |
| **Erase** | Wipe a disk, partition or free space, with proof; shred files; drive-level sanitize and secure erase; encrypted vault |
| **Space** | Fast scan with boxes, rings and layers; duplicates; saved scans to compare; junk clean-up; moving programs to another drive; startup programs |
| **Rescue** | Bootable USB sticks from ISO files, boot menu and UEFI boot entries |
| **Expert** | Disk editor, NVMe tools, cluster map, system report, Windows 11 readiness check, command line |

Around all of it: a job queue (several jobs at once, one per disk, with pause and resume), schedules through Windows Task Scheduler,
light and dark themes, a tray icon that can show drive temperatures, optional start with Windows, portable mode and signed
automatic updates.

## Screenshots

All screenshots are real captures of DiskForge 2.2 on the author's PC, in the dark theme unless marked light. Older captures from earlier builds are kept with the source, in
`docs/screenshots`.

| | |
|---|---|
| ![Drive health for an NVMe SSD: status Good, 94 %, 66 °C, a table of NVMe values and a temperature history chart](docs/images/drive-health.png) | ![Partitions page: the current layout, the layout after planned changes, and the Pending changes panel](docs/images/partitions.png) |
| **Drive health**: status, temperature, every value explained, and its history | **Partitions**: plan changes first, nothing is written before Apply |
| ![Recover files page with where to look, volume, what to search for, and filters](docs/images/recover-files.png) | ![Disk image page with the source, a verify option and the Create image button](docs/images/disk-image.png) |
| **Recover files**: searching only reads the disk | **Disk image**: every sector into one file, read back to verify |
| ![Command line page showing the start of the command-line help](docs/images/command-line.png) | ![Settings page: appearance, jobs, watching your drives, closing the window, start with Windows](docs/images/settings.png) |
| **Command line**: the same jobs without the window | **Settings** |
| ![Home page in the light theme with the drive list and partition bars](docs/images/home-light.png) | **[Screenshot to come: `docs/images/activity.png`]**<br>The Activity panel with a running job. See [CONTRIBUTING.md](CONTRIBUTING.md#screenshots). |
| **Home**, light theme | **Activity panel** with a running job |

## Installation

**Requirements:** Windows 10 or 11 (64-bit). DiskForge uses .NET Framework 4, which is part of Windows 10 and 11. Nothing else is
needed.

1. Download `DiskForge.exe` from the [latest release](https://github.com/aashenaifi/DiskForge/releases/latest).
2. Put it in a folder of your choice and run it. There is no installer.
   - If you plan to use **Start as administrator** (needed for USB drive temperatures at sign-in), put it in
     `C:\Program Files\DiskForge\`. DiskForge warns you if other programs could replace the file in its current folder.
3. Windows SmartScreen may warn you the first time, because `DiskForge.exe` is not code-signed. Choose **More info** >
   **Run anyway** if you downloaded it from the release page above.

DiskForge runs with normal rights and asks for administrator rights only for jobs that need them (the **Restart as administrator**
button in the top bar).

**Portable mode:** create an empty file named `DiskForge.portable` next to `DiskForge.exe`. Settings and logs then go to a
`DiskForge data` folder beside the program instead of your user profile. Start with Windows and schedules are off in portable mode.

## Usage

### In the window

Pick a drive on the left, then a page from the menu. Press **Ctrl+K** to search for any feature (for example "clone" or
"format"). Long jobs run in the queue; **Show activity** at the bottom shows their progress and log. Closing the window keeps
DiskForge running next to the clock unless you change that in **Settings**.

Start options:

```powershell
DiskForge.exe --page health            # open on a page (page ids: home, health, partitions, recover, image, settings, ...)
DiskForge.exe --page health --disk 1   # ... with disk 1 selected
DiskForge.exe --tray                   # start hidden, next to the clock
```

### On the command line

`DiskForge.exe` is a window program, so `cmd.exe` doesn't wait for it. Use `start /wait` or pipe the output:

```bat
start /wait "" DiskForge.exe drives
DiskForge.exe health --disk 1 | more
```

Examples taken from `DiskForge.exe help`:

```bat
DiskForge.exe drives                          :: list drives and partitions
DiskForge.exe health --disk 0 --json          :: health as JSON
DiskForge.exe report C:\Reports\pc.html --hide  :: HTML report without serial numbers
DiskForge.exe scan 1 --area first10           :: read-only surface scan of the first 10 %
DiskForge.exe capacity H:\ --size all         :: fake-capacity test: write, verify, delete test files
DiskForge.exe image 3 D:\Images\stick.img     :: copy every sector of disk 3 into an image file
DiskForge.exe recover E: --to D:\Recovered    :: save deleted files to a different disk
DiskForge.exe duplicates D:\Photos --min 1    :: files with identical content, 1 MB and larger
DiskForge.exe schedule add health daily --at 09:00
DiskForge.exe jobs                            :: every other job; each explains itself: find --help
```

`SOURCE` is a disk number (`0`), a volume (`E:`) or an image file. Add `--json` to any command for JSON output. Commands that change
files or settings need `--yes`; commands that erase or rewrite a disk also need its serial number.

**Exit codes:** `0` finished, `1` finished and found a problem, `2` failed or wrong use, `3` not built yet, `4` needs administrator
rights, `9` DiskForge refused to start because its program file or author credit was changed.

## Configuration

Most options are on the **Settings** page and are saved to `%LOCALAPPDATA%\DiskForge\settings.json` (or `DiskForge data\` in
portable mode).

| Setting | Default | Notes |
|---|---|---|
| Theme, text and button size | Same as Windows, 100 % | Light and dark themes |
| Jobs at the same time | 3 | 1 to 8. Two jobs never use the same disk at once |
| Check drives every / usual temperature limit | 10 minutes, 70 °C | How often health is read in the background, and when to warn. Limits per drive are on the Alerts page |
| When I close the window | Keep running next to the clock | Or minimize to the taskbar, or exit |
| Show each drive's temperature next to the clock | Off | |
| Start with Windows, wait before starting | Off, 1 minute | Uses a Windows Task Scheduler task in the `\DiskForge` folder |
| Start as administrator | Off | Needed for USB temperatures at sign-in. Needs DiskForge to run as administrator once to set it up |
| Allow changes on real disks | **Off** | Every job that changes a real disk or drive letter is refused until you turn this on |
| Check for updates when DiskForge starts | On | At most once a day |

Other files in the same folder: `jobs.log` (every finished job, with result and drive temperatures), `update.log`,
`background.log` (scheduled checks).

**Protected disks:** `C:\ProgramData\DiskForge\protected-disks.txt` lists disks DiskForge never changes, recognised by serial number
and size. Manage it with `DiskForge.exe protect-disk list` and `protect-disk add|remove N --yes` (administrator).

**Environment variables** (used by the tests): `DISKFORGE_DATA` points the settings folder elsewhere, `DISKFORGE_PROTECTED` the
protected-disk list.

## Safety

DiskForge reads by default and writes only when you clearly ask. From the safety rules in [docs/FEATURES.md](docs/FEATURES.md):

- **Changes to real disks are off** until you switch them on in Settings.
- **The Windows disk** cannot be erased, formatted, resized, repaired, ejected or used as a clone target. Checking it stays possible.
- **Before erasing**, DiskForge shows the model, serial, size, letters and file count, and you type the disk's name. There is no
  "don't ask again". On the command line, destructive commands need the disk's serial number.
- **The disk's identity is checked again** just before the first write, in case disks were swapped.
- **Partition table changes** save a copy of the old table first, and moves and resizes can resume after a power cut.
- **Recovered files and images** are never saved to the disk being read.
- **Protected disks** on the list above are never changed.

In the code, every write to a disk, volume or image goes through one class (`Guard` in `src/Write.cs`). Read-only parts, such as the
file system readers, health reading and recovery, have no way to write.

## Limits

- **Still growing.** Of the 114 planned features, 65 are only partly available, 1 is not built yet and 1 cannot be built. The
  **All features** page in the app shows the state of each one.
- **Writing to physical disks is not yet tested on real hardware.** Partition changes, formatting and cloning to a disk go through
  code that is marked as untested on real disks; the Partitions page says so too. Image files are tested.
- **Windows 10 and 11, 64-bit, only.**
- **English only.**
- **Not code-signed**, so SmartScreen may warn you the first time.
- **USB drives** show health data and temperatures only when DiskForge runs as administrator.

## Troubleshooting

- **SmartScreen blocks the program.** Choose **More info** > **Run anyway**, but only for a file downloaded from the
  [release page](https://github.com/aashenaifi/DiskForge/releases/latest).
- **A USB drive shows "No data".** Its health is read through the USB adapter, which needs administrator rights: use **Restart as
  administrator** in the top bar. For temperatures from the moment you sign in, turn on **Start as administrator** in Settings.
- **A job that changes a disk is refused.** **Allow changes on real disks** is off in Settings, the disk is the Windows disk, or it
  is on the protected-disk list. See [Safety](#safety).
- **`cmd.exe` shows nothing or doesn't wait.** `DiskForge.exe` is a window program: use `start /wait "" DiskForge.exe ...` or pipe
  the output, as in `DiskForge.exe drives | more`.
- **Exit code 4** means the command needs administrator rights. **Exit code 9** means DiskForge refused to start because its program
  file or author credit was changed: download it again from the release page.
- **Still stuck?** Open a [bug report](https://github.com/aashenaifi/DiskForge/issues/new/choose).

## Privacy

DiskForge has no telemetry and sends no usage data. It uses the network only for these features:

| Feature | Connects to | When |
|---|---|---|
| Update check | GitHub, over HTTPS | At start (at most once a day, if **Check for updates when DiskForge starts** is on) or when you choose **Check for updates** |
| E-mail alerts | The mail server you enter | Only if you set up alerts by e-mail |
| Cloud storage scan | The S3, Azure or WebDAV address you enter | When you run it |
| Sharing a disk with another PC | Listens on a port (47611 unless you change it) for PCs that know the code | Only while that job runs; you choose **Only this PC** or **Other PCs in my network** |
| Other PCs | A shared folder you choose, where each PC writes a small status file | When you use that page |

The update check identifies itself only as `DiskForge/<version>`. Reports and debug bundles can leave out serial numbers
(**Hide serial numbers in reports**, or `--hide` on the command line).

## How it works

A longer explanation of the components and design decisions is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). In short:

- **Engine and window are separate.** All jobs live in engine files that compile into both `DiskForge.exe` and the self-test. The
  window (`Shell.cs`, `Pages*.cs`, `Controls*.cs`) only builds pages on top of them.
- **One description per job.** Each job is declared once (`Tool` in `src/Tools*.cs`) with its fields. The window builds its form
  from that description and the command line builds its options from it, so both always offer the same thing.
- **Jobs run in a queue** (`src/Jobs.cs`): several at once, never two on the same physical disk, with pause, resume, cancel and time
  left.
- **Health** is read through Windows storage queries, ATA SMART, NVMe health logs and, with administrator rights, SCSI pass-through
  to USB adapters (SAT, JMicron, ASMedia, Realtek). Every pass-through command is checked to be a read command before it is sent.
- **Foreign file systems** (ext, HFS+, APFS, btrfs, XFS, UFS and others) and image formats (VHD/VHDX, VMDK, QCOW2, VDI, E01, DMG) are
  read by DiskForge's own readers, written from public documentation.
- **Scheduled checks** use Windows Task Scheduler, which starts `DiskForge.exe --background` itself.
- **Updates** come from this repository's GitHub releases, over HTTPS, and are installed only when the download matches its SHA-256
  checksum and carries the DiskForge release signature.

## Source code

The source code is not published in this repository. [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) describes how it is organised
and built: DiskForge builds with the C# compiler that ships with Windows, without Visual Studio, and its self-test runs about 890
checks that read the PC's real drives but write only to image files and temporary folders.

## Releases and updates

Releases are published on [GitHub Releases](https://github.com/aashenaifi/DiskForge/releases). Each release has three files:
`DiskForge.exe`, `DiskForge.exe.sha256` and `DiskForge.exe.sig`. DiskForge checks for a newer release at start-up (at most once a
day, and only if that setting is on) or when you choose **Check for updates** in Settings or the tray menu. It then:

1. downloads the three files over HTTPS;
2. checks the SHA-256 checksum, the RSA signature against the release key built into DiskForge, and the program's own seal;
3. waits until no job is running, closes, swaps the program file (asking for administrator rights only if its folder needs them),
   keeps the old one as `DiskForge.exe.bak`, and starts the new version;
4. puts the old version back if the new one does not start.

The maintainer builds, signs and publishes each release; see [CONTRIBUTING.md](CONTRIBUTING.md#releasing).

## Contributing

Bug reports and ideas are welcome in [GitHub Issues](https://github.com/aashenaifi/DiskForge/issues); the bug report form asks for
what helps most. Since the source code is not published here, the most useful help is a clear bug report, an idea or a
documentation fix. See [CONTRIBUTING.md](CONTRIBUTING.md).

A problem that could damage data or get past a safety check should be reported privately: see [SECURITY.md](SECURITY.md).

## License

DiskForge is free software under the **GNU General Public License version 3** ([LICENSE](LICENSE)), with one additional term under
section 7(b): the author attribution **"Made by aashenaifi (aashenaifi.com)"** must stay visible in the program and in any modified
version. See [NOTICE.md](NOTICE.md).

Copyright © 2026 aashenaifi. **Made by aashenaifi ([aashenaifi.com](https://aashenaifi.com))**
