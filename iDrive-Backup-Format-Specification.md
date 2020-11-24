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

# Metadata formats

# DRM implementation

