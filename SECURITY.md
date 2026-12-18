# Security policy

DiskForge reads and changes disks, so a bug in one of its safety checks can destroy data. Please report such problems privately,
so they can be fixed before others learn how to trigger them.

## Reporting a problem privately

Use GitHub's private reporting: open this repository's **Security** tab and choose **Report a vulnerability**, or go straight to
<https://github.com/aashenaifi/DiskForge/security/advisories/new>. Only the maintainer can see the report.

If the **Report a vulnerability** button is not shown, open an issue that says only that you have a security report, without any
details, and wait for a reply about where to send them.

Please include:

- the DiskForge version (`DiskForge.exe version`) and your Windows version;
- what you did, step by step, and what DiskForge did;
- which disk, volume or file was affected, and whether DiskForge ran as administrator.

Leave out drive serial numbers and personal files. Never attach disk images or recovered files that contain personal data.

## What counts as a security problem

These go against the safety rules in the [README](README.md#safety):

- DiskForge writes to a disk, volume or file that you did not ask it to change, or changes a real disk while **Allow changes on real
  disks** is off.
- A destructive job runs on the Windows disk or on a protected disk, or runs without its typed confirmation.
- Recovered files or an image are saved onto the disk being read.
- A job that should only read sends a command that changes a drive.
- An update is installed although its SHA-256 checksum or release signature does not match, or is downloaded without HTTPS.
- A shared disk can be read without its code, or from another PC when **Only this PC** was chosen.

Other problems, such as a partly available feature that does not work yet, are ordinary bugs: please use the
[bug report form](https://github.com/aashenaifi/DiskForge/issues/new/choose).

## Supported versions

Only the latest release is supported. Fixes are published as a new release, which installed copies find at their next update check.

## Disclosure

Please give time for a fix before you share details publicly.
