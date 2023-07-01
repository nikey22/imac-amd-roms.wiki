
![image](https://github.com/nikey22/imac-amd-roms/blob/main/images/S7100X/S7100X_header_macrumors.png)  
This thread will chronicle my efforts to get the AMD card working on these class machines.

The **AMD FirePro S7100X** was a professional mobile graphics chip by AMD, launched on May 25th, 2016. Built on the 28nm process, and based on the Amethyst graphics processor, in its Amethyst XT variant, the chip supports DirectX 12. The Focus will be to adapt it fully to work in the MacOS environment similar to how we managed to get the sister card, the W7170M working.

Tested systems:
- iMac12,2: sleep/wake - causes black screen on cold boot/PRAM reset required
- iMac11,1: no problems
- iMac11,3: no problems

Memory support:
Samsung

Known features:
- Airplay is working until Catalina as with any other AMD metal card on iMac11,x and iMac12,2 (without using QuickSync)
- boot screen with OpenCore (possibly with EnableGOP.efi as well)
- GPU power management working
- MacOS Monterey support (no root patching needed unlike Kepler)
- DRM support (even with Ventura & OCLP 0.6.4+)
- Modification of heatsink required: needs iMac12,2 MXM-B heat sink and dremel modifications done with the W6170M/W7170M cards.

Performance:
- High GeekBench Metal (28.922) and OpenCL (24.715)
- Valley: 40 FPS, 1820 Score on i3 550 CPU (58.1 FPS and 2430 Score on i5-2400)
- MetalBench: 85MRays/s
- CoreClock: 725 MHz
- Memory: 1250 MHz
- TPD: 75W (this is a 100W card, MXM slot on iMac - 75W limiter)
- no 4K HEVC or 4K H.264

## Windows 10 Integration
It is not possible to arbitrarily assign any device ID (DEVID) to the MMX video card. One solution that AMD uses for setting a DEVID is to use six bits of straps and 10 bits of fuses to set the 16-bit DEVID. Fuses are an internal component of the GPU die and can pull either high or low to simulate a 1 or 0 to set a part of the DEVID. This is hard-coded during manufacturing and is unalterable.

The AMD vbios however contains a header entry. I’ve located the section of code that allows for software DEVID identification, but again its implementation will be limited by the hardware fuses that are already activated in the GPU die. This is somewhat alterable and we will take advantage of that next.

For these cards to be compatible with both macOS and Windows 10, a new DEVID needs to be chosen. The one that came with the stock card 6929, unfortunately is not recognized by macOS. Let's investigate:  
![image](https://github.com/nikey22/imac-amd-roms/blob/main/images/S7100X/AMD9000Controllerkext.png)  
In macOS, the AMD9000Controller kext is what initializes the Tonga Adapter in the S7100X. Variations of acceptable IDs are listed within its IOPCIMatch entries above.

After some experimenting, from my testing anyways, I decided to use 0x6939. Patching the vbios was simple and the video card accepted 0x6939 as a native DEVID without internal fuse conflict. There may indeed be others.  
![image](https://github.com/nikey22/imac-amd-roms/blob/main/images/S7100X/AMD9000Controllerkext6939.png)  

If we want this to work in the Windows environment, the revision ID (REV_) of the GPU needs to be altered as well! I’ve also located the region in the vbios where the revision ID is encoded (see below). A clue to which REV ID to set comes from the AMD drivers themselves, Let’s interrogate them. Looking in the driver file, we come across this section:

```
[ATI.Mfg.NTamd64.10.0...16299]
"%AMD6939.1%" = ati2mtag_Tonga, PCI\VEN_1002&DEV_6939&REV_00
"%AMD6939.2%" = ati2mtag_Tonga, PCI\VEN_1002&DEV_6939&REV_F0
"%AMD6939.3%" = ati2mtag_Tonga, PCI\VEN_1002&DEV_6939&REV_F1
```

Here we can see that 3 things needs to be correctly set:  
```
Vendor ID (VEN_) : 1002
Device ID (DEV_) : 6939
Revision, (REV_) : 00/F0/F1
```  

The areas to patch in the header are below:
![image](https://github.com/nikey22/imac-amd-roms/blob/main/images/S7100X/S7100X-header.png)  

**bubble 1** - highlights the 3 byte code used to set the Device ID (DEV_)  
**bubble 2** - highlights the Revision code (REV_) that needs to be set correctly to one of the 3 options above.  

Therefore in summary, a stock 0x6929 REV 01 FirePro S7100X video card (not recognized by macOS), can be altered to appear as a 0x6939 REV 00 FirePro S7100X. It now has the advantage of being completely recognized by the macOS accelerators and should be identified with full acceleration by the Windows 10 Adrenalin drivers:  
![image](https://github.com/nikey22/imac-amd-roms/blob/main/images/S7100X/GPUZ-Adrenaline.png)  

Bingo!, no more "Microsoft Basic Display Adapter". You will noticed that Windows 10 will interpret the video card as a “Radeon R9 200 Series”. This is okay, it is only cosmetic. Windows 10 uses Driver Signatures for its OEM drivers and will not allow manipulation of them, nor will the AMD drivers. They compare any alterations in the .inf files to a hash in the catalog file and will reject tampering.

The .rom file below has all the necessary patches applied.
Furthermore, it has been boosted to 750Mhz for GPU clock and 1300Mhz for Memory. I can show you in a different post how to manipulate these entries in the powerplay module. It probably can tolerate a lot higher as it is a server card:  
![image](https://github.com/nikey22/imac-amd-roms/blob/main/images/S7100X/GPUz-Sensors.png)  


Setup:
- boots macOS High Sierra even without OpenCore support, DRM and more recent macOS need OpenCore

Development:
- Thanks to [@Ausdaursportler] and [internetzel] for their dedication and time helping to get the card working!