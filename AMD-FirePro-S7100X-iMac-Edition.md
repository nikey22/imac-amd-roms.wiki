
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

## S7100X - Brightness Control  
Let's recall some facts, The S7100X is a HP based SERVER card. It does not need to natively control a video card's parameters to do its job in a server. Second, the later GNC cards use a different way to modulate the backlight operation than the previous generation of cards, based on some reading I've done about the GNC variations that exist.

Let's take a look at "father Linux" to get some help. Specifically, let's interrogate the DISPLAY_DEVICE_OUTPUT_CONTROL_PARAMETERS section of atombios.h. In it we can easily see that there is an interesting module for these GNC/DCE3.0 based cards like Tonga/Amythest that unlike previous generations, combines the LVDS and TMDS into one control center, it is the LVTMAOutputControl:
![image](https://github.com/nikey22/imac-amd-roms/blob/main/images/S7100X/LVTMA_outputcontrol_code.png)  

As you can see above, there is a section on controlling the brightness. Let's get more proof. Let's look at the exact registers involved on the AMD prioprietary repository:
![image](https://github.com/nikey22/imac-amd-roms/blob/main/images/S7100X/LVTMA_registers.png)

Okay, more good news. The backlight can be controlled by a simple module. Now, thankfully, we have a "consumer" version of the S7100X known as the W7170M which is NOT meant to be in a server, but used in an actual computer that people use everyday. Interrogating the differences between the modules:  
![image](https://github.com/nikey22/imac-amd-roms/blob/main/images/S7100X/LVTMA_outputcontrol_code.png)  

You can see the multiple register values that are codded to the framebuffer via the WS_FB_WIN etc.. Undoubtedly some of these will be for varying the power level to the backlight of the display.

I've put together a ROM for testing by downloading a HP version from Techpowerup.


**Mods to this rom:**  
- **LVDMAOutputcontrol** patched to turn on the extra missing registers
- patched DeviceID to `0x6939` which MacOS will allow AMDRadeonX4000 acceleration kext to initialize the card since it is present in the `IOPCIMatch` string natively.  
- GOP Version 1.69 - (needs OpenCore for now)  
- kept 384kB data at end, I think this is needed for vram functionality, possibly this is server ram redundancy ECC?; Don't touch it or delete it.  
- **Firmwareinfo** module modded to allow `USHORT GPUControlsBL:1 = 0x0000`, basically just changed `401Fh` to `403Fh` to allow this to be turned on.  
- **OBJ-Info** changed to allow internal screen and 1 miniDVI screen to turn on

**Success Stories:**   
@Pacific1972 [Macrumors Link](https://forums.macrumors.com/threads/2010-imac-graphics-card-amd-firepro-w7170m.2338687/page-3?post=31856946#post-31856946)  
@prafuknly [Macrumors Link](https://forums.macrumors.com/threads/2010-imac-graphics-card-amd-firepro-w7170m.2338687/page-3?post=31856946#post-31856946)  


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