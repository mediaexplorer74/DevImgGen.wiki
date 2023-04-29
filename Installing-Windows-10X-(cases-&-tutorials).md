# Installing Windows 10X (cases & tutorials) 

## Installing Windows 10X (from cabs) on real hardware

Source URL: 
https://osg.wiki/books/windows-10x/page/installing-windows-10x-from-cabs-on-real-hardware


### Disclaimer: Some drivers may fail to load, the guide will be updated with extra tips on extending driver compatibility later

### Overview
Here's some quick notes on installing Windows 10X on real hardware from cabs. For this example, we're assuming a system with no other critical disks installed, and a helpful host system being around to set up the initial image.

This guide has been created for the 20279 version of Windows 10X.

### Prerequisites
Host
Windows 10 Iron or Cobalt (20279 or 21xxx+) - though 20H2 can also work just fine
Utility USB flash drive of ~8GB+

Target
Graphics card with DCHU drivers available

UEFI system firmware with the ability to disable Secure Boot

Boot drive larger than 100 GiB

Learn how to disable Secure Boot in your device, and change its boot order to allow booting from the USB Flash Drive

### Peripherals

Note: If your device doesn't have a built-in Ethernet adapter, prepare an external Ethernet adapter (USB/USB-C/USB-C Hub with Ethernet). You won't be able to pass through the OOBE without internet connection.

Common: Files & Tools
Workspace
Create a folder called 10X in the root of your drive, e.g, C:\10X
Create a subfolder called Sources
Create a subfolder called DCHUDrivers
Use [v0.3.0.0. release](https://github.com/gus33000/UUPMediaCreator/releases/tag/0.3.0.0) of the Gus's UUPMediaCreator(https://github.com/gus33000/UUPMediaCreator)) to download bits by typing this command in the Command Prompt (where dlfolder is the place to put downloaded bits, e.g., C:\10X\dlfolder, and amd64 specifies the architecture; you can specify arm64 for ARM64 build of Windows 10X):

uupdownload -o dlfolder -s Lite -t amd64 -r External -b Dev -a CB -c fe_release_10x -v 10.0.20279.1002
Note: you can use -z Test param to download Test build of Windows 10X which includes non-production components.

Put them into Sources folder (e.g., C:\10X\Sources)
Make sure that bits are in Sources folder directly (\10X\Sources\*compdb*.cab should be at this level)
[Download overlay.zip](https://gist.github.com/riverar/53d204bb275003fa9fcb387ff6a72530) from Rafael
Unpack it to your Sources folder (e.g., C:\10X\Sources)
Open command line in the Sources folder and run fixup.cmd in it
Copy the appx folder from it to the root of your packages folder (C:\10X\Sources)
Move FM folder from \10X\Sources to \10X
Move OEMInput.xml from \10X\Sources to \10X
Your resulting folder structure should look like this:

(disk root)

|

-----10X

     |

     ------DCHUDrivers

     ------FM

     ------Sources

           |

           -----appx (includes folders for each AppX)

           -----Retail

                |

                -----%Architecture_Name% (e.g., AMD64)

                     |

                     -----fre (includes the rest of the cabs)

           -----(several top-most cabs with compdb in the name, and .uupmcreplay file)
    
 ------OEMInput.xml


### Install Tools

Note: Both ADK and WinPE should have the same or higher version as your Windows 10X Image.

[Optional] If you have previous kits (e.g., WP8 Tools), remove them
[Download the ADK Insider Preview ISO](https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewADK) for your host OS version (only tested with Windows_InsiderPreview_ADK_en-us_20279.iso)
Install Deployment Tools, ICD, Configuration Designer, and uncheck the rest if possible/as needed
[Download the Windows Preinstallation Environment ISO](https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewADK) for your host OS version (only tested with 20279 version)
### Install Windows Preinstallation Environment

Configure Your BSP

Board Support Packages (BSP) is a collection of drivers/settings required to run Windows 10X on a hardware platform. The BSP also includes a set of device drivers that are specific to the components/silicon used in the device, mostly in the form of .inf files and their associated .sys/.dll files.

You will need a BSP for your device if you want it to use all of its devices (WiFi, Cameras, etc.).

To configure your BSP, you need to obtain DCH (Universal) Drivers for your device, and then prepare the OEMDriversFM.xml feature manifest XML file with the links to your drivers.

### Prepare DCHU Drivers for Your Hardware
Obtain DCHU Drivers for your hardware (especially GPU)
Find all infs that contain "firmware update" in them and remove them
Copy all remaining drivers to your DCHUDrivers subfolder (\10X\DCHUDrivers)

### Form A BSP for Your Hardware
Use OEMDriversFM.xml example from Albacore

    <?xml version="1.0" encoding="utf-8"?>

    <FeatureManifest Revision="1" SchemaVersion="1.2" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.microsoft.com/embedded/2004/10/ImageUpdate">

        <Drivers>

            <BaseDriverPackages>

                <DriverPackageFile Path="C:\10X\DCHUDrivers\WcosGraphicsDriver.Intel\bin\Drivers\iigd_oc" Name="iigd_dc_base.inf"/>

            </BaseDriverPackages>

        </Drivers>

    </FeatureManifest>

For each of your drivers put a link to it in the form like one above.
Configure Your Image
Edit OEMInput.xml (remove VM_*, uncomment UEFI_Hardware line, add/remove features etc.)
Add a link to your BSP (OEMDriversFM.xml) to your OEMInput.xml like this:

<?xml version="1.0" encoding="utf-8"?>

<OEMInput xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://schemas.microsoft.com/embedded/2019/06/ImageUpdate">

  <Description></Description>

  <DeviceLayoutType>GPT_SPACES_512</DeviceLayoutType>

  <SV>Microsoft</SV>

  <Device>GenericUEFIDevice</Device>

  <ReleaseType>Test</ReleaseType>

  <BuildType>fre</BuildType>

  <Languages>

    <Language Default="true">en-us</Language>

  </Languages>

  <AdditionalFMs>

      <!--Windows 10X Feature Manifests-->

      <AdditionalFM>c:\10X\FM\WindowsCoreProductionFM.xml</AdditionalFM>

      <!-- Your BSMBSP -->

      <AdditionalFM>c:\10X\OEMDriversFM.xml</AdditionalFM>

  </AdditionalFMs>

</OEMInput>


### Build Your Image

Prepare your environment:

Start > open elevated *Deployment and Imaging Tools Environment

In that window, type this (where C:\ is the drive where your Windows 10 Insider Preview ADK is installed):

C:\> cd c:\Program Files (x86)\Windows Kits\10\Tools\bin\i386
Run this command to unregister the imaging toolchain overrides (unless you use a non-production machine):

C:\> "%ProgramFiles(x86)%\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\%PROCESSOR_ARCHITECTURE%\DISM\wimmountadksetup%PROCESSOR_ARCHITECTURE%.exe" /q /uninstall
Run IMGGEN in your Command Prompt window (give a name to your ffu, e.g., SurfaceGo.ffu if your device is Surface Go). Important: Use absolute paths both in files (OEMInput.xml & OEMDriversFM.xml) AND in the command line:

C:\> imggen c:\10X\SurfaceGo.ffu C:\10X\OEMInput.xml C:\10X\Sources AMD64
Prepare USB Drive for Flashing
Note: You can follow Microsoft docs ([Part I: Create Multipartition USB Drive](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/winpe--use-a-single-usb-key-for-winpe-and-a-wim-file---wim#create-two-partition-drive), [Part II: Install WinPE](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/winpe-create-usb-bootable-drive)), or you can follow these instructions (taken from the docs):

Get an empty Flash drive (with size at least 8GB)
In the same Deployment and Imaging Tools Environment's elevated Command Prompt window open diskpart and press Enter
Follow these instructions to create two disks:

List disk 

select disk X (where X is your USB drive) 

clean 

create partition primary size=2048 

active 

format fs=FAT32 quick label="WinPE" 

assign letter=P 

create partition primary 

format fs=NTFS quick label="Images" 

assign letter=I 

exit
Create Working WinPE files by using this command (where C:\WinPE_amd64 is the location of your choice):

copype amd64 C:\WinPE_amd64
Create bootable media with it (where P: is the letter of the FAT32 partition of your USB Flash drive):

MakeWinPEMedia /UFD C:\WinPE_amd64 P:
Copy your Image (.ffu file) to the I: drive (the second partition of your Flash drive formatted with NTFS)
Download and add gdisk64.exe file to the root of your WinPE partition (P: in this example)
Apply Your Image
Apply Your Image on Machine Without Windows 10X Installed On It
Boot from WinPE drive
Open diskpart
Type this:

list disk

Take a note of the name of your device's main disk drive, e.g., disk 0 4. Type exit to leave diskpart 5. Use this command (and specify the correct path to the ffu that you created above, as well the id of your physical drive):


dism /apply-ffu /imagefile:C:\YourDevice.ffu /applydrive:\\.\physicaldrive0
Once complete, remove your USB flash drive
Type exit in the Command Prompt window
Apply Your Image on Machine With Windows 10X Installed On It
Boot from WinPE drive
Type notepad to open notepad
Use File-->Open to find the name of your WinPE disk
Type this to identify the id of your physical drive:

spaceutil get-drive -poolname ospool
Type this (where D:\ is the name of your WinPE disk and 0 in the end of physicaldrive0 is the id of your physical drive):

cd D:\

gdisk64 -l \\.\physicaldrive0

Make sure that it contains OSPool and other partitions of Windows 10X
Type this to clean up the drive (where 0 in the end of physicaldrive0 is the id of your physical drive):

gdisk64 \\.\physicaldrive0

o

w
and press Enter

Use this command (and specify the correct path to the ffu that you created above, as well the id of your physical drive):

dism /apply-ffu /imagefile:C:\YourDevice.ffu /applydrive:\\.\physicaldrive0

Once complete, remove your USB flash drive

Type exit in the Command Prompt window

Load Windows 10X

At this time, your Windows 10X will boot. If everything is correct you should see the OOBE.



## Installing Windows 10X (from cabs with Device Image Generator) on real hardware

Source URL: 
https://osg.wiki/books/windows-10x/page/installing-windows-10x-from-cabs-with-device-image-generator-on-real-hardware

- Created: February 2, 2021
- Last Update: February 4, 2021
- Status: Draft
- Supported Windows 10X Version: 20279

_Disclaimer: Some drivers may fail to load, the guide will be updated with extra tips on extending driver compatibility later_

### Overview
Here's some quick notes on installing Windows 10X on real hardware from cabs using the user-friendly Device Image Generator made by [Albacore](https://twitter.com/thebookisclosed). For this example, we're assuming a system with no other critical disks installed, and a helpful host system being around to set up the initial image.

This guide has been created for the 20279 version of Windows 10X.

### Prerequisites

### Host
- Windows 10 Iron or Cobalt (20279 or 21xxx+) - though 20H2 can also work just fine
- Utility USB flash drive of ~8GB+

### Target
- Graphics card with DCHU drivers available

- UEFI system firmware with the ability to disable Secure Boot

- Boot drive larger than 100 GiB

- Learn how to disable Secure Boot in your device, and change its boot order to allow booting from the USB Flash Drive

### Peripherals

_Note: If your device doesn't have a built-in Ethernet adapter, prepare an external Ethernet adapter (USB/USB-C/USB-C Hub with Ethernet). You won't be able to pass through the OOBE without internet connection._

### Common: Files & Tools

### Workspace

- Create a folder called 10X in the root of your drive, e.g, C:\10X

- Create a subfolder called Sources

- If you are running on a machine that is not the target machine (the one you want to flash Windows 10X onto) create a subfolder called DCHUDrivers

- Use [v0.3.0.0. release](https://github.com/gus33000/UUPMediaCreator/releases/tag/0.3.0.0) of the Gus's UUPMediaCreator(https://github.com/gus33000/UUPMediaCreator)) to download bits by typing this command in the Command Prompt (where dlfolder is the place to put downloaded bits, e.g., C:\10X\dlfolder, and amd64 specifies the architecture; you can specify arm64 for ARM64 build of Windows 10X):

uupdownload -o dlfolder -s Lite -t amd64 -r External -b Dev -a CB -c fe_release_10x -v 10.0.20279.1002 -z test

**Note**: you **must** use -z Test param to download Test build of Windows 10X which includes non-production components.

- Put them into Sources folder (e.g., C:\10X\Sources)

- Make sure that bits are in Sources folder directly (\10X\Sources\*compdb*.cab should be at this level)
[Download overlay.zip](https://gist.github.com/riverar/53d204bb275003fa9fcb387ff6a72530) from Rafael

- Unpack it to your Sources folder (e.g., C:\10X\Sources)

- Open command line in the Sources folder and run fixup.cmd in it

- Copy the appx folder from the downloaded folder (with bits) to the root of your packages folder (e.g., C:\10X\Sources)

- Create Tools folder

- Create Devices folder

- Create FFUs folder

- Create FMFiles folder

- Extract FM.xml files from all CABs that contain FM~ in their name into a folder called FMFiles by using this command (thanks to [Steve Troughton-Smith](https://twitter.com/stroughtonsmith/) ([Tweet](https://twitter.com/stroughtonsmith/status/1356637737223348224))):

expand -i Sources\Retail\AMD64\fre\*FM~*.cab -f:*FM.xml Sources\FMFiles\

- Your resulting folder structure should look like this:

(disk root)

|

-----10X

     |

     ------DCHUDrivers (only if your target machine differs from the one you will build this image)

     ------FMFiles

     ------Sources

           |

           -----appx (includes folders for each AppX)

           -----Retail

                |

                -----%Architecture_Name% (e.g., AMD64)

                     |

                     -----fre (includes the rest of the cabs)

           -----(several top-most cabs with compdb in the name, and .uupmcreplay file)

     ------Tools

     ------Devices

     ------FFUs


### Install Tools

_Note: Both ADK and WinPE should have the same or higher version as your Windows 10X Image._

-[Optional] If you have previous kits (e.g., WP8 Tools), remove them

- Download the ADK Insider Preview ISO here: [https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewADK](https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewADK) for your host OS version (only tested with Windows_InsiderPreview_ADK_en-us_20279.iso)

- Install Deployment Tools, ICD, Configuration Designer, and uncheck the rest if possible/as needed

- Download the Windows Preinstallation Environment ISO here: [https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewADK](https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewADK) for your host OS version (only tested with 20279 version)

- Install Windows Preinstallation Environment

- Download Windows Image Generator here: [https://mega.nz/file/KjIQDRyT#qPR_GNHcRYivreZyhDICSOhmngsKJsWuW5JSpIA6P6M](https://mega.nz/file/KjIQDRyT#qPR_GNHcRYivreZyhDICSOhmngsKJsWuW5JSpIA6P6M) (also see tweet [https://twitter.com/thebookisclosed/status/1356074468330917888](https://twitter.com/thebookisclosed/status/1356074468330917888))

- Unpack it to (disk root)\10X\Tools

- Download updates to it here: [https://mega.nz/file/q2QSGLRC#Z8Vy8N8Qz0Bn6wR9gxOlhlad0FP6nwbzCzRxheRlVm](https://mega.nz/file/q2QSGLRC#Z8Vy8N8Qz0Bn6wR9gxOlhlad0FP6nwbzCzRxheRlVmI)

- Unpack it over the existing files to (disk root)\10X\Tools

### Configure Your BSP
Board Support Packages (BSP) is a collection of drivers/settings required to run Windows 10X on a hardware platform. The BSP also includes a set of device drivers that are specific to the components/silicon used in the device, mostly in the form of .inf files and their associated .sys/.dll files.

You will need a BSP for your device if you want it to use all of its devices (WiFi, Cameras, etc.).

To configure your BSP, you need to obtain DCH (Universal) Drivers for your device, and then prepare the OEMDriversFM.xml feature manifest XML file with the links to your drivers.

###  Prepare DCHU Drivers for Your Hardware

### Common Steps

- Go to (disk root)\10X\Tools\ and open DevImgGen.exe

![image](https://user-images.githubusercontent.com/12032735/235292838-a2dc099d-7080-4888-8439-9260f3ce1e9a.png)


### Extracting Drivers From Your Target Machine
This is the case when your target machine is the same you're building this image on.

_Example: you have Surface Pro 6 and you want to flash it with Windows 10X. You use Device Image Generator to extract current drivers from your Windows 10 machine._

- In the Windows Device Image Generator use the first menu option ("Export drivers from this PC") to extract drivers from the current machine

- Specify location for storing your drivers package in the opened window to 10X\Devices

![image](https://user-images.githubusercontent.com/12032735/235292854-5e4dae3e-3075-43f4-9a81-83685302e87f.png)


Click on "Start export"


### Using Downloaded Drivers
This is the case when your target machine is different from the one you're building this image on.

Example: you have Surface Pro 6 and Surface Go. You want to flash your Surface Go with Windows 10X. You use Device Image Generator to generate device driver package from the drivers you've downloaded for your Surface Go.

- Obtain DCHU Drivers for your hardware (especially GPU)
- In the Windows Device Image Generator use the second menu option to generate device drivers package from your DCHU drivers folder
- In the "Create configuration packages" specify location of your DCHU drivers ((disk root)\10X\DCHUDrivers), and specify location for storing your drivers package in the opened window to 10X\Devices
- Click "Process drivers"

### [Optional] Edit A BSP for Your Hardware

This is only needed if some of the devices shall not be used.

Use DeviceDriversPackageFM.xml generated by the Device Image Generator, located at (disk root)\10X\Devices and comment out items that shall not be used:

    <?xml version="1.0" encoding="utf-8"?>

    <FeatureManifest Revision="1" SchemaVersion="1.2" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.microsoft.com/embedded/2004/10/ImageUpdate">

        <Drivers>

            <BaseDriverPackages>

                <DriverPackageFile Path="C:\10X\DCHUDrivers\Intel\bin\Drivers\iigd_oc" Name="iigd_dc_base.inf"/>

                <!-- <DriverPackageFile Path="C:\10X\DCHUDrivers\SurfaceACPIBattery\bin\Drivers\iigd_oc" Name="SurfaceACPIBattery.inf"/>-->

                <DriverPackageFile Path="C:\10X\DCHUDrivers\SurfacePen\bin\Drivers\SurfacePen" Name="SurfacePen.inf"/>

            </BaseDriverPackages>

        </Drivers>

    </FeatureManifest>

Note: If your target machine is Surface Go, remove reference to SurfaceACPIBattery.inf.

### [Optional] Configure Your Image
Note: Not yet supported by the tool (OEMInput.xml is generated on the fly currently).

- Edit OEMInput.xml if needed.

### Build Your Image
- Prepare your environment:

Start > open elevated *Deployment and Imaging Tools Environment

- In that window, type this (where C:\ is the drive where your Windows 10 Insider Preview ADK is installed):

C:\> cd c:\Program Files (x86)\Windows Kits\10\Tools\bin\i386

- Unless you use a non-prod machine, run this command to unregister the imaging toolchain overrides:

C:\> "%ProgramFiles(x86)%\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\%PROCESSOR_ARCHITECTURE%\DISM\wimmountadksetup%PROCESSOR_ARCHITECTURE%.exe" /q /uninstall

- Use third option in the Windows Device Image Generator to begin generation of your Image (ffu). Use (disk root)\10X\Sources as the location of OS packages. Use (disk root)\10X\FFUs folder for storing your resulting FFU. Use (disk root)\10X\Devices as the location of your driver configuration packages.

- Click on "Start building", and make sure to allow the separate elevated process to start. It will start the process of building the image.
![image](https://user-images.githubusercontent.com/12032735/235293245-a3efb8f7-5011-4e8b-9979-8c942629109f.png)


### Prepare USB Drive for Flashing
Note: You can follow Microsoft docs ([Part I: Create Multipartition USB Drive](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/winpe--use-a-single-usb-key-for-winpe-and-a-wim-file---wim#create-two-partition-drive), [Part II: Install WinPE](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/winpe-create-usb-bootable-drive)), or you can follow these instructions (taken from the docs):

- Get an empty Flash drive (with size at least 8GB)

- In the same Deployment and Imaging Tools Environment's elevated Command Prompt window open diskpart and press Enter

- Follow these instructions to create two disks:

List disk 

select disk X (where X is your USB drive) 

clean 

create partition primary size=2048 

active 

format fs=FAT32 quick label="WinPE" 

assign letter=P 

create partition primary 

format fs=NTFS quick label="Images" 

assign letter=I 

exit

- Create Working WinPE files by using this command (where C:\WinPE_amd64 is the location of your choice):

copype amd64 C:\WinPE_amd64

- Create bootable media with it (where P: is the letter of the FAT32 partition of your USB Flash drive):

MakeWinPEMedia /UFD C:\WinPE_amd64 P:

- Copy your Image (.ffu file) to the I: drive (the second partition of your Flash drive formatted with NTFS)

- Download and add gdisk64.exe file to the root of your WinPE partition (P: in this example)


### Apply Your Image

### Apply Your Image on Machine Without Windows 10X Installed On It

- Boot from WinPE drive

- Open diskpart

- Type this:

list disk

Take a note of the name of your device's main disk drive, e.g., disk 0 4. Type exit to leave diskpart 5. Use this command (and specify the correct path to the ffu that you created above, as well the id of your physical drive):

dism /apply-ffu /imagefile:C:\\YourDevice.ffu /applydrive:\\.\physicaldrive0
Once complete, remove your USB flash drive

- Type exit in the Command Prompt window


### Apply Your Image on Machine With Windows 10X Installed On It

- Boot from WinPE drive

- Type notepad to open notepad

Use File-->Open to find the name of your WinPE disk

- Type this to identify the id of your physical drive:

spaceutil get-drive -poolname ospool

- Type this (where D:\ is the name of your WinPE disk and 0 in the end of physicaldrive0 is the id of your physical drive):

cd D:\

gdisk64 -l \\.\physicaldrive0

- Make sure that it contains OSPool and other partitions of Windows 10X

- Type this to clean up the drive (where 0 in the end of physicaldrive0 is the id of your physical drive):

gdisk64 \\.\physicaldrive0

o

w

and press Enter

- Use this command (and specify the correct path to the ffu that you created above, as well the id of your physical drive):

dism /apply-ffu /imagefile:C:\YourDevice.ffu /applydrive:\\.\physicaldrive0

Once complete, remove your USB flash drive

- Type exit in the Command Prompt window

### Load Windows 10X
At this time, your Windows 10X will boot. If everything is correct you should see the OOBE.


## Reverting 10X boot restrictions & returning to classic 10

Source URL: 
https://osg.wiki/books/windows-10x/page/reverting-10x-boot-restrictions-returning-to-classic-10




## Installing Windows 10X 20279 (emulator image) on real hardware

Source URL: 
https://osg.wiki/books/windows-10x/page/installing-windows-10x-20279-emulator-image-on-real-hardware

Here's some quick notes on installing Windows 10X on real hardware from emulator image or a prepared VHDX. For this example, we're assuming a system with no other critical disks installed, and a helpful host system being around to set up the initial image.

The guide has been updated for the 20279 image recently provided by [@thebookisclosed](https://twitter.com/thebookisclosed/status/1349516296073916417). Ideally, you'd build your own .ffu image from the .cabs.

Here's a link to [Unofficial Guide to Build Windows 10X .ffu Image & Apply To Real Hardware](https://osg.wiki/books/windows-10x/page/installing-windows-10x-from-cabs-on-real-hardware).

Prerequisites
Host
Windows 10 Iron or Cobalt (20279 or 21xxx+).
Utility USB flash drive of ~32GB+.
Target
CPU with Hyper-V support for VAIL. No VAIL in the newer build.
Graphics card with DCHU drivers available.
UEFI system firmware with the ability to disable Secure Boot.
Boot drive larger than 128 GiB. An 128 GB SSD usually isn't.
Preferred: 4Kn boot drive. We'll provide steps a bit later for converting the image.
Host work
Fetch and mount the emulator image
Make sure you have a clean .vhdx from the download link, which we shall refer to as Flash.vhdx from now on. Copy it someplace, and preferably keep another backup as well.

Mount it using PowerShell (as administrator):

1
Mount-VHD "X:\WCOS\Flash.vhdx"
Check if the emulator image is mounted correctly:

1
Get-StoragePool -FriendlyName OSPool
This should look like the following:

1
FriendlyName OperationalStatus HealthStatus IsPrimordial IsReadOnly     Size AllocatedSize
2
------------ ----------------- ------------ ------------ ----------     ---- -------------
3
OSPool       OK                Healthy      False        False      127.9 GB      21.81 GB
Gather UpdateApp and verify it works
Start diskpart so you can mount MainOS:

1
list volume
2
# select the volume called MainOS
3
select volume 42
4
# assuming M: is free
5
assign letter=m
6
​
7
exit
From the MainOS partition, go and hunt down the following files and drop them in a standalone folder (for example, X:\WCOS\Tools):

\Windows\Servicing

UpdateApp.exe
CbsApi.dll
CbsMsg.dll
\Windows\System32

CbsCore.dll
DrvServicing.dll
IUSpaces.dll
IUSpaces_vb.dll (copy and rename IUSpaces.dll)
UpdateAPI.dll
cimfs.dll
cmiadapter.dll
cmiaisupport.dll
cmintegrator.dll
dpx.dll
drvstore.dll
msdelta.dll
mspatcha.dll
mspatchc.dll
turbostack.dll
wcp.dll
wdscore.dll
Run cmd.exe as administrator, go to the tool directory, and try getting the installed packages on the image:

1
cd /d X:\WCOS\Tools
2
updateapp getinstalledpackages
The result should look a lot like the following:

1
UpdateApp - Update Application for Windows Mobile
2
​
3
[00:00:00] Loaded servicing stack from X:\wcos\tools with session name IUPackageInfoSession_EFIESP
4
[00:00:00] External storage staging directory is: (null)
5
[00:00:00] Closing session IUPackageInfoSession_EFIESP
6
[00:00:00] Loaded servicing stack from X:\wcos\tools with session name IUPackageInfoSession_MainOS
7
[00:00:00] External storage staging directory is: (null)
8
[00:00:01] Closing session IUPackageInfoSession_MainOS
9
164 packages:
10
        Microsoft-OneCore-HyperV-Guest-UpdateOS-Package~31bf3856ad364e35~amd64~en-US~10.0.19563.1000, UpdateOS
11
        Microsoft-OneCore-HyperV-Guest-UpdateOS-Package~31bf3856ad364e35~amd64~~10.0.19563.1000, UpdateOS
12
        Microsoft-OneCore-ServicingStack-UpdateOS-Package~31bf3856ad364e35~amd64~~10.0.19563.1000, updateos
13
        Microsoft-OneCore-ServicingStack-UpdateOS-UX-Package~31bf3856ad364e35~amd64~~10.0.19563.1000, updateos
14
        Microsoft-OneCoreUpdateOS-Product-Package~31bf3856ad364e35~amd64~en-US~10.0.19563.1000, updateos
15
        Microsoft-OneCoreUpdateOS-Product-Package~31bf3856ad364e35~amd64~~10.0.19563.1000, updateos
16
        Microsoft-Windows-OneCoreUpdateOS-ImageCustomization-Package~31bf3856ad364e35~amd64~~10.0.19563.1000, updateos
17
        Microsoft-Composable-ModernPC-BootEnvironment-Core-CodeIntegrity-Sbcp-Package~31bf3856ad364e35~amd64~~10.0.19563.1000, EFIESP
18
        Microsoft-OneCore-BcdBootoption-Package~31bf3856ad364e35~amd64~~10.0.19563.1000, EFIESP
19
        
20
        [...]
21
        
22
getinstalledpackages completed successfully
23
command took 7 seconds
If it does, congratulations! You can move on to the next step.

Inject graphics and network drivers
In 20279, these steps may arbitrarily fail. You can execute them from Windows PE as well after copying the image, if you copy the drivers to your USB flash drive, and can tell which drive letter is your UFD.

For this example we'll show the Intel HD Graphics driver, but you might need to add more INFs depending on your hardware. If you can't find the right INFs, why are you even doing this?

Place extracted Intel drivers in a directory, so that you have e.g. X:\WCOS\DHCUDrivers\Graphics\iigd_dch.inf. Open iigd_dch.inf, and note down the values for 'Provider' and 'DriverVer'. For me, those were:

1
Provider=%Intel%
2
DriverVer=08/23/2019,26.20.100.7158
The provider name is an indirected variable here, so we go and find what %Intel% meant as well. A bit below in the INF, we find the following:

1
Intel         = "Intel Corporation"
Good! Now, invoke updateapp with the data we've just discovered to install the INF to the BSP partition in your WCOS image:

1
updateapp install "DriverPackage|X:\WCOS\DHCUDrivers\Graphics\iigd_dch.inf|Intel_Corporation-iigd_dch.inf~amd64~26.20.100.7158~bsp|0"
Note the recurrence of Intel_Corporation and 26.20.100.7518. The installation process will complain with an error code of c0880005 if you get the 'keyform' wrong.

The general rule for inf file names and provider names in the 'keyform' is the following:

Any space in the inf name or the provider name must get replaced by an underscore '_'
Any dash in the inf name or the provider name must get replaced by an underscore '_'
Finally, commit and finalize the image so future update application won't fail:

1
updateapp finalizecommit
After you've installed your favorite driver packages, we can prepare the utility flash drive.

Make a utility flash drive
Gather the following assets into a directory we'll label X:\WCOS\UtilityDrive\Boot:

From an ISO of Windows 10 21286 or above (you can get it from the Windows Insider Preview 'advanced' page):

boot\
EFI\
sources\boot.wim
bootmgr.efi
For later servicing, your WCOS\Tools folder. Use a hex editor to replace any mention of the Unicode string X:\Windows in UpdateAPI.dll and UpdateApp.exe with something like X:\Wbndows, or expect any servicing tasks to fail.

An x64 [EFI shell](https://github.com/tianocore/edk2/blob/UDK2018/ShellBinPkg/UefiShell/X64/Shell.efi?raw=true). Rename EFI\boot\bootx64.efi to EFI\boot\winx64.efi, and name the shell as EFI\boot\bootx64.efi. You'll need the shell in order to ever boot regular Windows again (including PE).

A file called startup.nsh in the root:

1
dmpstore -d SecureBootPlatformID -guid 77FA9ABD-0359-4D32-BD60-28F4E78F784B
2
fs0:\efi\boot\winx64.efi
3
fs1:\efi\boot\winx64.efi
4
fs2:\efi\boot\winx64.efi
5
fs3:\efi\boot\winx64.efi
6
fs4:\efi\boot\winx64.efi
7
fs5:\efi\boot\winx64.efi
8
fs6:\efi\boot\winx64.efi
9
fs7:\efi\boot\winx64.efi
10
fs8:\efi\boot\winx64.efi
11
fs9:\efi\boot\winx64.efi
12
fsA:\efi\boot\winx64.efi
If you are having troubles getting back to Windows PE/Windows Desktop, you may also try the following extra commands in startup.nsh: (Warning: these will kill every variables you have saved on your system)

1
dmpstore -d -guid BA57E015-65B3-4C3C-B274-659192F699E3
2
dmpstore -d -guid 77FA9ABD-0359-4D32-BD60-28F4E78F784B
3
dmpstore -d -guid EAEC226F-C9A3-477A-A826-DDC716CDC0E3
gdisk64.exe from [GPT fdisk](http://www.rodsbooks.com/gdisk/download.html).

[ddrelease64.exe](http://www.chrysocome.net/download).

Partitioning
Connect your UFD.
Open diskpart.
list disk, select disk the right disk, or you'll lose all data on it and will have to do a long partition scan to have any hopes of retrieving your data, and clean + convert gpt.
create partition primary size=5000, format fs=fat32 quick, assign letter=y to make a bootable FAT32 partition.
create partition primary, format fs=exfat quick, assign letter=z to make an exFAT partition to house the VHDX.
Putting things in place
Place your boot drive directory on the drive you called Y:. Dismount-VHD "X:\WCOS\Flash.vhdx in your PowerShell to unmount the VHDX, and copy the VHDX to Z:. You should now have a tree structure similar to:

1
Y:\
2
    Boot\
3
    EFI\
4
    Sources\
5
    Tools\
6
    startup.nsh
7
    
8
Z:\
9
    Flash.vhdx
Eject and unplug the UFD.

Target work
Use your throwaway laptop or other modern enough system with larger-than-128GB system drive. Make sure Secure Boot is off.

Boot Windows PE
Boot it on the target. Really. Once you get into Setup, press Shift-F10 to open a command prompt. Go back and open another, for good measure. Alt-Tab works for switching here.

Copy the VHD (destructive!)
Find out where your USB flash drive is mounted. This will involve doing a lot of the following:

1
C:
2
dir
3
D:
4
dir
5
E:
6
dir
7
F:
8
dir
Here, we'll assume the boot volume is D: and the volume with Flash.vhdx is E:.

Open diskpart, and attach the VHD:

1
select vdisk file=E:\flash.vhdx
2
attach vdisk readonly
3
# wait a minute or so
4
list disk
5
# if MainOS etc. show up as online, good!
Note down the ID of a 2048 MB disk with a 2048 MB free space, and subtract 1 from it.

1
  # note: there's no 16
2
  Disk 17   Online         2048 MB  2048 MB
The ID to note down, therefore, is 16. Also, note down the ID of the target disk (3 in this case).

Wipe it. Yes. That's data loss for you. Make sure you've got backups of anything important on there.

1
select disk 3
2
clean
3
convert mbr
4
exit
(replacing 3)

Copy the VHDX's content to your disk:

1
E:\Tools\ddrelease64 if=\\.\physicaldrive16 of=\\.\physicaldrive3 bs=8M --progress
(replacing 16 and 3)

... and go have a hot beverage while waiting for this to hit 131072M.

Rebuild the GPT (for 512-byte disks only)
You probably have a 512-byte disk, so you're going to have to rebuild the GPT. Yay!

Run commands along the following:

1
> E:\tools\gdisk64 -l \\.\physicaldrive16
2
[..]
3
Number  Start (sector)    End (sector)  Size       Code  Name
4
   1             512            8703   32.0 MiB    EF00  BS_EFIESP
5
   2            8704        33554426   128.0 GiB   4202  OSPool
Remember the numbers (start, end, code and name) for each partition. Multiply the numbers by 8 (since 4K/512 = 8) - so you get 4096, 69624, etc.

Now, we'll create a new GPT for the target disk:

1
E:\tools\gdisk64 \\.\physicaldrive3
2
# accept any warning
3
x
4
z
5
​
6
E:\tools\gdisk64 \\.\physicaldrive3
7
# accept the warning
8
n
9
1
10
4096
11
69631
12
EF00
13
​
14
n
15
2
16
69632
17
268435415
18
4202
19
​
20
c
21
1
22
BS_EFIESP
23
​
24
c
25
2
26
OSPool
27
​
28
p
29
# check if it makes sense - matches the above but with different sector numbers
30
w
Exit all open windows, and your system should reboot.

Boot Windows PE, again
Boot into Windows PE again - not the internal disk you just overwrote. Verify in diskpart if you can list volume and it'll show MainOS etc. without you having attached the VHD.

Remove WCOS Security
In Windows PE, open diskpart and do select volume. Find the volume named ÈFIESP we will assume here its volume id is 6, yours may be different. Then we run select volume 6 and assign. Do list volume again to find the drive letter of EFIESP, in our case it's E:, yours may be different.

Delete the following file: del E:\efi\Microsoft\Boot\SecureBootPolicy.p7b

You may additionally replace winsipolicy.p7b with the one from a desktop sku (the file is located in the same folder).

Boot W10X
OK, now you can boot your internal disk. If you haven't followed the Remove WCOS Security instructions, this will set a Secure Boot policy value, however, so you'll have to boot your utility flash drive again if you want to boot any other Windows media (or otherwise execute the dmpstore command).

If everything's right, you should be booting into Windows 10X, and your graphics adapter might even be working.

