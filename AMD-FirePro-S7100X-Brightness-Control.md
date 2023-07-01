**S7100X - Brightness Control - Experimental**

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
