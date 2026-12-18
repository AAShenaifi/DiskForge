# Contributing to DiskForge

Thank you for helping. This repository holds DiskForge's releases and documentation; the source code is not published here. You
can help by reporting bugs, suggesting ideas and fixing the documentation.

The second part of this page, [For the maintainer](#for-the-maintainer), describes how DiskForge's source is built, tested and
changed. DiskForge changes disks, so a careless change can destroy someone's data; those rules apply to every code change.

## Contents

How you can help:

- [Reporting bugs and ideas](#reporting-bugs-and-ideas)
- [Security and safety problems](#security-and-safety-problems)
- [Documentation fixes](#documentation-fixes)

[For the maintainer](#for-the-maintainer):

- [Setting up](#setting-up)
- [Building and testing](#building-and-testing)
- [Safety rules for every change](#safety-rules-for-every-change)
- [Code style](#code-style)
- [Adding a job](#adding-a-job)
- [Screenshots](#screenshots)
- [Releasing](#releasing)
- [License of contributions](#license-of-contributions)

## Reporting bugs and ideas

Open an issue at <https://github.com/aashenaifi/DiskForge/issues/new/choose> and choose **Bug report**; the form asks for the
details below. For a bug, please include:

- the DiskForge version (`DiskForge.exe version`) and your Windows version;
- what you did, what you expected and what happened;
- if it is about a drive, a **debug bundle**: `DiskForge.exe bundle report.zip --hide` (the `--hide` option leaves out serial numbers
  and names). Check the file before attaching it.

Never attach disk images or recovered files that contain personal data.

## Security and safety problems

If DiskForge changed a disk you did not ask it to change, got past one of its safety checks, or installed an update that should
have been refused, don't open a public issue. Report it privately as described in [SECURITY.md](SECURITY.md).

## Documentation fixes

Fixes to the README and the files in `docs/` are welcome as pull requests. Keep every statement checkable against the program,
and make sure screenshots show no drive serial numbers or personal file names.

## For the maintainer

The sections below describe the DiskForge source code, which is kept outside this repository.

## Setting up

You need Windows 10 or 11 (64-bit). Nothing else: DiskForge builds with the C# compiler included in Windows
(`%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe`). Any editor works; there is no project or solution file.

## Building and testing

```powershell
.\build.cmd          # DiskForge.exe and DiskForge.SelfTest.exe
.\build.cmd test     # build, then run the self-test
```

Close every running DiskForge first: a running copy locks `DiskForge.exe` and the build stops.

**Every change must keep the self-test at 0 failed.** The self-test (`tests\SelfTest.cs` and the `Stage*Test.cs`, `UseTest.cs`,
`CreditTest.cs` files) uses image files, simulated disks, temporary folders and its own settings folder. It reads your real
drives but never writes to them, so it is safe to run on any PC. Add tests for new behaviour in the same style: a group with
`group("Name", () => { ... })` and checks with `Ok(condition, "what is checked")`.

**Real-hardware scripts** (`tests\RealUsbTest.ps1`, `RealRecoverTest.ps1`, `RealProtectBackupTest.ps1`) are for the maintainer.
They only work with two specific USB sticks, recognised by serial number and size, and **they erase those sticks**. Don't edit them
to point at your own drives unless you know exactly what they do. `RealUsbTest.ps1 -Check` only identifies the sticks, and
`-Rehearse` runs its steps on an image file instead. `tests\ProtectTest.ps1` only reads.

## Safety rules for every change

These rules come from [docs/FEATURES.md](docs/FEATURES.md), section 7, and the design in
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). A pull request that breaks one of them won't be merged.

1. **All writes to disks, volumes or images go through `Guard.Open` in `src\Write.cs`.** Don't open a device for writing anywhere
   else.
2. **Keep the Windows disk blocked** for erasing, formatting, resizing, repairing, ejecting and as a clone target.
3. **Keep real-disk changes off by default** (`write.real`) and keep the protected-disk list working.
4. **Destructive jobs ask for a typed confirmation**: the disk's name in the window, its serial number on the command line. No
   "don't ask again".
5. **Never save recovered files or images to the disk being read.**
6. **Pass-through commands to drives must be read commands** unless the job is explicitly a drive command (`WinRaw.Reads()`).
7. **Native only:** don't start other programs (`diskpart`, `format`, `robocopy`, ...) and don't copy code, data or artwork from
   other apps. Implement formats from public documentation and name the source.
8. **Keep the author credit.** It is required by the license ([NOTICE.md](NOTICE.md)); the self-test checks it.

## Code style

- **C# 5.** The compiler in Windows supports C# 5 only: no string interpolation (`$"..."`), no `?.`, no `nameof`, no
  expression-bodied members. The build fails otherwise.
- **.NET Framework 4** classes only, plus WPF for the window. No NuGet packages.
- **Engine or window?** Code that does work goes in an engine file (listed in `ENGINE` in `build.cmd`) so the self-test can reach it.
  Only page and control code goes in `Shell.cs`, `Pages*.cs` and `Controls*.cs`. A new engine file must be added to `ENGINE`.
- **Start each file with a comment** that says what it contains, and comment *why* where the reason isn't obvious.
- **Match the existing layout**: compact members, `Util`, `U` and `Bin` helpers, LF line endings, UTF-8.
- **Messages are plain English for non-experts**: say what happened and what to do next, in full sentences. Don't blame the user.
- **Catch specific exceptions** (`IOException`, `UnauthorizedAccessException`, ...), not `Exception`, unless you rethrow.

## Adding a job

1. Pick the `Tools*.cs` file of the matching stage, or add a new collection with a static `All()` and register it in
   `Setup.Run` in `src\Parts.cs` (`Toolbox.Parts.Add(YourTools.All)`).
2. Declare a `Tool` with its id, menu group, title, feature id, explanation, button text and fields (`In`), and the code in `.Does(...)`.
   The window form and the command-line options are generated from it.
3. If it writes, open the target with `Guard.Open` and run the change inside a `Journal` (`Journal.Run`).
4. Update the feature's state in `src\features.txt` if it becomes available.
5. Add self-test checks, run `.\build.cmd test`.

## Screenshots

README screenshots are in `docs\images`. To refresh them with the current build, close DiskForge and run:

```powershell
.\tools\screenshots.ps1                               # home, partitions, recover, image, cli, settings
.\tools\screenshots.ps1 -Pages health -Disk 1 -Wait 8 # drive health, for a drive that reports health data
.\tools\screenshots.ps1 -Pages home -Theme light       # home-light.png, without changing your own theme
```

The Activity panel (`docs\images\activity.png`) needs a running job, so it is captured by hand: start a read-only job such as
**Test > Surface scan** (it only reads), select **Show activity** at the bottom, press Win+Shift+S, choose **Window**, click the DiskForge window,
and save the picture as `docs\images\activity.png`. Then replace the "Screenshot to come" cell in README.md with
`![The Activity panel with a running job](docs/images/activity.png)`.

It opens each page in its own window, captures only that window and closes it again. Check every picture before committing it:
drive serial numbers and file names can appear on some pages. Older captures from earlier builds are kept in `docs\screenshots`.

## Releasing

Maintainers only; it needs the release signing key, which is never in the repository.

1. Raise `AppInfo.Version` in `src\Services.cs` (for example `"2.3"`).
2. Run `.\tools\release.ps1`. It checks the key, runs `build.cmd test`, and writes `DiskForge.exe`, `DiskForge.exe.sha256` and
   `DiskForge.exe.sig` to `release\v<version>\`. It stops if the build or self-test fails.
3. Run `.\tools\release.ps1 -Publish` (needs the GitHub CLI, signed in) to create the GitHub release `v<version>` with those three
   files, or upload them by hand. Installed copies find it at their next check.

The key is made once with `.\tools\release.ps1 -NewKey`. A new key makes installed copies refuse later updates, so the script
refuses to replace an existing one.

## License of contributions

DiskForge is licensed under the GPL version 3 with an attribution term ([LICENSE](LICENSE), [NOTICE.md](NOTICE.md)). By sending a
contribution you agree that it is licensed under the same terms.
