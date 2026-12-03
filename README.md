<h1 align="center">Paragon Backup And Recovery 20 - Disk Imaging and Recovery Suite on Windows 10/11</h1>

<p align="center"><i>A backup and disaster recovery tool from Paragon Software that captures whole disks or selected partitions as image files and restores them when drives fail. It is aimed at home users and small offices that want a scheduled, bootable safety net without a server room.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-dc2626?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Paragon Backup And Recovery 20 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://melissapolat.github.io/paragon-backup-and-recovery-20/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Paragon Backup And Recovery 20

Paragon Backup And Recovery 20 is a disk imaging and recovery suite from Paragon Software for Windows 10 and 11. Unlike simple file-copy backup tools, it works at the disk and partition level, capturing an exact image of a drive including the operating system, boot records and hidden partitions. Unlike cloud-only backup services, it stores those images locally or on a network share, so a restore does not depend on an internet connection.

It was built for the everyday Windows machine: a family PC whose drive could fail, a small office workstation that needs a scheduled image before a major update, or a laptop being migrated to a larger SSD. It sits alongside your existing file sync and cloud storage rather than replacing them, handling the operating system and application layer that those tools do not cover.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 1 GHz dual-core | 2 GHz quad-core or faster |
| RAM | 2 GB | 4 GB or more |
| GPU or network | Any display adapter | Network adapter for backup to a share |
| Storage | 1 GB free for installation | External drive or NAS with room for full images |
| Recovery media | CD/DVD writer or USB flash drive | USB 3.0 flash drive of 1 GB or more |

## What It Does

* Captures an entire disk or selected partitions into a single compressed image file.
* Runs full and incremental backups on a schedule you set, so only changed blocks are written after the first pass.
* Restores a system image to bare metal, including to a replacement drive that has no Windows installed yet.
* Builds a WinPE boot media on a USB drive or disc so you can recover a machine that will not start.
* Mounts a stored image as a drive letter so you can browse and copy individual files out of it.
* Verifies image integrity after a backup so you know the archive is readable before you need it.
* Migrates a system installation to a larger or faster drive without reinstalling Windows.

## Why It's Useful

The most common reason people reach for a disk imaging tool is a Windows update or a failing drive. When the machine will not boot, a file-level backup is useless because you cannot get to the desktop to restore it. An image on an external drive plus the WinPE boot media lets you bring the whole system back exactly as it was, applications and settings included, in the time it takes to write the disk.

Incremental backups matter for anyone who leaves a machine running for weeks. A full image of a 500 GB drive can take an hour or more; doing that every night is impractical. After the first full pass, Paragon only records the blocks that changed, so a nightly job finishes in minutes and the backup stays current without eating your evening.

Mounting an image is the quiet feature people end up using most. If someone deletes a folder of documents three months ago, you do not need to restore the entire system to get it back. You mount the relevant image as a drive, copy the files out, and unmount it, which turns an archive into a browsable snapshot of a past day.

## Getting Started

1. Download the installer from the Paragon site and run it, accepting the default installation folder and completing the wizard.
2. Launch Paragon Backup And Recovery 20 from the Start menu and choose Backup from the main toolbar.
3. Select the disk or partitions you want to protect, then set the destination to an external drive or network share with enough free space.
4. Open the schedule options on the backup job and set a weekly full backup plus daily incrementals at a time the machine is normally on.
5. Run the job once manually and wait for the verification step to report success.
6. Use Tools > Create Recovery Media to write a WinPE bootable USB drive, then test booting from it once so you know recovery will work.

## Common Tasks

**Back up the system drive before a Windows upgrade.** Open Backup, tick the system disk and its hidden boot partitions, point the destination at an external drive, and start the job. Let verification finish before you begin the upgrade.

**Restore a machine that will not boot.** Insert the WinPE USB drive you created earlier and boot from it. Choose Restore, browse to the image on your external drive, and select the original disk layout as the target.

**Recover a single deleted folder.** Open the archive view, select the image file and choose Mount. The image appears as a new drive letter in File Explorer, so you can copy the folder out and then unmount it.

**Move Windows to a new SSD.** Use the Migrate OS to SSD wizard, pick the new drive as the target, and let it copy the system partition. Shut down, swap the drives, and boot from the new one.

## FAQ

### Can I restore an image to a drive of a different size?
Yes. A bare-metal restore can target a larger drive than the original, and Paragon will expand the partition to use the extra space. Restoring to a smaller drive works only if the used data fits.

### Does the boot media work on machines without a DVD drive?
Yes. The recovery media wizard writes WinPE to a USB flash drive as well as to a disc, so a modern laptop with no optical drive is fine. Create it before you need it, since you cannot build it from a machine that will not start.

### Where are the backup images stored by default?
They go wherever you point the job, typically an external drive or a network share you choose during setup. Paragon does not upload images to a cloud service, so the archive stays on storage you control.

### Can I open an image without restoring it?
Yes. Mounting an image assigns it a drive letter in File Explorer, and you can read files from it as if it were a normal disk. It is read-only, so nothing in the archive is changed while it is mounted.

## Notes

Paragon Backup And Recovery 20 is a commercial product of Paragon Software GmbH. Windows, WinPE and File Explorer are trademarks of Microsoft Corporation. Feature availability and licensing terms are set by Paragon and may differ between editions and versions.