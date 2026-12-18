# How DiskForge works

This document explains DiskForge's main parts and the decisions behind them. It is written for people who want to read or change
the code. For what DiskForge does, see the [README](../README.md); for the full feature plan, see [FEATURES.md](FEATURES.md).

> The source code this document describes is not published in this repository. File, class and folder names are given so the
> design can be followed; they are not links.

## Contents

- [Design rules](#design-rules)
- [The build](#the-build)
- [Source layout](#source-layout)
- [Engine and window](#engine-and-window)
- [Jobs: one description, two front ends](#jobs-one-description-two-front-ends)
- [Writing to disks: Guard and the journal](#writing-to-disks-guard-and-the-journal)
- [Reading disks, file systems and images](#reading-disks-file-systems-and-images)
- [Drive health](#drive-health)
- [The job queue](#the-job-queue)
- [Program start, tray and background mode](#program-start-tray-and-background-mode)
- [Settings and data files](#settings-and-data-files)
- [Author credit and program seal](#author-credit-and-program-seal)
- [Updates](#updates)
- [Tests](#tests)
- [Known limits](#known-limits)

## Design rules

These come from the assumptions in [FEATURES.md](FEATURES.md) and explain many choices in the code:

1. **Native means DiskForge's own code**, using functions built into Windows. DiskForge never starts another program, including
   hidden ones such as `diskpart`, `robocopy` or `format`.
2. **No code, artwork or file is copied from other apps.** Open formats (NTFS, ext4, APFS and so on) are written from public
   documentation.
3. **One version of each job**, covering the best of the tools it replaces.
4. **Features that need a kernel driver or undocumented vendor commands are not built**, and the app says so instead of
   opening another program (see section 3 of FEATURES.md).
5. **Reading is the default.** Writing is concentrated in one place and refused unless every safety check passes.

## The build

DiskForge has no project file. `build.cmd` calls the C# compiler that ships with Windows
(`%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe`) in this order:

1. **`tools\MakeIcon.cs`** draws the icon in code (`src\IconArt.cs`) and writes `src\DiskForge.ico`.
2. **`DiskForge.SelfTest.exe`** is compiled from the engine files plus `tests\*.cs`. Some source files (`Pages.cs`, `Shell.cs`) and
   data files are embedded as resources, so the tests can check the window code without compiling it.
3. **`DiskForge.exe`** is compiled from the engine files plus the window files, with `src\app.manifest` (runs with normal rights,
   `asInvoker`) and the icon.
4. **`tools\Seal.cs`** is compiled, run once to write a hash of the finished `DiskForge.exe` into the file itself, then deleted.
   See [Author credit and program seal](#author-credit-and-program-seal).

`build.cmd test` then runs the self-test. Because the self-test is built first, a lock on `DiskForge.exe` (a copy still running)
stops the build after the self-test was already replaced; close DiskForge before building.

## Source layout

```text
DiskForge/
├── build.cmd            Builds the icon, the self-test, DiskForge.exe, then seals the exe
├── src/                 All program code
│   ├── Core.cs          Device access, drive inventory, health
│   ├── Write.cs         The only place that writes to disks (Guard)
│   ├── Tools*.cs        Job descriptions, one file per stage (used by window and command line)
│   ├── FileSys*.cs, Recover.cs, Containers.cs, Layers.cs, Carve.cs
│   │                    Read-only file system, image and RAID readers; recovery
│   ├── PartEdit.cs, MakeFs.cs, Volumes.cs, VDisk.cs, CopyDisk.cs, Erase.cs, Pack.cs
│   │                    Partitions, file system creation, copies, wiping, DiskForge's backup format
│   ├── Jobs.cs, Schedule.cs, Services.cs, Monitor.cs, Reports.cs
│   │                    Job queue, scheduled tasks, settings, alerts and trends, reports
│   ├── Cli.cs           Command line
│   ├── Update.cs        GitHub updates and the installer helper
│   ├── Credit.cs        The author credit and the program seal
│   ├── Shell.cs         Main window, tray icon and program start (window only)
│   ├── Pages*.cs, Controls*.cs, Styles.xaml
│   │                    Pages and controls (window only)
│   ├── Theme.cs, IconArt.cs
│   │                    Colours of both themes, and the icon drawn in code
│   └── features.txt, smart.txt, credit.txt, update-key.txt, app.manifest
│                        Data built into the program
├── tests/               Self-test (C#) and real-hardware test scripts (PowerShell)
├── tools/               Build and release helpers: MakeIcon.cs, Seal.cs, release.ps1, screenshots.ps1
├── docs/                Feature plan, architecture, test results, screenshots
├── backup/              Snapshots of earlier versions (kept locally, not part of the repository)
└── release/             Built release files (not part of the repository)
```

Every source file starts with a comment that says what it contains.

## Engine and window

The `ENGINE` list in `build.cmd` holds every file that does real work. It compiles into both executables, so everything the app
can do is reachable from the tests. Only these files are window-only:

| File | Role |
|---|---|
| `Shell.cs` | Main window, drive panel, menu, search, theme, activity panel, tray icon, program start (`Main`) |
| `Pages.cs` ... `Pages8.cs` | The pages. `Pages.cs` holds the menu (`Pages.All()`) and the page base class |
| `Controls.cs`, `Controls2.cs` | Tables, notices, dialogs, drawn controls (disk bar, scan map, treemap, charts) |
| `Styles.xaml` | WPF styles |

Colours live in `Theme.cs` (an engine file), not in the window, so the tests can check the contrast of both themes.

Every source file starts with a comment that says what it contains. The numbered `Tools*.cs` and `Pages*.cs` files follow the
build stages in FEATURES.md, section 4. There is no `Pages6.cs`.

## Jobs: one description, two front ends

Each job is declared once as a `Tool` (`src\Tools.cs` defines the type; `Tools3.cs` to `Tools10.cs`, `Eject.cs` and others add
jobs). A `Tool` has an id, its menu group, a title, a feature id, an explanation, its fields (`In`) and the code that runs it
(`Does`).

- The **window** turns the fields into a form (`Pages5.cs`, the form page every job gets).
- The **command line** (`Cli.cs`) turns the same fields into options, and `DiskForge.exe <job> --help` prints them.

So the window and the command line always offer the same jobs with the same checks. Jobs that never need a typed confirmation can
be saved and run again by hand or on a schedule (`Saved.cs`).

## Writing to disks: Guard and the journal

`src\Write.cs` is **the only place in DiskForge that writes to disks, volumes or images**. Every job opens its target through
`Guard.Open`, which refuses unless:

- the target is not the Windows disk;
- changes to real disks are switched on in Settings (`write.real`, off by default);
- the disk is not on the protected list (`C:\ProgramData\DiskForge\protected-disks.txt`, changeable only by administrators; if the
  list cannot be read, every real disk is refused);
- the disk is still the one that was shown to you (identity checked again just before writing);
- DiskForge has administrator rights (for physical disks);
- Windows has let go of the disk's volumes (open files stop the job before anything is written).

Destructive jobs also ask you to type the disk's name; the command line asks for the serial number.

Changes run inside a **`Journal`**: before an area is overwritten, its old content is written to an undo file (`*.dfundo`), and the
journal reaches the disk before the change does. After an error the old content is put back at once; after a power cut the change
can be undone whenever the cut came. Large moves on the same disk (`Mover`) save their progress after each step and never take a
step larger than the distance, so the source of an unfinished step always still exists.

Simulated disks (`MemDisk`, `FileDisk`) let the tests cut the "power" at any write (`PowerCut`) and check that undo always works.

## Reading disks, file systems and images

Readers only read. They are stacked: a source (a physical disk, a partition slice, or an image file) feeds the layer finder,
which feeds file system readers.

| Layer | Files | Covers |
|---|---|---|
| Image formats | `Containers.cs` | split raw, VHD, VHDX, VMDK, QCOW2, VDI, E01, DMG |
| Volumes and layers | `Layers.cs` | partition tables, RAID sets, LVM, mdadm |
| Encryption | `Locked.cs` | BitLocker, opened with a password or recovery key, read-only; keys stay in memory |
| File systems | `Recover.cs` (NTFS), `FileSys.cs` (FAT, exFAT, ext2/3/4, optical), `FileSys2.cs` (HFS+, APFS, btrfs, XFS, UFS) | listing files, also deleted ones |
| Without a file system | `Carve.cs` | finds files by their internal structure and walks each one to its real end |

`Find.cs` adds sessions (save and reopen a recovery), lost partitions, RAID files, other PCs and deletion protection.

## Drive health

`Core.cs` (`Smart.Read`) asks each drive in turn, using what works for its bus:

Depending on the drive's bus:

1. **NVMe** health log through a Windows storage query.
2. **ATA SMART** through Windows' SMART commands, with attribute names and meanings from `src\smart.txt` (DiskForge's own drive knowledge table).
3. **USB drives**, with administrator rights only: SCSI pass-through to the USB adapter, using SAT ATA pass-through or the JMicron,
   ASMedia or Realtek NVMe bridge commands (`UsbHealth` in `Commands.cs`). The kind of adapter is remembered per drive, and a drive
   that answers nothing is not asked again for 30 minutes.
4. **Temperature only**, through the Windows device-temperature query, when nothing else gave one.

Every pass-through command passes `WinRaw.Reads()`, which lets only read commands through. Most USB sticks and card readers have no
sensor and report nothing; DiskForge says so instead of guessing.

`Monitor.cs` keeps the history: trends, a lifetime estimate, per-drive limits, alert history and e-mail alerts.

## The job queue

`Jobs.cs` runs several jobs at once (Settings, 1 to 8, default 3) but **never two on the same physical disk**, because that slows
both down. Jobs can be paused, resumed and cancelled, show time left, and write a line to `jobs.log` when they finish (result and the
drive temperatures during the job).

## Program start, tray and background mode

`Program.Main` in `Shell.cs` decides what a start means:

| Arguments | What happens |
|---|---|
| none, `--tray`, `--page ID`, `--disk N`, `--image FILE` | the window (one per user; a second plain start shows the existing window) |
| `--background KIND` | a scheduled check, started by Windows Task Scheduler; no window |
| `--update-run`, `--update-swap`, `--update-restore`, `--updated` | steps of an update, see [Updates](#updates) |
| anything else | the command line |

Before any of these, `Credit.StartProblem` checks the program file; see the next sections.

Closing the window follows the **When I close the window** setting (`CloseRule` in `Services.cs`): keep running next to the clock
(default), minimize to the taskbar, or exit. Start with Windows and scheduled checks are Task Scheduler tasks in the `\DiskForge`
folder (`Schedule.cs`). The optional administrator start uses the "highest" run level; if other programs could replace
`DiskForge.exe` in its folder (`Scheduler.Replaceable`), DiskForge explains the risk and asks first, recommending
`C:\Program Files`.

## Settings and data files

`Store` (`Services.cs`) keeps settings in `settings.json` in `%LOCALAPPDATA%\DiskForge`. A file named `DiskForge.portable` next to
the program switches to a `DiskForge data` folder beside it. The environment variable `DISKFORGE_DATA` overrides the folder; the
tests use it to stay away from real settings.

## Author credit and program seal

The credit "Made by aashenaifi (aashenaifi.com)" is required by the license ([NOTICE.md](../NOTICE.md)) and has no setting. It is
stored in several independent forms that must agree: the text in `Credit.cs`, its SHA-256 hash, an encoded copy in `Theme.cs`
(`Palette.Mark`), and the embedded resource `credit.txt`.

- **At start** (`Program.Main`, the window constructor and every command), DiskForge refuses to run if these disagree.
- **The seal**: the build writes a SHA-256 of the whole finished `DiskForge.exe` into a reserved area of the file. At start, a
  missing or wrong seal also stops DiskForge (exit code 9). So a change to any byte of the program, including the credit text, is
  found.
- **In the window**, a timer checks every 2 seconds that the credit is drawn readably (`Credit.Hidden`): size, font, contrast,
  opacity, position, and that nothing in the window covers it. It repairs what it can and otherwise shows a warning that can't be
  closed. The title bar and tray tooltip carry the credit too.

What this can't stop: anyone with the source can remove these checks and rebuild, and a skilled person can patch both checks out of
the binary. Other programs' windows covering the credit are not detected.

## Updates

`Update.cs` holds two parts:

- **`Update`** reads `https://api.github.com/repos/aashenaifi/DiskForge/releases/latest` (drafts and pre-releases are ignored),
  compares versions numerically, and downloads `DiskForge.exe`, `.sha256` and `.sig`, over HTTPS only, also after redirects.
  `Refuse` accepts a download only if it is a Windows program, matches its checksum, is signed with the RSA key whose public half is
  `src\update-key.txt`, and carries an intact seal and credit.
- **`Installer`** does the swap. A running program can't replace itself, so DiskForge copies itself to the update folder and starts
  that copy with `--update-run`. The copy waits for DiskForge to end, checks the new file again, replaces `DiskForge.exe` with
  `File.Replace` (keeping `DiskForge.exe.bak`), starts the new version and waits for it to report that it started. If it doesn't,
  the old version is put back and started. When the program folder needs administrator rights, only the swap and the way back run
  elevated. Only a file called `DiskForge.exe` is ever replaced, and nothing is installed while a job runs.

Releases are signed with `tools\release.ps1`; the private key stays outside the repository.

## Tests

- **Self-test** (`tests\SelfTest.cs` and `Stage*Test.cs`, `UseTest.cs`, `CreditTest.cs`): about 890 checks, run with
  `build.cmd test`. They use image files, simulated disks, temporary folders and their own settings folder. They read the PC's real
  drives (for example, that every real USB drive answers health questions without errors) but don't write to them.
- **Real-hardware scripts** (`tests\Real*.ps1`): run by hand on the maintainer's PC, against two specific USB sticks recognised by
  serial number and size. They **erase those sticks**. Their results are kept in `docs\realtest-*.txt`.
- **`tests\ProtectTest.ps1`** checks the protected-disk list against the PC's drives; it only reads.

## Known limits

- Writing to physical disks (partition changes, formatting, cloning to a disk) goes through `DeviceDisk`, which is marked in the
  code as **not yet tested on real hardware**; the Partitions page says so too. Image files and the two test sticks are tested.
- 65 of the 114 planned features are only partly available. The **All features** page lists them.
- The interface is English only.
