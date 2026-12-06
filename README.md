# Hackintosh on x99 with processor Haswell-EP

---

I have recorded video guides on installing, configuring, and "realizing" hackintosh on both x99 and other platforms - https://www.youtube.com/playlist?list=PLRtO9enVjtINFUYl7YPQMhmYMxRZ83QUU

I haven’t had a computer on the x99 platform for a long time, so I can’t update and test hackintosh and macOS on this platform.

Later, I moved to the Z690 on LGA 1700 platform and installed [hackintosh on PC with Intel i7-14700](https://github.com/Drovosek01/hackintosh-lga1700-raptor-lake-i7-14700-msi-z690-tomahawk)

---

[Русский](./README_RU.md) | English

EFI folders with OpenCore and Clover boot loaders for the x99 platform (for my computer)

I have recorded video guides on installing, configuring, and "realizing" hackintosh on both x99 and other platforms - https://www.youtube.com/playlist?list=PLRtO9enVjtINFUYl7YPQMhmYMxRZ83QUU

## Hardware:

- Processor: Intel Xeon E5-2666 v3 (Haswell-EP)
- Graphics Card: Sapphire RX580 Nitro+ 4Gb | RX 6600
- RAM: 64GB (16 x 4) 1600 MHz Samsung ECC Reg
- Motherboard: Jingyue X99 Titanium D3
  - Chipset: Intel Lynx Point B85
  - Network card: Realtek RL8168/8111 Ethernet
- Audio chip: ALC887
- Wifi + Bluetooth: Broadcom BCM4331 (BCM94331) 802.11n
- Drives:
  - WD Black SN730 1TB - SSD NVMe
  - 2 Western Digital HDD
- Power supply: Aerocool VX Plus 500
- Monitors:
  - EnVision LCD2361 (1920x1080) - via DVI-D
  - HP Z23n (1920x1080) - via DisplayPort

## What doesn't work:

1. Sleep, but this is standard on Chinese x99 motherboards.
   - I didn't try to fix it, I don't need sleep for my PC.
2. Sound with standard kexes
- AppleALC with the selection of standard layout-ids - did not help, there is no audio output
   - VoodooHDA with moving it to /Library/Extensions and disabling SIP - did not help, there is no audio output
   - To solve this problem, you need to create your own [layout for AppleALC according to the guide](https://github.com/5T33Z0/AppleALC-Guides ) or select pins for VoodooHDA using [PinConfigurator](https://github.com/benbaker76/PinConfigurator ) or ask for help on [VoodooHDA on applelife](https://applelife.ru/threads/delaem-zvuk-na-osnove-voodoohda.18413/)

## What works:

Everything else seems to be working.

I tried replacing the RX 580 with the RX 6600 and it works too, just add the `agdpmod=pikera` argument to the boot arguments

## Which macOS do I work on:

With the latest EFI folders...

I have installed and verified the launch of:
- macOS Ventura 13.7.5
- macOS Mojave 10.14.6

And they started without any problems.


## Identified features:

These features relate to the "EFI folder version" - Beta 0.1.

After moving to OpenCore 1.0.5 and Clover 5163, I didn't check if there were any nuances left from this list.

1. With a noticeable frequency, OpenCore 0.87 launches the menu (Picker) from the GUI for quite a long time, sometimes for about 15-20 seconds, and sometimes quickly for 2-5 seconds.
   - Probably these are the features of the Debug version
2. When running OpenCore 0.87 Debug with all debug quirks and kernel arguments enabled, the letters before the menu (Picker) appear are quite large.
   - But when using the release version and disabling debug quirks and download arguments, I hope this won't be a problem.
3. The cursor movement speed in the OpenCore 0.87 Debug menu is quite slow, or rather the cursor is lagging, but this is nothing
4. Sometimes, when starting macOS Monterey, a kernel panic appeared on the line `proc_pidpathinfo_internal : EACCESS returned by vnode_lookup for pid 241`
   - https://www.applelife.ru/threads/opencore-obsuzhdenie-i-ustanovka.2944066/page-806#post-1022916
5. When adding the SSDT PLUG (with dortania), processor power management works without problems at first glance, but if you run a multithreaded load (for example, in Cinebench R23), the average core frequency does not rise above 2.5 GHz. The problem is solved by using the PMDrvr kext, or by enabling the quirk `AppleXcpmForceBoost`
   - But when using Quirk's AppleXcpmForceBoost, the processor, according to first impressions, drops to low frequencies less often, and in the Intel Power Gadget, 25.5 GHz is indicated in the Core Req item
- https://www.applelife.ru/threads/machinist-x99k9-v2.2948848/page-30#post-1023013
6. In order for macOS Mojave to start, in addition to setting the value `-1` for the items `minDate` and `MinVersion`, you also need to set the value `Disabled` for the item `SecureBootModel`
   - Otherwise, there will be a stop on the line `oscb no suitable signature`
   - https://dortania.github.io/OpenCore-Install-Guide/troubleshooting/extended/kernel-issues.html#stuck-on-ocb-loadimage-failed-security-violation
7. In the BIOS/UEFI there is an item `MSR Lock Control` and changing the value to `Disable` (initially it is `Enable`), it allows you not to turn on the quirks `AppleCpuPmCfgLock` and `AppleXcpmCfgLock`
   - In the BIOS/UEFI, when selecting this item, it says on the side "Enable - MSR 3Ah, MSR 0E2h and CSR 80h will be locked. Power Good reset needed to remove lock bits"
8. macOS Monterey does not load without using quirk `AppleXcpmExtraMsrs`
9. ~~Faced the same problem as on the x79 platform. When starting Windows - it starts only 4 times if you run it after restarting from macOS~~
- https://github.com/acidanthera/bugtracker/issues/2184
   - https://applelife.ru/threads/opencore-obsuzhdenie-i-ustanovka.2944066/page-806#post-1023286
   - I hope this can be fixed using Clover
     - Tried it in Clover 5150 based on [this EFI](https://github.com/Andrej-Antipov/X99-K9-Machinist-Hackintosh/blob/main/Clover-5150-Ventura-X99K9-iEngeneer.zip) - the problem with Windows startup after macOS Monterey has been repeated
     - I checked, using Clover does not fix this problem.
   "IT'S SETTLED. The problem is due to the installed "Series C220" driver. If you don't install it (it doesn't matter from where, even from SDI, even from the Windows Update Center), then Windows seems to start normally. Read more about the experiments at the links below
     - https://applelife.ru/threads/clover.42089/page-1511#post-1023382
     - https://github.com/acidanthera/bugtracker/issues/2184#issuecomment-1358762964
     - https://github.com/acidanthera/bugtracker/issues/2184#issuecomment-1359074912
     - https://github.com/acidanthera/bugtracker/issues/2184#issuecomment-1359119630
     - https://www.insanelymac.com/forum/topic/355090-loading-windows-broken-after-reboot-from-macos-monterey
10. When creating a report in AIDA64 (latest version 6.85.6300 Extreme), the system freezes completely at the "Debug - PCI" stage, which is displayed in the lower-left corner of the window. Therefore, I couldn't make a report from AIDA64
- Naturally, before that, it hung up at the sensor scanning stage, but disabling the Status Bar -> HWMon Modules -> PCH / Bibxy item allowed me to move beyond the sensors.

## TODO

In a separate file [todo.md](./todo.md) there are interesting notes too

## Interesting pages

- https://www.tonymacx86.com/threads/the-perfect-customac-pro-x99-a-ii-i7-6950x-128gb-g-skill-tridentz-aorus-gtx-1080-ti-xtreme.211621/
- https://github.com/KGP/X99-System-SSDTs
- https://github.com/Andrej-Antipov/X99-K9-Machinist-Hackintosh
- https://www.youtube.com/watch?v=3p3SG4FXmZo
- https://github.com/gsantos022/efi-machinist-x99-rs9-xeon-e2673-v3-rx570
- https://github.com/luchina-gabriel/EFI-HUANANZHI-X99-QD4-2630L-RX5500XT