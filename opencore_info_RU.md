# Внесенные изменения в EFI на основе OpenCore

Русский | [English](./opencore_info.md)

Я делал все по гайду с сайта dortania для платформы x99 - https://dortania.github.io/OpenCore-Install-Guide/config-HEDT/haswell-e.html

Вот список заметок и изменений которые я сформировал следуя этому гайду:

```
------

Kexts

------

Обязательные:

Lilu
VirtualSMC
WhateverGreen

-
Опциональные:

кексты-плагины для VirtualSMC
AppleALC
    https://github.com/acidanthera/AppleALC/




RealtekRTL8111

USBInjectAll v0.8.1 - https://github.com/daliansky/OS-X-USB-Inject-All
    Можно донастроить с помощью - https://github.com/USBToolBox/tool
    Можно донастроить с помощью - https://github.com/corpnewt/USBMap
    Можно донастроить с помощью - https://github.com/benbaker76/Hackintool
    Можно донастроить с помощью - https://ihackline.com/usb-legacy-kext/

CpuTscSync
    https://github.com/acidanthera/CpuTscSync
    https://github.com/ChefKissInc/ForgedInvariant
    https://github.com/CloverHackyColor/VoodooTSCSync
    ResetTSCAdjust.efi - https://olarila.com/topic/32098-cputscsync-voodootscsync-and-disabling-xcpm_urgency/

NVMeFix
    https://github.com/acidanthera/NVMeFix/releases

Ethernet
    https://github.com/Mieze/RTL8111_driver_for_OS_X/releases/download/2.4.2/RealtekRTL8111-V2.4.2.zip
    * более новые версии не работают, по крайней мере на данной конфигурации ПК в macOS Ventura

RestrictEvents
    https://github.com/acidanthera/RestrictEvents

FeatureUnlock
    https://github.com/acidanthera/FeatureUnlock

VoodooHDA
    https://github.com/CloverHackyColor/VoodooHDA
    * ставить в систему, а не в папку с кекстами в EFI - https://www.applelife.ru/threads/delaem-zvuk-na-osnove-voodoohda.18413/page-274#post-938553
    * нужен частично или полностью отключенный SIP






--------

SSDTs

High End Desktop
Haswell-E

Есть 3 способа для SSDT:
1. Использовать универсальные заранее созданные файлы - Prebuilt
2. Использовать инструменты автоматизирующие создание SSDT под конкретное оборудование - Automated tools
3. Ручное создание и компиляция SSDT-файлов - Manually creating them

SSDT-EC:
    SSDT-EC-USBX-DESKTOP - для Desktop поколения Skylake+
    SSDT-EC-DESKTOP - для поколения Broadwell и более старых
    Но на https://dortania.github.io/Getting-Started-With-ACPI/ssdt-methods/ssdt-prebuilt.html#haswell-and-broadwell-e ссылка на Skylake+, хотя это раздел для Haswell

SSDT-RTC0-RANGE:
    SSDT-AWAC - для большинства случаев
    SSDT-RTC0-RANGE-HEDT - для x99 и x299








---------

config.plist


ACPI

Add
Удаляем все пункты, которые там были
Добавляем все файлы из папки ACPI




Booter

Quirks

AvoidRuntimeDefrag: YES
EnableSafeModeSlide: YES
EnableWriteUnprotector: YES
ProvideCustomSlide: YES
SetupVirtualMap: YES




DeviceProperties

Add

Обычно звук располагается в карте устройств по пути
PciRoot(0x0)/Pci(0x1b,0x0)
И для работы звука с кекстом AppleALC нужно добавить параметр layout-id с значением лэйаута из таблицы совместимости
https://github.com/acidanthera/AppleALC/wiki/Supported-codecs




Kernel

Add

Удаляем все пункты, которые были изначально
Добавляем кексты из папки Kexts
!!! ОБЯЗАТЕЛЬНО ставим кекст Lilu на первое место в списке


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
XhciPortLimit	YES              -      Отключить, если используется macOS 11.3+
CustomSMBIOSGuid: NO
DisableIoMapperMapping: NO
DisableLinkeditJettison: YES
DisableRtcChecksum: NO
ExtendBTFeatureFlags NO
IncreasePciBarSize: NO
LegacyCommpage: NO
SetApfsTrimTimeout: -1

DisableIoMapperMapping - требуется включить, если у вас возникли проблемы с Wi-Fi/Ethernet/Thunderbolt при включённом VT-D и установленной памяти более 16 ГБ. Эта проблема требует исправления таблицы DMAR. (открывает новое окно)с удаленными зарезервированными областями памяти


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

Удаляем все пункты, которые были изначально
Добавляем .efi-файлы из папки Drivers
!!! ОБЯЗАТЕЛЬНО ставим драйвер OpenRuntime.efi
 на первое место в списке


Quirks

IgnoreInvalidFlexRatio	YES	
UnblockFsConnect	NO
DisableSecurityPolicy: NO
RequestBootVarRouting: YES
```