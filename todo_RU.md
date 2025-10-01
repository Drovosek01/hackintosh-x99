# Что можно доработать

Русский | [English](./todo.md)

Заметки на счет того, что можно доделать и в чем разобраться, чтобы довести работу системы до идеала.

Я вряд ли к этому вернусь, потому что я переезжаю на Intel Core i7-14700

## TODO:

1. Андервольтинг
   - Попробовать снизить ток процессора, чтобы увеличилась частота в рамках теплопакета
2. Разблокировка Turboboost
   - Разблокировать возможность достигать максимальной частоты при турбобусте на всех ядрах, а не только на 1 ядре
   - Наверное понадобится утилита S3TurboTool
     - https://xeon-e5450.ru/socket-2011-3/e5-2600-v3/dobavlyaem-anlok-v-bios-raz-i-navsegda-cherez-s3turbotool/
     - https://4pda.to/forum/index.php?showtopic=1015953
     - http://xeonlive.ru/instruktsii/unlock-turbo-boost-s-pomoshchyu-s3turbotool
     - https://github.com/Koshak1013/HuananzhiX99_BIOS_mods
     - https://www.youtube.com/watch?v=Oww5tTNDhsA
3. Попробовать биос Jingyue X99 Titanium D3 от "кошака"
   - При этом не забыть сделать свой дамп оригинального биоса
   - https://github.com/Koshak1013/HuananzhiX99_BIOS_mods/tree/master/Jingyue%20X99%20Titanium%20D3
4. Попробовать оживить сон на материнской плате
5. Изучить настройки биоса
   - По сравнению с моей платой на x79, на данной материнке довольно много настроек, хочется что-нибудь улучшить с их помощью
6. Увеличить частоту ОЗУ
   - В биосе можно выставить частоту ОЗУ 1867 МГц, но при запуске Windows 10 и macOS Monterey в них частота ОЗУ так и отображается на 1600 МГц. Наверное нужно в биосе в разделе настройки таймингов выбрать ручной режим и вручную их настроить
7. Настроить AppleALC
   - Тут аудио кодек ALC887 и в паре с кекстом AppleALC звук не заработал ни в каком виде, какие бы значения для кодека ALC887 я не задавал в аргументе `alcid=`
   - Вместе с VoodooHDA 3.01 удалось завести звук (работает порт как на задней, так и на передней панели), хотя с значением `0x285`, кекст не хотел появляться среди загруженных и пока полностью отключил SIP. Это удалось не с первого раза, в итоге в OpenCore Configurator для `csr-active-config` задал значение `FF0F0000` и перезагрузил со сбросом NVRAM
   - https://www.insanelymac.com/forum/topic/314406-voodoohda-302/?do=findComment&comment=2756841
   - Чтобы звук в паре с VoodooHDA заработал пришлось добавить SSDT-HDEF
8. ~~Победить странные тормоза в macOS Monterey~~
   - Иногда в macOS Monterey начинаются лаги в виде очень долгого запуска даже стандартных легких программ типа "Мониторинг системы"
   - Такая же ситуация была и на хакинтоше с x79 с этим же SSD и этой же системой
   - Переустановил начисто с macOS Monterey 12.6.1 на 12.6.2, надеюсь это поможет, но лаги непостоянные/непрогнозируемые, буду наблюдать
     - Вроде помогло
9. Выяснить почему в AmorphousMemoryMark скорость записи в ОЗУ в 2 раза меньше скорости чтения
10. Переехать на использование Clover
   - И потом сравнить результаты в бенчмарках при OpenCore и Clover
11. USB порты работают без USBInjectAll и XHCI-inject, только с SSDT-Reset-All
    - Сделать USBMap и посмотреть разницу
12. Попробовать оптимизировать DSDT разными патчами ACPI
13. Выяснить нужно ли включать VT-d и что значит появление AppleVTd в IOReg
14. Попробовать заменить кекст PMDrvr на патчи ядра
    - https://www.insanelymac.com/forum/topic/317747-haswell-e-powermanagement-yet-another-option/
    - https://www.insanelymac.com/forum/topic/341477-open-core-kernel-kext-patch-for-x99x299-motherboard/
15. Сравнить работу с CpuTscSync и с VoodooTscSync
    - В DSDT также есть лишние сокеты и ядра, как в случае с DSDT на хакинтоше на x79, но macOS Monterey запускалась без проблем. Наверное CpuTscSync как-то патчит DSDT и раз на x79 я его не использовал, пришлось вручную удалять лишние ядра и процессоры/"логические поток"
16. Проверить что изменится при применении команд из страниц WhateverGreen - [DRM Compatibility on macOS 11+](https://github.com/acidanthera/WhateverGreen/blob/master/Manual/FAQ.Chart.md)
    - `defaults write com.apple.AppleGVA gvaForceAMDKE -boolean yes` forces AMD DRM decoder for streaming services (like Apple TV and iTunes movie streaming)
    - `defaults write com.apple.AppleGVA gvaForceAMDAVCDecode -boolean yes` forces AMD AVC accelerated decoder
    - `defaults write com.apple.AppleGVA gvaForceAMDAVCEncode -boolean yes` forces AMD AVC accelerated encoder
    - `defaults write com.apple.AppleGVA gvaForceAMDHEVCDecode -boolean yes` forces AMD HEVC accelerated decoder
    - `defaults write com.apple.AppleGVA disableGVAEncryption -string YES` forces AMD HEVC accelerated decoder
    - `defaults write com.apple.coremedia hardwareVideoDecoder -string force` forces hardware accelerated video decoder (for any resolution)
    - `defaults write com.apple.coremedia hardwareVideoDecoder -string disable` disables hardware accelerated video decoder (in QuickTime / Apple TV)



## Проверить рандомные пробуждения в macOS Ventura

На форуме applelife пишут, что в macOS Ventura есть баг при котором хакинтоши у которых работает сон, могу рандомно просыпаться.

Пользователь Hardway написал - https://applelife.ru/threads/ustanovka-macos-ventura-13-na-intel-pc.2949014/page-251#post-1023475

Вроде бы нашлось решение рандомных пробуждений Вентуры. Проблема действительно имеет место быть и носит массовый характер.
https://www.tonymacx86.com/threads/investigation-ventura-random-wake-from-sleep-possible-solution.323359/
В итоге нужно отменить все запланированные пробуждения командой `sudo pmset sched cancelall`
А также установить специальный флаг на файл `AutoWake.plist`: `sudo chflags schg /Library/Preferences/SystemConfiguration/com.apple.AutoWake.plist`

Еще я нашел другие интересны посты на эту тему:
- https://applelife.ru/threads/ustanovka-macos-sonoma-14-na-intel-pc.2979103/page-53#post-1039138
- https://applelife.ru/threads/machinist-x99k9-v2.2948848/page-22#post-975555
- https://applelife.ru/posts/879583/

и в них говорится о патче кекста, отвечающего за RTC:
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

## Физическое TODO:

- Сделать коннектор с 4-пин на USB, чтобы запитать Bluetooth на комбомодуле, потому что на материнской плате только один 4-пин разъем и приходится выбирать - либо блютуз, либо USB 2.0 на передней панели