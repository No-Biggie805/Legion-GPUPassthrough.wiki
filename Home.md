# Welcome to the Laptop-GPUPassthrough wiki!

## Introdution
All thanks to the many communities and the people out there that take their time and care to test and document about stuff like,
it was long therefore i could finally achieve(mostly) what i wanted to wished to achieve for a long time.

Some of the most relevant references out there as of today:

* [Firelightning13's GUIDE](https://gist.github.com/firelightning13/e530aec3e3a4e15885a10f6c4b7ae021#file-guide-gpu-passthrough-for-laptop-with-fedora-md)

* [BlandManStudios](https://blandmanstudios.medium.com/tutorial-the-ultimate-linux-laptop-for-pc-gamers-feat-kvm-and-vfio-dee521850385) 

* [RisingPrism](https://gitlab.com/risingprismtv/single-gpu-passthrough/-/wikis/home)

In this guide i will not go too much with details and whatnot, i will however still tell where to go to in case no aditional steps are needed from my end and then tell to continue, for now this will be a bit more barebones.


## Getting Started:

1. Setting up the machine and linux for Virtualization

To get started we need to configure the machine and the linux distro to have virtualization enabled and IOMMU enable, for virtualization go to the Bios/UEFI firmaware settings and whenever it says intel virtualization technology or otherwise VT-x and VT-D, on intel cpu systems and for AMD cpu systems, SVM,or i supose IOMMU and AMD-V, tick all those to enabled, in case these don't exist, options can still be enabled don't worry, but at least make sure there is cpu support for the virtualization options.

Now for 