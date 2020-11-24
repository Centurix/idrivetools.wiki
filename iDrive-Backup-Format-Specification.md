# Backup versions

As of writing this page, only a single version of the iDrive backup has been observed. This version has been tagged by iDrive as:

* NBTV2

# Folder hierarchy

The base structure of the backups dictates that the following folders and files are mandatory (according to NBTV2)

    BMWData (folder)
    + BMWBackup.ver (file)
    + Music (folder)
      + data_1 (file)
      + data_1_count (file)
      + info (file)

The `Music` folder contains a list of USB drive names that the iDrive system has collected over time. They will appear like `USB1` and `USB` or sometimes the actual name of the drive if it was set, like `LaCie`.

Playlists are stored in the system in a folder called `_Playlists` at the `Music` folder level. This folder typically contains `.BMWP` extension files. The playlist section below details the contents of each file.

# Metadata formats

There are several files that are important for a backup to be recognised as a backup. In the root folder there is a single file called `BMWBackup.ver` that contains the version string of the backup itself. In our case, the string is `NBTV2` with no carriage return or line feed following.

In the `Music` folder there are three files.

## data_1

This file contains a list of all the USB drives that the iDrive system has seen over a period of time. The file contains a mount-point, name of the drive, a UNIX timestamp of the last time the drive was imported and the number of times the drive has been imported. The values are tab separated.

    /USB1/	USB1	1606189131	1
    /USB2/	USB2	1606189174	1
    /USB3/	USB3	1606189195	1


## data_1_count

## info

# Playlists


# DRM implementation

