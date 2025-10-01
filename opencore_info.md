# Changes made to EFI based on OpenCore

[Русский](./opencore_info_RU.md) | English

I did everything according to the guide from the dortania website for the x99 platform - https://dortania.github.io/OpenCore-Install-Guide/config-HEDT/haswell-e.html

Here is a list of notes and changes that I have compiled following this guide:

```
------

Kexts

------

Required:

Lilu
VirtualSMC
WhateverGreen

-
Optional:

kexts-plug-ins for VirtualSMC
AppleALC
    https://github.com/acidanthera/AppleALC/




RealtekRTL8111

USBInjectAll v0.8.1 - https://github.com/daliansky/OS-X-USB-Inject-All
    You can customize it using - https://github.com/USBToolBox/tool
    You can customize it using - https://github.com/corpnewt/USBMap
    You can customize it using - https://github.com/benbaker76/Hackintool
    You can customize it using - https://ihackline.com/usb-legacy-kext/

CpuTscSync
    https://github.com/acidanthera/CpuTscSync
    https://github.com/ChefKissInc/ForgedInvariant
    https://github.com/CloverHackyColor/VoodooTSCSync
    ResetTSCAdjust.efi - https://olarila.com/topic/32098-cputscsync-voodootscsync-and-disabling-xcpm_urgency/

NVMeFix
    https://github.com/acidanthera/NVMeFix/releases

Ethernet
    https://github.com/Mieze/RTL8111_driver_for_OS_X/releases/download/2.4.2/RealtekRTL8111-V2.4.2.zip
* newer versions do not work, at least on this PC configuration in macOS Ventura

RestrictEvents
    https://github.com/acidanthera/RestrictEvents

FeatureUnlock
    https://github.com/acidanthera/FeatureUnlock

VoodooHDA
    https://github.com/CloverHackyColor/VoodooHDA
    * install it in the system, not in the folder with the cupcakes in EFI - https://www.applelife.ru/threads/delaem-zvuk-na-osnove-voodoohda.18413/page-274#post-938553
    * partially or completely disabled SIP is needed






--------

SSDTs

High End Desktop
Haswell-E

There are 3 ways for SSDT:
1. Use universal Prebuilt files.
2. Use tools that automate the creation of SSDT for specific equipment - Automated tools
3. Manual creation and compilation of SSDT files - Manually creating them

SSDT-EC:
SSDT-EC-USBX-DESKTOP - for Skylake+ Desktop generation
    SSDT-EC-DESKTOP - for the Broadwell generation and older
    But on https://dortania .github.io/Getting-Started-With-ACPI/ssdt-methods/ssdt-prebuilt.html#haswell-and-broadwell-e link to Skylake+, although this is a section for Haswell

SSDT-RTC0-RANGE:
SSDT-AWAC - for most cases
    SSDT-RTC0-RANGE-HEDT - for x99 and x299








---------

config.plist


ACPI

Add
We delete all the items that were there.
Adding all files from the ACPI folder




Booter

Quirks

AvoidRuntimeDefrag: YES
EnableSafeModeSlide: YES
EnableWriteUnprotector: YES
ProvideCustomSlide: YES
SetupVirtualMap: YES




DeviceProperties

Add

Usually the sound is located in the device map along the way
PciRoot(0x0)/Pci(0x1b,0x0)
And to work with the AppleALC kext, you need to add the layout-id parameter with the layout value from the compatibility table.
https://github.com/acidanthera/AppleALC/wiki/Supported-codecs




Kernel

Add

We delete all the items that were originally
Adding cupcakes from the Kexts folder
!!! Be SURE to put the Lilu cupcake at the top of the list.


Emulate

Cpuid1Data: C3060300 00000000 00000000 00000000
Cpuid1Mask: FFFFFFFF 00000000 00000000 00000000
DummyPowerManagement: No
MinKernel: Leave this blank
MaxKernel: Leave this blank

Quirks

AppleCpuPmCfgLock	NO
AppleXcpmCfgLock	YES
AppleXcpmExtraMsrs	YES
DisableIoMapper	YES
LapicKernelPanic	NO
PanicNoKextDump	YES
PowerTimeoutKernelPanic	YES
XhciPortLimit YES - Disable if using macOS 11.3+
CustomSMBIOSGuid: NO
DisableIoMapperMapping: NO
DisableLinkeditJettison: YES
DisableRtcChecksum: NO
ExtendBTFeatureFlags NO
IncreasePciBarSize: NO
LegacyCommpage: NO
SetApfsTrimTimeout: -1

DisableIoMapperMapping - must be enabled if you have problems with Wi-Fi/Ethernet/Thunderbolt with VT-D enabled and more than 16 GB of memory installed. This issue requires fixing the DMAR table. (opens a new window) with deleted reserved memory areas


Scheme

FuzzyMatch: True
KernelArch: x86_64
KernelCache: Auto






Misc

Boot

HideAuxiliary	YES


Debug

AppleDebug	YES
ApplePanic	YES
DisableWatchDog	YES
Target	67
DisplayLevel: 2147483650
SysReport: NO

Security

AllowSetDefault	YES	
BlacklistAppleUpdate	YES	
ScanPolicy	0	
SecureBootModel	Default
Vault	Optional
ApECID: 0
AuthRestart: NO
DmgLoading: Signed
ExposeSensitiveData: 6
ScanPolicy: 0




NVRAM

Add

4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14
DefaultBackgroundColor - 00000000: Syrah Black

7C436110-AB2A-4BBB-A880-FE41995C9F82
boot-args: -v debug=0x100 keepsyms=1 npci=0x2000
csr-active-config: 00000000
run-efi-updater: No
prev-lang:kbd: <>

Quirk

LegacyOverwrite	YES
WriteFlash	NO





PlatformInfo

iMacPro1,1

Automatic: YES
AdviseFeatures: NO
MaxBIOSVersion: NO
ProcessorType: 0
SpoofVendor: YES
SystemMemoryStatus: Auto
UpdateDataHub: YES
UpdateNVRAM: YES
UpdateSMBIOS: YES
UpdateSMBIOSMode: Create






UEFI

ConnectDrivers: YES

Drivers

We delete all the items that were originally
Adding .efi files from the Drivers folder
!!! Be sure to put the OpenRuntime.efi driver
at the top of the list.


Quirks

IgnoreInvalidFlexRatio	YES	
UnblockFsConnect	NO
DisableSecurityPolicy: NO
RequestBootVarRouting: YES
```