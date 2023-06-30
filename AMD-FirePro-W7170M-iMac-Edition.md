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
```Adapter  0    SEG=0000, BN=01, DN=00, PCIID=69211002, SSID=69211002)
    Asic Family        :  Tonga (Slave)
    Flash Type         :  MX25L1005   (128 KB)
    Product Name       :  DELL Miramar Amethyst XTGL A1 G5 4GB 128Mx32 300e/150m MXM (OPM)
    Bios Config File   :  BR46629.001 
    Bios P/N           :  P/N Not Available
    Bios Version       :  015.048.000.069.046629
    Bios Date          :  11/13/15,01:56:3
    ROM Image Type     :  Hybrid Images
    ROM Image Details  :
        Image[0]: Size(65536 Bytes), Type(Legacy Image)        <-- legacy vbios recognized!
        Image[1]: Size(61440 Bytes), Type(EFI Image)        <-- PCI option ROM/UEFI recognized 
```
We can see here the base Vbios is a `DELL BR46629.001` revision


**vBios Mods:**
The vbios is the typical ATOMBIOS used by AMD which is limited by its BAR to 128kb. This is just enough space for the header information, vga_bootloader info, data & command tables, and finally a modest sized GOP. Unfortunately a Mac_GOP will not fit within the 128Kb size limitation. So this vBios mod depends on OCLP for full use:
- I modified the object table to work with our current iMac models: eDP:14, GraphicObjectsID:2021, I2CID:92, SenseID:03.
- I increased the firmwareinfo bootupVDDCIVoltage to 950mV (I wonder if this will help integration into the 2011 models?)
- I turned on the bit that is responsible for firmware posting, 0x403e changed to 0x403f
- I did NOT use an IM17,1 header to trick AppleGraphicsPolicy into accepting it as native, because OCLP takes care of this for us.
- If in the future we integrate this with a EFI Mac_GOP, I will add the correct header information. For now, the DELL original works perfect.
- I used a PC UEFI GOP (AMD GOP 1.69.0.15.50-signature removed) as our GOP-of-choice to communicate with OC and/or OCLP, so you will not get a native MacOS boot picker screen, but instead the OpenCore one.  

**OpenCore (OCLP) Mods:**  
Thank you to [@khronokernel](https://forums.macrumors.com/members/1235275/) for his incredible work on this.
Tested on OCLP 0.3.3, but should work with latest release.

In your hidden EFI/OC folder, you will need to modify the config.plist
locate `<key>DeviceProperties</key>`, modify `<key>PciRoot (0x0)/Pci(0x3,0x0)/Pci (0x0, 0x0)</key>`
as previously stated in other posts, thank you [@Ausdauersportler](https://forums.macrumors.com/members/1199136/) for his exploration of these:  
```<dict>
<key>rebuild-device-tree</key>
<integer>1</integer>
<key>agdpmod</key>
<string>pikera</string>
<key>CAIL,CAIL_DisableDrmdmaPowerGating</key>
<data>AQAAAA==</data>
<key>CAIL,CAIL_DisableGfxCGPowerGating</key>
<data>AQAAAA==</data>
<key>CAIL,CAIL_DisableUVDPowerGating</key>
<data>AQAAAA==</data>
<key>CAIL,CAIL_DisableVCEPowerGating</key>
<data>AQAAAA==</data>
</dict>
```  
