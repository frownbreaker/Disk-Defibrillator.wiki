# Disk-Defibrillator

This is a batch file for Windows 11. I've developed it using a USB Floppy drive. The drive is associated with A:
If you have valuable data please copy as much of the data as you can onto more modern media. In 2024 Floppy disk media is seen as unreliable compared to modern storage technologies.

This script is NOT for removing data. It DESTROYS data its role is to bring media back into service and validate new media. Only use software on disks that have no data. If you have data that is important ensure you have >3 copies in >2 sites across multiple media formats (Hard Disk, Could, SSD). 

Remember when you have ONLY ONE BACKUP it's not a backup it's an accident waiting to happen. Copy data to hard drives / SSDs.

If it's important contract a professional data recovery team. Remember many software packages for old IBM, Amiga, and Mac can be downloaded from retro sites.

# How it Works
The script tries to [format](https://github.com/frownbreaker/Disk-Defibrillator/wiki/Format-Explained) the disk in drive A: The format is repeated until at least 2 formats are complete with no bad sectors. If bad sectors are found during the format process, the format continues until we see the number of bad sectors start to stabilise or increase slightly. Typically each successive format should see the # bad sectors fall. This will happen until the bad sector hits zero or the only errors left are hard (unrecoverable) at this point the bad sector count should level off to a contestant value or rise slightly.

# History

I was having a clear-out and found many old disks from the 80s and 90s. These disks were from home and work from PC, Mac and Amiga.
I had trouble reading some disks and wanted to see if any were recoverable. Read this section on [why floppy disks fail](https://github.com/frownbreaker/Disk-Defibrillator/wiki/Why-Floppy-Disks-Fail)

At this point, I should point out that I'm a programmer and also have hardware-level knowledge of the MFM recording used on these disks from manufacture, and drive hardware down to the controller chips and the software in various operating systems. If you are new to disk drives this very high-level explanation of [disk drive operations](https://github.com/frownbreaker/Disk-Defibrillator/wiki/How-a-Disk-Drive-Works) may be useful.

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



