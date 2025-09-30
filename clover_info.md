# Внесенные изменения в EFI на основе Clover

Кексты и ACPI-таблицы используются те же, что и с OpenCore

Я отталкивался от config.plist из данной папки EFI - https://github.com/Andrej-Antipov/X99-K9-Machinist-Hackintosh/blob/main/MacPro-Clover-5153-Ventura-X99K9-iEngeneer.zip

А потом минимизировал внесенные изменения, чтобы было легче сравнивать стандартный конфиг с моим измененным.

```

ACPI
    SSDT
        Generate
            PluginType true
            CStates false
            PStates false
Boot
    Arguments
        -v debug=0x100 keepsyms=1 npci=0x2000
CPU
    SavingMode 1
    Type 0x0A01
    UseARTFrequency false
Devices
    USB
        Inject true
GUI
    Language ru:0
KernelAndKextPatches
    FakeCPUID 0x0306C3
Quirks
    AppleXcpmExtraMsrs true
    AppleXcpmForceBoost true
    EnableSafeModeSlide true
    FuzzyMatch true
    ProvideCustomSlide true
    ThirdPartyDrives true
RtVariables
    BooterConfig 0x0
    CsrActiveConfig 0x3E7

SMBIOS_capitan - удалил
SMBIOS_ventura - удалил

```

В изучении и осознании Clover могут помочь:
- КЦХ - https://github.com/CloverHackyColor/CloverBootloader/releases/download/5160/Clover_Of_Khaki_Color_5160_rus.pdf
- https://github.com/5T33Z0/Clover-Crate
- https://sourceforge.net/p/cloverefiboot/wiki/Boot/
- https://github.com/CloverHackyColor/Clover-Documentation
- https://cloverhackycolor.github.io/Clover-Documentation/
- https://github.com/CloverHackyColor/CloverBootloader/wiki