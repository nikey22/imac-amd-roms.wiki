![image](https://github.com/nikey22/imac-amd-roms/blob/main/images/W7170M/W7170M_header_macrumors1.png)

This thread will chronicle my efforts to get the AMD card working on these class machines.  

In the PC world, the **AMD FirePro W7170M** is a high-end graphics card for mobile workstations. It is based on the same Tonga-chip as the AMD Radeon R9 M390X and has comperable clock speeds. Therefore, the card is based on the third generation of the GCN architecture (GCN 1.2) and supports DirectX 12 (FL 12_0).

I will concentrate on the older iMacs as the 2011 iMacs have an issue with the NVRAM reboot causing a "black screen". I will continue to post in the 2011 thread as new data and discoveries emerge to make it more compatible there.

Tested Machines:  
iMac (27-inch, Mid 2010)  
iMac (27-inch, Late 2009)  
iMac (27-inch, Late 2011) fails reboot  

**MacOS Integration:**  
This GPU-type is actually used internally in a iMac (Retina 5K, 27-inch, Late 2015), model Identifier: iMac17,1, and therefore has native MacOS support! It uses the AMD9000Controller.kext and the AMDTongaGraphicsAcccelerator - RadeonX4000.kext which also natively runs in MacOS. The AMDMTLBronzeDriver is used to initialize its Metal capability. The default framebuffer is in use: RadeonFrameBuffer:  
![image](https://github.com/nikey22/imac-amd-roms/blob/main/images/W7170M/AMD9000Controller_log.png)
The device ID for my particular card is 0x6921-1002, as you can see it is already natively supported.  


**SSH Access:**  
The first thing we do before any reverse engineering, is to see if the card is electrically detected by the machine and initializes at bootup:
`Adapter  0    SEG=0000, BN=01, DN=00, PCIID=69211002, SSID=69211002)`  
    `Asic Family        :  Tonga (Slave)`    
    `Flash Type         :  MX25L1005   (128 KB)`   
    `Product Name       :  DELL Miramar Amethyst XTGL A1 G5 4GB 128Mx32 300e/150m MXM (OPM)`  
    `Bios Config File   :  BR46629.001`  
    `Bios P/N           :  P/N Not Available`    
    `Bios Version       :  015.048.000.069.046629`    
    `Bios Date          :  11/13/15,01:56:3`  
    `ROM Image Type     :  Hybrid Images`    
    `ROM Image Details  :`    
        `Image[0]: Size(65536 Bytes), Type(Legacy Image)        <-- legacy vbios recognized!`  
        `Image[1]: Size(61440 Bytes), Type(EFI Image)        <-- PCI option ROM/UEFI recognized!`    