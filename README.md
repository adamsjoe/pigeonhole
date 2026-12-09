# Pigeonhole

*A place for every file.*

Pigeonhole tidies a cluttered folder, such as Downloads. It shows you a breakdown of what's there,
then moves the loose files into category folders (Photos, Documents, PDFs, Videos…) only when you
confirm. Every organize can be undone, and organizing never deletes anything.

New in v1.1: a **Photo library** window. It finds duplicate and look-alike pictures in a photo library,
such as iCloud Photos, and lets you delete the copies you pick, one at a time, to the Recycle Bin.

## Download

| Version | Installer | SHA-256 |
|---|---|---|
| **v1.1** (latest) | [Pigeonhole-v1.1-setup.exe](v1.1/Pigeonhole-v1.1-setup.exe) | `0025FE6C459C1FD9EF43285972963CCC8E17F054F873CE13F240316CD47DD767` |
| v1.0 | [Pigeonhole-v1.0-setup.exe](v1.0/Pigeonhole-v1.0-setup.exe) | `FCFDC14D8769EF0263EB73A6A6F8FDC9F65D4690DCA67E168F48E5A1CC528AED` |

Requires Windows 10 or 11 (64-bit). Nothing else is needed; .NET is included.

## What's new in v1.1

- **Photo library** (in the title bar) looks through a folder of photos. It starts in the iCloud
  Photos folder that iCloud for Windows creates.
  - It shows what's in the library and the years the items were taken, without downloading anything.
  - **Exact duplicates** finds byte-for-byte identical copies, downloading only the few it needs to
    compare.
  - **Look-alikes** finds resized, re-saved or converted copies and near-identical shots. Strictness
    can be Strict, Normal or Loose. It asks before downloading anything.
  - Click any copy to view it full size. Videos play, and everything is shown the right way up.
  - **Delete this one** deletes only the file you picked, after asking. It goes to the Recycle Bin.
    The last copy can't be deleted and there's no bulk delete. In iCloud Photos, a deletion also
    syncs to your iPhone, where it stays in Recently Deleted for 30 days.
- **Organize** won't run on an iCloud Photos folder, because moving files there would sync to every
  device.

## Installing

1. Download the installer and run it.
2. Windows SmartScreen may say *"Windows protected your PC"* because the installer isn't code-signed.
   Click **More info**, then **Run anyway**.
3. By default it installs just for you, with no admin rights needed.

Installing v1.1 over v1.0 upgrades it in place.

To uninstall, use **Settings → Apps**. Your settings and undo history are kept.