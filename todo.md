# What can be improved

[Русский](todo_RU.md) | English

Notes on what can be completed and what to figure out in order to bring the system to perfection.

I'm unlikely to go back to that, because I'm moving to Intel Core i7-14700.

## TODO:

1. Undervolting
- Try to reduce the processor current so that the frequency increases as part of the heat package
2. Unlocking Turboboost
   - Unlock the ability to reach the maximum frequency when turbocharging on all cores, not just 1 core
   - You will probably need the S3TurboTool utility
     - https://xeon-e5450.ru/socket-2011-3/e5-2600-v3/dobavlyaem-anlok-v-bios-raz-i-navsegda-cherez-s3turbotool/
     - https://4pda.to/forum/index.php?showtopic=1015953
     - http://xeonlive.ru/instruktsii/unlock-turbo-boost-s-pomoshchyu-s3turbotool
     - https://github.com/Koshak1013/HuananzhiX99_BIOS_mods
     - https://www.youtube.com/watch?v=Oww5tTNDhsA
3. Try the Jingyue X99 Titanium D3 bios from Koshak
- At the same time, do not forget to make your dump of the original bios
- https://github.com/Koshak1013/HuananzhiX99_BIOS_mods/tree/master/Jingyue%20X99%20Titanium%20D3
4. Try to revive sleep on the motherboard
5. Examine the bios settings
- Compared to my x79 board, there are quite a lot of settings on this motherboard, I want to improve something with their help
6. Increase the RAM frequency
   - In the bios, you can set the RAM frequency to 1867 MHz, but when you start Windows 10 and macOS Monterey, the RAM frequency is displayed at 1600 MHz. You probably need to select the manual mode in the timing settings section of the bios and manually adjust them.
7. Configure AppleALC
   - The ALC887 audio codec is here, and paired with the AppleALC kext, the sound did not work in any form, no matter what values for the ALC887 codec I set in the `alcid=` argument
   - Together with VoodooHDA 3.01, we managed to start a sound (the port on both the back and front panels is working), although with the value `0x285`, the kext did not want to appear among the downloaded ones and has completely disabled SIP so far. This was not the first time, as a result, I set the value to FF0F0000 in OpenCore Configurator for `csr-active-config` and rebooted with NVRAM reset.
   - https://www.insanelymac.com/forum/topic/314406-voodoohda-302/?do=findComment&comment=2756841
   - In order for the sound paired with VoodooHDA to work, we had to add SSDT-HDEF
8. ~~To overcome strange brakes in macOS Monterey~~
- Sometimes lags start in macOS Monterey in the form of a very long launch of even standard light programs like "System Monitoring"
   - The same situation was on the x79 hackintosh with the same SSD and the same system
   - Reinstalled completely from macOS Monterey 12.6.1 to 12.6.2, I hope this helps, but the lags are unstable/unpredictable, I will be watching
     - It seemed to help
9. Find out why in AmorphousMemoryMark the write speed in RAM is 2 times less than the read speed
10. Switch to using Clover
   - And then compare the results in benchmarks for OpenCore and Clover
11. USB ports work without USBInjectAll and XHCI-inject, only with SSDT-Reset-All
    - Make a USBMap and see the difference
12. Try to optimize DSDT with different ACPI patches
13. Find out if VT-d needs to be enabled and what the appearance of AppleVTd in IOReg means.
14. Try to replace the PMDrvr kext with kernel patches
    - https://www.insanelymac.com/forum/topic/317747-haswell-e-powermanagement-yet-another-option/
    - https://www.insanelymac.com/forum/topic/341477-open-core-kernel-kext-patch-for-x99x299-motherboard/
15. Compare the work with CpuTscSync and with VoodooTscSync
- DSDT also has extra sockets and cores, as in the case of DSDT on hackintosh on x79, but macOS Monterey started without problems. CpuTscSync probably patches DSDT somehow, and since I didn't use it on x79, I had to manually remove the extra cores and processors/"logical threads"
16. Check what changes when using commands from the WhateverGreen pages - [DRM Compatibility on macOS 11+](https://github.com/acidanthera/WhateverGreen/blob/master/Manual/FAQ.Chart.md )
- `defaults write com.apple.AppleGVA gvaForceAMDKE -boolean yes` forces AMD DRM decoder for streaming services (like Apple TV and iTunes movie streaming)
    - `defaults write com.apple.AppleGVA gvaForceAMDAVCDecode -boolean yes` forces AMD AVC accelerated decoder
    - `defaults write com.apple.AppleGVA gvaForceAMDAVCEncode -boolean yes` forces AMD AVC accelerated encoder
    - `defaults write com.apple.AppleGVA gvaForceAMDHEVCDecode -boolean yes` forces AMD HEVC accelerated decoder
    - `defaults write com.apple.AppleGVA disableGVAEncryption -string YES` forces AMD HEVC accelerated decoder
    - `defaults write com.apple.coremedia hardwareVideoDecoder -string force` forces hardware accelerated video decoder (for any resolution)
    - `defaults write com.apple.coremedia hardwareVideoDecoder -string disable` disables hardware accelerated video decoder (in QuickTime / Apple TV)



## Check out random awakenings in macOS Ventura

They write on the applelife forum that macOS Ventura has a bug where hackintoshes that have sleep can randomly wake up.

A Hardway user wrote - https://applelife.ru/threads/ustanovka-macos-ventura-13-na-intel-pc.2949014/page-251#post-1023475

There seems to be a solution to Ventura's random awakenings. The problem does exist and is widespread.
https://www.tonymacx86.com/threads/investigation-ventura-random-wake-from-sleep-possible-solution.323359/
As a result, you need to cancel all scheduled awakenings with the command `sudo pmset sched cancelall`
And also set a special flag on the file `AutoWake.plist`: `sudo chflags schg /Library/Preferences/SystemConfiguration/com.apple.AutoWake.plist`

I also found other interesting posts on this topic:
- https://applelife.ru/threads/ustanovka-macos-sonoma-14-na-intel-pc.2979103/page-53#post-1039138
- https://applelife.ru/threads/machinist-x99k9-v2.2948848/page-22#post-975555
- https://applelife.ru/posts/879583/

and they talk about the kext patch responsible for the RTC.:
```
<dict>
    <key>Comment</key>
    <string>Disable RTC wake sheduler</string>
    <key>Disabled</key>
    <false/>
    <key>Find</key>
    <data>
    AA==
    </data>
    <key>MaskFind</key>
    <data>
    AA==
    </data>
    <key>Name</key>
    <string>com.apple.driver.AppleRTC</string>
    <key>Procedure</key>
    <string>ZN8AppleRTC18setupDateTimeAlarmEPK11RTCDateTime</string>
    <key>RangeFind</key>
    <integer>2</integer>
    <key>Replace</key>
    <data>
    ww==
    </data>
</dict>
```

## Physical TODO:

- Make a 4-pin connector to USB to power Bluetooth on the combo module, because there is only one 4-pin connector on the motherboard and you have to choose either Bluetooth or USB 2.0 on the front panel