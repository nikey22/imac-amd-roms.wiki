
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

Setup:
- boots macOS High Sierra even without OpenCore support, DRM and more recent macOS need OpenCore

Development:
- Thanks to [@Ausdaursportler] and [internetzel] for their dedication and time helping to get the card working!