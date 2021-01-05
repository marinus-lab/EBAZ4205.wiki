# What you may have.

These boards are supplied in various build states. This means you may not have all the parts (some shown in photos below) that you will need to get the board talking to you.


On the first picture, the important points are:-
1. J7 Serial interface pins and J8 JTAG pins. At least in the early stages of understanding the functions of this board, these pins make control and monitoring of the board easier. The Serial interface is a 3V3 interface. So make sure any USB-Serial module you connect can be set-up for this. The JTAG pins will make it easier to update and monitor the PL side of the Zynq device but it is not actually necessary. the Device can be configured from the boot device.
2. TF or uSD Card slot. Again you can live without this device, but your development life will be easier if you have one.

Less Important

3. Y3 Ethernet Crystal(25.000MHZ). This device is not actually needed. The Ethernet Phy is connected to the PL side of the Zynq. This means the PL logic needs to be programmed for the Ethernet connector to work. The PL can provide the required clock instead of the Crystal.
4. U67 &U68 Opto-isolators(EL817). These devices are not really required unless you specifically want to use them. In this case, if they are missing then they will need to be fitted. :-)


![Top side components](http://burtonscomputers.co.uk/ebaz4205/files/01-PCB-TL-sm.png)


On the underside of the board, the important points are:-
1. D24. Many boards are supplied without this device. This device is not essential as the board can be powered vis the 3 2mm pitch data connectors. However, the J4 Molex connector is preferred as it provides additional filtering and should be an easier connector to source. One of the other large diodes (like D23) can be moved to D24 if the DATA3 is not going to be used to provide power.
2. BOOT Select Resistor: R2577 and R2584. The resistor is on R2584 by default, which indicates boot from NAND. If you want to boot from TF card, move R2584 to R2577.

Less important. 

3. U69 &U70 Opto-isolators(PC817). These devices are not really required unless you specifically want to use them. In this case, if they are missing then they will need to be fitted. :-)

![Underside components](https://burtonscomputers.co.uk/ebaz4205/files/02-PCB-TL-sm.png)