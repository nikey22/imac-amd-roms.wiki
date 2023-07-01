This GPU will be identified by the macOS as AMD FirePro R9 285 8GB - this is purely cosmetic!

Tested systems:
- iMac12,2: sleep/wake broken - black screen on cold boot needs PRAM reset each time
- iMac11,1: no problems
- iMac11,3: no problems
- iMac10,1: not tested, but should work like in iMac11,x

Memory support:
Samsung

Known issues:
- does not run reliably in the iMac12,2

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
- Thanks to [@nikey22](https://forums.macrumors.com/members/959462/) and [@internetzel](https://forums.macrumors.com/members/959462/) for their dedication and time helping to get the card working!