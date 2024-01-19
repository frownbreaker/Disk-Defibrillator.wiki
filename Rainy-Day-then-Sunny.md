Sometimes a disk that refuses to format can be recovered. For example, there is a soft error on track zero. _Read the details of how the erase head is used differently during a format Vs writing to disk if you want to know about the technical side of this._

This is an example of a disk with a bad track 0 error. It seems even after repeated attempts the disk will not format.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/52fd7d5a-37ed-47eb-ba5a-00fd126c0795)

Then after 1m and 44 seconds, success the 6th format attempt works.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/3a314510-ea5c-4d80-ab5b-966fa5a5d95d)

The script continues to format the disk as the bad sector count reduces..

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/62df0ddc-59e7-4b33-81af-d23723116d7c)

When the defect count stabilises or starts to increase we have hit the limit on soft errors. Any increase in bad sectors we see are marginal sectors failing. If you want to know more about the type of defects that can occur on floppy disks. In the example below there were no marginal sectors we just hit the ceiling on soft errors leaving a constant body of hard errors. We know this as the error count was stable (the same) for successive formats. The script detected this and stopped formatting..

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/e53abc6d-2b07-4505-86a8-1158ac020497)
