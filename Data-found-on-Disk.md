If the disk is formatted for a PC and has data the script will not run. It will provide a director listing and halt. No attempt is made to recover the disk or the data. If you want to format the disk, you can delete the data manually, start a format manually, or disable this check in the script.

I put the check-in as I found that sometimes a disk with data would appear and I might want the content. Of course, your use case may be very different and you might want all data wiped. 

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/a17e2f67-349f-4d59-b0e7-0bf4154f5d7b)

Even if a disk reports data as in the example above the disk may be failing. This is what happened to this disk and you can see that the disk failed and I was not able to repeat the DIR command successfully. Notice here that the script did nothing to the disk the only command it issued was DIR A: and that worked! Subsequent disk access using DIR manually failed as the disk deteriorated. 

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/e1e375aa-07b2-47f9-ba6f-e0d858e00a26)

This was just an old WordPerfect Program disk so it was possible to reformat it.