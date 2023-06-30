This thread will chronicle my efforts to get the AMD card working on these class machines.  

In the PC world, the **AMD FirePro W7170M** is a high-end graphics card for mobile workstations. It is based on the same Tonga-chip as the AMD Radeon R9 M390X and has comperable clock speeds. Therefore, the card is based on the third generation of the GCN architecture (GCN 1.2) and supports DirectX 12 (FL 12_0).

I will concentrate on the older iMacs as the 2011 iMacs have an issue with the NVRAM reboot causing a "black screen". I will continue to post in the 2011 thread as new data and discoveries emerge to make it more compatible there.

Tested Machines:  
iMac (27-inch, Mid 2010)  
iMac (27-inch, Late 2009)  
iMac (27-inch, Late 2011) fails reboot  

**MacOS Integration:**  
This GPU-type is actually used internally in a iMac (Retina 5K, 27-inch, Late 2015), model Identifier: iMac17,1, and therefore has native MacOS support! It uses the AMD9000Controller.kext and the AMDTongaGraphicsAcccelerator - RadeonX4000.kext which also natively runs in MacOS. The AMDMTLBronzeDriver is used to initialize its Metal capability. The default framebuffer is in use: RadeonFrameBuffer: