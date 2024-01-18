# Disk-Defibrillator

This is a batch file for Windows 11. I've developed it using a USB Floppy drive. The drive is associated with A:
If you have valuable data please copy as much of the data as you can onto more modern media. In 2024 Floppy disk media is seen as unreliable compared to modern storage technologies.

This script is NOT for removing data. It DESTROYS data its role is to bring media back into service and validate new media. Only use software on disks that have no data. If you have data that is important ensure you have >3 copies in >2 sites across multiple media formats (Hard Disk, Could, SSD). 

Remember when you have ONLY ONE BACKUP it's not a backup it's an accident waiting to happen. Copy data to hard drives / SSDs.

If it's important contract a professional data recovery team. Remember many software packages for old IBM, Amiga, and Mac can be downloaded from retro sites.

# How it Works
The script tries to format the disk in drive A: The format is repeated until at least 2 formats are complete with no bad sectors. If bad sectors are found during the format process, the format continues until we see the number of bad sectors start to stabilise or increase slightly. Typically each successive format should see the # bad sectors fall. This will happen until the bad sector hits zero or the only errors left are hard (unrecoverable) at this point the bad sector count should level off to a contestant value or rise slightly.

# Why Floppy Disks stop holding Data
It might be that you don't know in detail how floppy disks work. 

## MFM (Modified Frequency Modulation) 
MFM is a recording method used on 3.5" floppy disks to encode digital data onto the disk's magnetic surface. Here's an explanation of how MFM recording works and some related concepts:

## MFM Recording
Encoding Data, MFM uses changes in magnetic polarity to represent binary data. Each bit is encoded as either a flux transition or the absence of a transition. A "1" bit is represented by a change in polarity (transition), and a "0" bit is represented by the absence of a transition. This allows for a higher data density compared to simpler encoding schemes.

## Writing Process
When data is written to a 3.5" floppy disk, the disk drive's write head applies a magnetic field to the disk's surface, aligning the magnetic particles according to the encoded data.

## Storage
The information is stored as magnetic patterns on concentric circles (tracks) on the disk. Each track is further divided into sectors.

## Magnetic Fading
Over time, the magnetic properties of the particles on the disk may weaken or fade due to factors like temperature, humidity, or magnetic interference. This can lead to difficulty in reading the data accurately.

## Reformatting
Reformatting a disk involves rewriting the track patterns, effectively refreshing the magnetic information. This can help revive the disk by restoring the magnetic properties and improving data readability. However, it's important to note that reformatting erases all existing data on the disk.


## Soft and Hard Errors
Soft Errors are temporary errors caused by factors like magnetic interference. Soft errors can often be corrected, and the data can be read accurately after multiple attempts.

## Marginal Sectors
A marginal sector refers to a sector on a storage device, such as a hard disk drive or a floppy disk, that is considered to be at the edge of its performance or reliability limits. In the context of data storage, a sector is a fixed-sized unit of storage on a disk, typically containing a certain amount of data. The term "marginal" implies that the sector may be operating on the verge of failure or exhibiting suboptimal performance.

Several factors can contribute to a sector being labelled as marginal:

* **Read/Write Errors:** Marginal sectors may experience higher rates of read or write errors compared to the rest of the storage media. This could be due to physical defects on the disk surface or other issues affecting the magnetic recording.

* **Magnetic Fading:** Over time, the magnetic properties of the storage medium can weaken, leading to difficulty in reliably storing or retrieving data in certain sectors. This is more common in older magnetic storage technologies.

* **Physical Damage:** Sectors may become marginal if the disk surface is physically damaged, for example, due to scratches or exposure to adverse environmental conditions.

* **Ageing:** Wear and tear over time can contribute to the degradation of certain sectors, making them more susceptible to errors.

When a sector is identified as marginal, it may be marked as such in the system's error logs. Operating systems and disk management utilities often have mechanisms in place to identify and manage marginal sectors. For instance:

* **Bad Sector Mapping:** During disk formatting or initialization, the system may identify and mark marginal sectors as "bad." These sectors are then excluded from regular use, helping to prevent data loss.

* **Error Correction:** Systems may employ error correction codes to attempt to recover data from marginal sectors. However, if the error rate becomes too high, the data may become unrecoverable.

It's important to monitor storage devices for signs of marginal sectors and take appropriate action, such as running disk diagnostics, performing regular backups, and replacing storage media if necessary, to ensure the integrity and reliability of stored data.

## Hard Errors
These are more permanent errors, often caused by physical damage to the disk surface. Hard errors may result in the loss of data, and they can't be corrected.

## Bad Sector Mapping
Bad sectors are areas on the disk where data cannot be reliably stored or retrieved. During formatting or disk initialization, the disk controller identifies and marks bad sectors. The operating system then avoids using these sectors for data storage.
FAT Table and Track 0:

## FAT, File Allocation Table (FAT)
The FAT is a crucial component of the disk's file system. It keeps track of the location of files on the disk.

## Track 0
Track 0 is significant because it often contains essential system information and the master boot record (MBR). The MBR provides information about the disk's partition structure and how the operating system should interact with the disk.

Understanding these concepts helps in managing and troubleshooting issues related to 3.5" floppy disks and their data storage.


# History

I was having a clear-out and found many old disks from the 80s and 90s. These disks were from home and work from PC, Mac and Amiga.
I had trouble reading some disks and wanted to see if any were recoverable.

At this point, I should point out that I'm a programmer and also have hardware-level knowledge of the MFM recording used on these disks from manufacture, and drive hardware down to the controller chips and the software in various operating systems.

Wanted to use my main desktop PC running Windows 11 so I had a few options

1. Run Spinrite / Norton Disk Doctor etc under emulation
1. Build a PC to run DOS and use that to format disks
1. Find some software to run on my Windows 11 PC

Option 1. was slow very slow. I wanted something that would be fast enough that good disks would format and be checked in a few minutes, and recovery processing to take the least amount of time without sacrificing verification of the media.

Option 2. Was too much effort. I had a USB drive connected and it worked flawlessly

Option 3. I did find some software that did run but it was not clear what it was doing or why. Also, it was not open source so I could not change what it did to suit my needs.

I wanted to work out what would work and the types of concerns I'd encounter on the media I had (a few hundred disks)

# My Journey Begins

Initially, I just went with Format A: /F:720 etc and that was fine. Then I realised that the modern format program did not need to be told about track count so Format A: was fine! Some disks would read fine without formatting it was great to see files from the 80s! I could even copy data I wanted to keep to my PC. It was noticeable that some disks would provide a directory listing but some of the files were unreadable -  understandable after > 30 years. To be clear I had no data that I wanted on this disk and anything I found was just for reminiscing.

What I noticed was the disks seemed to behave in one of a range of ways:

1. Read and format with no errors / some errors
1. Not be readable at all but would format with no errors / some errors
1. Would not format reporting a BAD Track 0

These were typical disk errors, but there were 2 new errors I'd not seen before:

1. Would make an odd persistent sound that did not disappear after 3 or 4 seconds when inserted
1. Would not insert properly or be hard to eject once inserted

These last 2 were hardware-related. The first was noise from the mechanics of the disk becoming stiff and it was hard for the drive motor to rotate the disk. Many newer drives have current limiting circuits in place to prevent the motor from burning out. This is a combination of drive hardware but also the floppy disk controller chip. e.g. the 177 was an improved version of the earlier FD1771 chip, which used single-density FM encoding. The 1770 chip added support for double-density MFM encoding, which increased the storage capacity and compatibility of floppy disks. It also had an internal digital data separator and write precompensator, which reduced the need for external components and increased the reliability of the chip. The second was that the disk enclosure had become warped so the disk was no longer flat but warped. Putting the disks on a level surface and checking disks was a simple and fast way to find warped disks. These disks while not useable can be a good source of parts: Shutters, shutter springs, internal disks and hub etc.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/56c24a98-7088-4d80-b026-bd914d716d88)

# How a Disk Drive Works
A disk drive is a device that stores data on one or more rotating disks, called platters on hard disks. In contrast with floppy disks which are soft flexible mylar, hard disks are typically glass, rigid not able to take knocks when in operation, and both have a magnetic coating. Floppy disks are more mobile (smaller grams Vs hundreds of grams, light plastic Vs metal). The data is stored in the form of tiny magnetized regions, called bits, that can have two possible states: 0 or 1. The disk drive has a moving arm, called the actuator, that has one or more read/write heads attached to it. The read/write heads can read or write data to the disk by changing or sensing the magnetic orientation of the bits.

Formatting is the process of preparing a disk for use by an operating system and its applications. Formatting involves creating a file system on the disk, which is a way of organising and managing the data. Formatting also involves writing some information to the disk, such as a boot sector, a partition table, and a directory structure. Formatting does not erase all the data on the disk, but it makes it inaccessible to the operating system. The data can still be recovered with special tools unless it is overwritten by new data.

Writing data on a disk is the process of storing information on the disk by changing the magnetic orientation of the bits. Writing data to a disk can overwrite the existing data on the disk, making it unrecoverable. Writing data to a disk does not change the file system or the structure of the disk, unless the data is written to a special area, such as the boot sector, FAT or the partition table.

[The following diagrams illustrate how a disk drive stores data on a disk, and how formatting and writing data to a disk are different](


