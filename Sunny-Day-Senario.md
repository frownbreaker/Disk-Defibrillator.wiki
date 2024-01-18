# Typical Disk Formatting Looks like this

The is formats without incident with or without bad sectors. So far so good it's the same as running FORMAT yourself.
You will see that the script kept formatting the disk and the second format had no errors.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/bb4938eb-61b7-4c3a-a8d9-f0253ef2dbc9)

After the third format, the program reports that it has detected 2 good formats without any errors. This adaptive approach saves time vs formatting all disks say 4 times. As the disk is in better condition will be formatted and checked more quickly. You can set the number of complete formats with no errors you want I've found 2 works well.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/62b90a32-9b98-4dd8-86aa-114db61dabf2)

Finally, I've set up the script to recheck the surface of the disk twice looking for errors. This final phase is good for detecting marginal errors and any suspect sectors are marked as bad so they will not be used to store data. This reduces the available space on the disk but ensures only known good areas are used in this case the good areas have been formatted twice with no bad sectors and surface scanned twice with no errors across the entire surface of the disk.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/a18cee80-d2ce-4ad2-8120-aabae393e286)

A small end of run report shows the time taken and a summary of activity.

