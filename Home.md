# Disk-Defibrillator

This is a batch file for Windows 11. I've developed it using a USB Floppy drive. The drive is associated with A: If you have valuable data please copy as much of the data as you can onto more modern media. In 2024 Floppy disk media is seen as unreliable compared to modern storage technologies. This script is NOT for restoring data. It DESTROYS data its role is to bring media back into service and validate new media. Only use software on disks that have no data. If you have data that is important ensure you have >3 copies in >2 sites across multiple media formats (Hard Disk, Could, SSD). If you have ONLY ONE BACKUP it's not a backup it's an accident waiting to happen. Copy data to hard drives / SSDs ASAP and then make more copies on different devices and keep them in different locations. If it's important contract a professional data recovery team. Remember many software packages for old IBM, Amiga, and Mac can be downloaded from retro sites. This is my [background ](https://github.com/frownbreaker/Disk-Defibrillator/wiki/History)to why I wrote the script.

# How it Works
This script [started life](https://github.com/frownbreaker/Disk-Defibrillator/wiki/My-Journey-Begins) as a [simple loop of format commands](https://github.com/frownbreaker/Disk-Defibrillator/wiki/Why-Format%3F) and I soon realised a simple script could automate much of the work: The script tries to [format](https://github.com/frownbreaker/Disk-Defibrillator/wiki/Format-Explained) the disk in drive A: The format is repeated until at least 2 formats are complete with no bad sectors. If bad sectors are found during the format process, the format continues until we see the number of bad sectors start to stabilise or increase slightly. Typically each successive format should see the # bad sectors fall. This will happen until the bad sector count hits zero or the only errors left are hard (unrecoverable) at this point the bad sector count should level off to a contestant value or [rise slightly if there are marginal defects](https://github.com/frownbreaker/Disk-Defibrillator/wiki/Example-of-Disk-with-Marginal-Sectors).

1. [Sunny day](https://github.com/frownbreaker/Disk-Defibrillator/wiki/Sunny-Day-Senario) Run on a Disk with no errors or a few soft errors that can be corrected.
1. [Raining Day](https://github.com/frownbreaker/Disk-Defibrillator/wiki/Rainy-Day) Run on a disk with unrecoverable errors on track 0.
1. [Rainy then Sunny day](https://github.com/frownbreaker/Disk-Defibrillator/wiki/Rainy,-then-Sunny)
1. [Data on Disk](https://github.com/frownbreaker/Disk-Defibrillator/wiki/Data-found-on-Disk)

As you can see you will end up with 5 types of disk. 

1. Formatted with no errors - ideal for all uses
1. Formatted with some errors but the errors are marked as bad on the disk so the operating system won't use them. Good for working program disks and working non-original data, where a loss would not pose a problem. Examples might be boot disks, program disks, or font disks. Note that some devices with disk drives (typewriters etc) use the disk and assume the whole disk is working without error. Most computers will tolerate disks with bad sectors marked as bad.
1. Disks that will not format. [Reviving End of Life Disks](https://github.com/frownbreaker/Disk-Defibrillator/wiki/Reviving-End-of-Life-Disks)
1. Disk with readable data, decide what you want to do with the data the script will not format disks with data. This is by design, feel free to remove this check.
1. Disks that make [an odd sound](https://github.com/frownbreaker/Disk-Defibrillator/wiki/Floppy-disk-drive-sounds) when inserted: Remove IMMEDIATELY don't wait for the script to end PRESS EJECT WHILE THE DISK IS IN USE and [use only for spare parts](https://github.com/frownbreaker/Disk-Defibrillator/wiki/Reviving-End-of-Life-Disks).



