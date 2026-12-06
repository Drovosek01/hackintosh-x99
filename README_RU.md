# Хакинтош на x99 с процессором Haswell-EP

---

Я записал видео-гайды по установке, настройке и "осознанию" хакинтоша как x99 так и других платформ - https://www.youtube.com/playlist?list=PLRtO9enVjtINFUYl7YPQMhmYMxRZ83QUU

У меня уже давно нет компьютера на платформе x99 поэтому я не могу обновлять и тестировать хакинтош и macOS на этой платформе.

Впоследствии я переехал на платформу Z690 на LGA 1700 и установил [хакинтош на ПК с Intel i7-14700](https://github.com/Drovosek01/hackintosh-lga1700-raptor-lake-i7-14700-msi-z690-tomahawk)

---

Русский | [English](./README.md)

Папки EFI c загрузчиками OpenCore и Clover для платформы x99 (для моего компьютера)

Я записал видео-гайды по установке, настройке и "осознанию" хакинтоша как x99 так и других платформ - https://www.youtube.com/playlist?list=PLRtO9enVjtINFUYl7YPQMhmYMxRZ83QUU

## Железо:

- Процессор: Intel Xeon E5-2666 v3 (Haswell-EP)
- Видеокарта: Sapphire RX580 Nitro+ 4Gb | RX 6600
- ОЗУ: 64GB (16 x 4) 1600 MHz Samsung ECC Reg
- Материнская плата: Jingyue X99 Titanium D3
  - Чипсет: Intel Lynx Point B85
  - Сетевая карта: Realtek RL8168/8111 Ethernet
  - Аудио чип: ALC887
- Wifi + Bluetooth: Broadcom BCM4331 (BCM94331) 802.11n
- Накопители:
  - WD Black SN730 1TB - SSD NVMe
  - 2 Western Digital HDD
- Блок питания: Aerocool VX Plus 500
- Мониторы:
  - EnVision LCD2361 (1920x1080) - по DVI-D
  - HP Z23n (1920x1080) - по DisplayPort

## Что НЕ работает:

1. Сон, но это стандартно у китайских материнских плат x99.
   - Я и не пытался это исправить, для моего ПК сон не нужен
2. Звук со стандартными кекстами
   - AppleALC с подбором стандартных layout-id - не помог, вывода аудио нет
   - VoodooHDA с перемещением его в /Library/Extensions и отключением SIP - не помог, вывода аудио нет
   - Чтобы решить эту проблему нужно создать собственный [layout для AppleALC по гайду](https://github.com/5T33Z0/AppleALC-Guides) или подобрать пины для VoodooHDA с помощью [PinConfigurator](https://github.com/benbaker76/PinConfigurator) или попросить помощи по [VoodooHDA на applelife](https://applelife.ru/threads/delaem-zvuk-na-osnove-voodoohda.18413/)

## Что работает:

Вроде бы, все остальное работает

Я пробовал заменить RX 580 на RX 6600 и она тоже работает, достаточно в аргументы загрузки добавить аргумент `agdpmod=pikera`

## Какие macOS работаю:

С последними папками EFI...

Я установил и проверил запуск:
- macOS Ventura 13.7.5
- macOS Mojave 10.14.6

И они запустились без проблем


## Выявленные особенности:

Эти особенности относятся к "версии папки EFI" - Beta 0.1.

После переезда на OpenCore 1.0.5 и Clover 5163 я не проверял остались ли нюансы из этого списка.

1. С заметной частотой OpenCore 0.87 запускает меню (Picker) с GUI довольно долго, иногда примерно секунд 15-20, а иногда быстро 2-5 секунд.
   - Наверное это особенности Debug версии
2. При запуске OpenCore 0.87 Debug с включенными всеми дебаг квирками и аргументами ядра, буквы перед появлением меню (Picker) довольно большие
   - Но при использовании релиз версии и отключением дебаг квирков и аргументов загрузки, надеюсь, это не будет проблемой
3. Скорость перемещения курсора в меню OpenCore 0.87 Debug довольно медленная, точнее курсор лагает, но это пустяк
4. Иногда при запуске macOS Monterey появлялась паника ядра на строке `proc_pidpathinfo_internal : EACCESS returned by vnode_lookup for pid 241`
   - https://www.applelife.ru/threads/opencore-obsuzhdenie-i-ustanovka.2944066/page-806#post-1022916
5. При добавлении SSDT-PLUG (с dortania), управление питанием процессора работает без проблем на первый взгляд, но если запускать многопоточную нагрузку (например в Cinebench R23), то средняя частота ядра не поднимается выше 2,5 ГГц. Проблема решается использованием кекста PMDrvr, либо включением квирка `AppleXcpmForceBoost`
   - Но при использовании квирка `AppleXcpmForceBoost` процессор, по первым ощущениям, реже опускается к низким частотам и в Intel Power Gadget в пункте Core Req указывается 25,5 ГГц
   - https://www.applelife.ru/threads/machinist-x99k9-v2.2948848/page-30#post-1023013
6. Для того, чтобы запустилась macOS Mojave помимо задания значения `-1` для пунктов `MinDate` и `MinVersion` нужно еще выставить значение `Disabled` для пункта `SecureBootModel`
   - Иначе будет остановка на строке `oscb no suitable signature`
   - https://dortania.github.io/OpenCore-Install-Guide/troubleshooting/extended/kernel-issues.html#stuck-on-ocb-loadimage-failed-security-violation
7. В BIOS/UEFI есть пункт `MSR Lock Control` и изменение значения на `Disable` (изначально стоит `Enable`), позволяет не включать квирки `AppleCpuPmCfgLock` и `AppleXcpmCfgLock`
   - В BIOS/UEFI при выделении этого пункта сбоку написано "Enable - MSR 3Ah, MSR 0E2h and CSR 80h will locked. Power Good reset needed to remove lock bits"
8. Без использования квирка `AppleXcpmExtraMsrs` macoS Monterey не грузится
9. ~~Столкнулся с той же проблемой, что и на платформе x79. При запуске Windows - она запускается только с 4 раза если запускать ее после перезапуска из macOS~~
   - https://github.com/acidanthera/bugtracker/issues/2184
   - https://applelife.ru/threads/opencore-obsuzhdenie-i-ustanovka.2944066/page-806#post-1023286
   - Надеюсь это можно исправить использованием Clover
     - Попробовал в Clover 5150 на основе [этого EFI](https://github.com/Andrej-Antipov/X99-K9-Machinist-Hackintosh/blob/main/Clover-5150-Ventura-X99K9-iEngeneer.zip) - проблема с запуском Windows после macOS Monterey повторилась
     - Проверил, использование Clover не исправляет эту проблему
   - РЕШЕНО. Проблема из-за установленного драйвера "Series C220". Если его не устанавливать (без разницы откуда, хоть из SDI, хоть из центра обновлений Windows), то, вроде бы, Windows запускается нормально. Подробнее об экспериментах по ссылкам ниже
     - https://applelife.ru/threads/clover.42089/page-1511#post-1023382
     - https://github.com/acidanthera/bugtracker/issues/2184#issuecomment-1358762964
     - https://github.com/acidanthera/bugtracker/issues/2184#issuecomment-1359074912
     - https://github.com/acidanthera/bugtracker/issues/2184#issuecomment-1359119630
     - https://www.insanelymac.com/forum/topic/355090-loading-windows-broken-after-reboot-from-macos-monterey
10. При создании отчета в AIDA64 (последняя версия 6.85.6300 Extreme) система полностью зависает на этапе "Debug - PCI", который отображается в левом нижнем углу окна. Поэтому отчет из AIDA64 сделать мне не получилось
    - Естественно перед этим она зависала на этапе сканирования датчиков, но отключение пункта Строка состояния -> HWMon Modules -> PCH / Bibxy, позволила продвинуться дальше датчиков

## TODO

В отдельном файле [todo.md](./todo_RU.md) тоже есть интересные заметки

## Интересные страницы

- https://www.tonymacx86.com/threads/the-perfect-customac-pro-x99-a-ii-i7-6950x-128gb-g-skill-tridentz-aorus-gtx-1080-ti-xtreme.211621/
- https://github.com/KGP/X99-System-SSDTs
- https://github.com/Andrej-Antipov/X99-K9-Machinist-Hackintosh
- https://www.youtube.com/watch?v=3p3SG4FXmZo
- https://github.com/gsantos022/efi-machinist-x99-rs9-xeon-e2673-v3-rx570
- https://github.com/luchina-gabriel/EFI-HUANANZHI-X99-QD4-2630L-RX5500XT