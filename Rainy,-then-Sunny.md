Sometimes a disk that refuses to format can be recovered. For example, there is a soft error on track zero. _Read the details of how the erase head is used differently during a format Vs writing to disk if you want to know about the technical side of this._

This is an example of a disk with a bad track 0 error. It seems even after repeated attempts the disk will not format. All of this could be done manually but it needs attention, understanding and focus. In most cases a disk will be ready in a few minutes, however, this example took 35 minutes but as it's automated and includes adaptive algorithms, reporting, checking and validation require less attention.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/52fd7d5a-37ed-47eb-ba5a-00fd126c0795)

Then after 1m and 44 seconds, success the 6th format attempt works.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/3a314510-ea5c-4d80-ab5b-966fa5a5d95d)

The script continues to format the disk as the bad sector count reduces..

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/62df0ddc-59e7-4b33-81af-d23723116d7c)

When the defect count stabilises or starts to increase we have hit the limit on soft errors. Any increase in bad sectors we see are marginal sectors failing. If you want to know more about the type of defects that can occur on floppy disks. In the example below there were no marginal sectors we just hit the ceiling on soft errors leaving a constant body of hard errors. We know this as the error count was stable (the same) for successive formats. The script detected this and stopped formatting..

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/e53abc6d-2b07-4505-86a8-1158ac020497)

To make sure the formatted disk is working as expected the script always runs a sector-level scan across the ENTIRE surface of the disk and marks any marginal / falling sectors as bad flagging then as not for use by the operating system.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/5f4713a2-1fdd-48d2-9fca-f224674713e9)

The final scan confirms the disk is stable and a summary report is produced.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/516d495c-bdd0-4c6e-8f0b-f887313e27f8)




