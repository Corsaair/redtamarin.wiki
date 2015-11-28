Windows Setup
=============

Everything you have to install and setup to be able to compile Redtamarin under Windows.


The Basic
---------

We are under **Windows 8.1 Pro 64-bit**, you can see a [comparison chart](http://www.thewindowsclub.com/windows-8-1-editions-comparison-chart) but here mainly why we want this version and no other.

  - Install and run desktop apps (x86/x64)  
    the command-line tools produced by Redtamarin would not run under Windows RT
  - Maximum RAM 128GB  
    be able to install at least 8GB of RAM
  - Remote Desktop (host)  
    you can not control a non-pro Windows 8.1
  - 64-bit  
    to build both 32-bit and 64-bit executables

To remote control the machine
  - from Windows 7, 8, 8.1, 10  
    Remote Desktop (client) is available by default
  - from Mac OS X install  
    [Microsoft Remote Desktop](https://itunes.apple.com/en/app/microsoft-remote-desktop/id715768417?mt=12)
  - from Linux Ubuntu install  
    [rdesktop](http://manpages.ubuntu.com/manpages/saucy/man1/rdesktop.1.html)  
    [GNOME frontend for the rdesktop client](https://apps.ubuntu.com/cat/applications/grdesktop/)

The "optional", install whatever you need as a developer like Windows Update, Google Chrome, Flash Debug version, Adobe AIR, your preferred code editor, etc. 


The Development Stack
---------------------

From that point, we install what we consider the "essential", and yes it will certainly be biased toward specific tools but it's what we're going with because we know it works, if you don't install those for whatever reasons we will not be able to help or support you.

#### Command-line

TODO

#### Visual Studio

TODO

#### SDK

TODO



Misc.
-----

#### Create a bootable USB to install Windows

Follow the instructions from [How do I create a bootable flash drive for installing Windows?](https://kb.iu.edu/d/bciz).

Under Mac OS X Yosemite I used
> Creating a Windows flash drive installer on an OS X computer
>
>  1. From the Finder, open the Applications folder, and then Utilities.
>
>  2. Open the Boot Camp Assistant, and then click Continue. The next screen should give you a list of options.
>
>  3. UITS recommends making the USB drive installer first. You don't need to install Windows or download the support software at this time, as it will be easier to do both later.
>  To proceed:
>
>	a. Verify that the USB drive you will be writing to is plugged in.
>
>	b. Uncheck the Install Windows 7 or later version and Download the latest Windows support software from Apple options.
>
>	c. Check Create a Windows 7 or later install disk and click Continue.
>
>  4. Your USB drive should be listed in the "Destination disk" area. Use choose to browse to your .iso file; after selecting it, click Continue.
>
>  5. If prompted, confirm your action and/or provide an administrator's password. The process of writing the .iso file to the USB drive can take 20 minutes or longer.

**3b** is extremely important, if you don't uncheck those options the USB will boot but the UEFI boot written will fail.

#### Hardware
This is related to the [Hardware Setup](HardwareSetup) with the Gigabyte GB-BXBT-2807.

To have a painless experience be sure to have the [latest BIOS](http://www.gigabyte.com/products/product-page.aspx?pid=5038#bios), mine had **F7** by default (which was OK)
but others had some issues with earlier version like F2, F4, etc.

In the **BIOS**, you can select either "Windows 7" or "Windows 8", selecting "Windows 8" flawlessly installed Windows 8.1 64-bit.

If you're new to UEFI boot, be sure to plug first your bootable USB key and then go into the BIOS to select it to boot first.

The installation process is straightforward, the Wifi works no need to use an ethernet cable.

Once Windows is installed be sure to install all the drivers, in my case I installed all the [Windows 8.1 64-bit drivers](http://www.gigabyte.com/products/product-page.aspx?pid=5038#driver).

Everything works but without those drivers some devices are seen as unrecognised (yellow mark) in the "Device Manager", for example: installing the Realtek audio drivers did not activate the sound on the HDMI but when I installed the Intel Display drivers the sound then worked while connected in HDMI.

Here some more reference
  - [Gigabyte Brix (GB-BXBT-2807) overview](http://www.gigabyte.com/products/product-page.aspx?pid=5038#ov)
  - [How to setup the Gigabyte Brix (GB-BXBT-2807) Ultra Compact PC](http://www.dodgycoder.net/2014/08/how-to-setup-gigabyte-brix-gb-bxbt-2807.html)
  - Youtube [Gigabyte Brix GB-BXBT-2807 Fanless Mini PC Review - XBMC, Gaming, Windows 8](https://www.youtube.com/watch?v=zNEaDt27De4)  
    where it run Windows 8.1, GameCube emu, XBMC, etc.
  - Youtube [Gigabyte Brix GB-BXBT-2807 Fanless Mini PC - Disk Speed Test / Benhmark](https://www.youtube.com/watch?v=YKOjCUdMafs)  
    "pushing well over 250 megabytes per second in both reads and writes on an Intel 530 SSD"
  - [Geekbench Browser - GIGABYTE GB-BXBT-2807](http://browser.primatelabs.com/geekbench3/645197)

