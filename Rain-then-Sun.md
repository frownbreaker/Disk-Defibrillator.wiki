In this example, there was a soft issue with Track 0. However, after 14 attempts to format track zero taking 56 seconds, it was recovered and formatting started.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/a9e8f2ef-b0d3-43d2-9e6d-de0b4dec9d8f)

We can see that 3 minutes later for format was complete with a few (8k) in bad sectors. So the disk that would not format has had track 0 recovered and is formatted.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/16420909-d205-4b9f-9a77-8240e146aa5e)

The script then redoes the format recovering all the soft errors and reporting a disk formatted with no errors. We can also see that the format took only a minute and 20 seconds so it did not go slowing with many retries. 

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/898b63b9-94f3-41ac-b03a-166018955be9)

The script repeated the format and saw errors creep back, so it continued to reformat the disk to see if the errors were persistent.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/07ce7dea-6de5-45aa-9fa6-b23c2f3f4ae6)

As formatting is repeated the script looks to see if we can 2 formats completed without errors. It's looking for an indication that the disk is in a stable state. Either formatting with no errors at least twice consecutively or twice with errors where the # bad sectors are the same or increase.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/b40510a9-81ff-478e-9255-6bd43f365e0c)

In this case, all errors were recovered and the whole disk was formatted with no errors twice: Format 17 and 18. This consistent performance was what the script was looking for so it stopped formatting,

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/cf7040eb-ad90-4f13-ba9e-3bf3daee325c)

Finally, the script performed scanning of the disk surface to test for marginal errors. It did the first scan in 54 seconds which is normal for a disk with no errors (it shows no retry / reread events that slow the process) the script will keep testing for a surface of the disk until no bad sectors are reported on 2 successive scans or no sectors are detected as bad on 2 successive passes. The final report confirms the disk is in a good state with no bad sectors.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/575c1003-0932-498e-8eb9-da63632b3bc9)




