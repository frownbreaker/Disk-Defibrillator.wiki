This disk was going to be problematic from the get-go. I could hear the format progressing slowly there were many retries.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/e02d7a4e-0666-44ec-bede-9a299b318392)

The first format took almost 15 minutes!

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/261151a7-e7fb-4805-aca0-80926988fca8)

With later formats not making much of a dent in the bad sector count it looks like most of the soft errors had been fixed.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/c03e0ac4-e051-4682-aee8-8d5519ef099a)

Finally, the format process started to correct marginal sectors on the disk. These hold data but not for long, so the format reports them as good and in the next format they fail. This is why **we saw the bad sector count increase**.

At this point, the recovery script, sees the defect count rising and stops formatting. If we kept going it would just be the marginal sectors being marked as good only to fail minutes later a fix-and-break cycle that would just waste time. The disk surface scans find the marginal errors marking them as bad so the operating system will not use them.


![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/20339898-6e7c-403a-aff7-22953f93e37c)

The final scan reports no problems.

![image](https://github.com/frownbreaker/Disk-Defibrillator/assets/24481030/1d4c2ffe-2322-4cb4-a374-6c8811222b4f)


