# Zigbee координатор стик V5 на чипе EFR32 от [DIY&Zi](https://t.me/Novgorod_DIYZi)

![stick V5](https://github.com/DIYZi/EFR32MG21_SC_V5/blob/main/images/V5_wiki.jpg)

> [!NOTE]
> Это устройство DIY разработка стика на базе чипа EFR32MG21 и не является стиком Home Assistant SkyConnect или его копией, но на 100% совместим!  
> Данный стик полностью совместим с Zigbee Home Automation(ZHA) в Home Assistant.  


Для приобретения оригинального стика SkyConnect от Home Assistant пройдите по [ссылке](https://www.home-assistant.io/connectzbt1) или на [Aliexpress](https://aliexpress.ru/wholesale?SearchText=SkyConnect).

## Давайте познакомимся сначала с оригиналом стика SkyConnect.

<img src="https://github.com/DIYZi/EFR32MG21_SC_V5/blob/main/images/SKY.jpg"/>
<br>

Мы видим компактный стик, в пластиковом заводском корпусе, который является частью USB разьема, встроенная на плате антенна, и если бы не цена то очень хороший вариант. При производстве подобного в миллионных тиражах логично предположить, что цена его должна составлять не более 10-15$, я делаю такой вывод из себестоимости своего релиза (но даже подделки на Али продаются по цене в 50-70$).

Именно это и толкнуло энтузиастов DIY на создание альтернативы SkyConnect и родился первый релиз стика V5 от [Фаронова Александра](https://t.me/AFaron0v) c подробным пошаговым описанием в статье ["Home Assistant SkyConnect"](https://modkam.ru/2024/01/31/delaem-svoj-personalnyj-home-assistant-skyconnect/).
В итоге Александром был практически повторен оригинал. Тоже в компактном 3D напечатанном корпусе и на базе модуля zigbee E104-BT11 с встроенной антенной.

<div align="center">
<img src="https://github.com/DIYZi/EFR32MG21_SC_V5/blob/main/images/V5_SCF.jpg"/>
<br><br>
</div>

[![SkyConnect](https://img.shields.io/badge/YouTube-4A4A4A?logo=YouTube&logoColor=FF0000&labelColor=white&color=4A4A4A)](https://www.youtube.com/watch?v=x2_BsXx4qHc&t)  <sup>**- видео о именно этом релизе SkyConnect и подключении его к Home Assistant**</sup>

Почти сразу появился еще один релиз от другого известного разработчика [Горбунова Дениса](https://t.me/deaxx) он также опубликовал свой проект на [Github](https://github.com/deaxx/SC_v1.0). Основное отличие, это наличие полноценного USB-A разъёма и плата спроектирована под заводской качественный корпус. Плата сделана тоже на базе модуля zigbee E104-BT11.

<div align="center">
<img src="https://github.com/DIYZi/EFR32MG21_SC_V5/blob/main/images/V5_deaxx.jpg"/>
<br>
</div>

## Почему же я сделал свой релиз стика V5:

Хотелки которые я воплотил в своем V5
* внешняя антенна с разъёмом SMA
* стандартный заводской корпус
* разъем подключения type-C 

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/EFR32MG21_SC_V5/tree/main/files) <sup>**- Gerber/BOM/схема для всех кто желает самостоятельно изготовить этот стик**</sup>

<div align="center">
<img src="https://github.com/DIYZi/EFR32MG21_SC_V5/blob/main/images/V5_PCB.jpg"/>
<br>
<img src="https://github.com/DIYZi/EFR32MG21_SC_V5/blob/main/images/V5_PCB1.jpg"/>
<br><br>
</div>

Стиков V5 мною было собрано достаточно большое количество, все возможные ошибки я постарался исправить и потратил на тестирование не один месяц. Но если вдруг Вы обнаружите какую то ошибку в проекте которую я проглядел, очень прошу Вас сообщить о ней [***мне***](https://t.me/Novgorod_DIYZi) и я внесу эти исправления.

<div align="center">
<img src="https://github.com/DIYZi/EFR32MG21_SC_V5/blob/main/images/V5_ALL1.jpg"/>
<br>
<img src="https://github.com/DIYZi/EFR32MG21_SC_V5/blob/main/images/V5_ALL2.jpg"/>
<br>
</div>

сомневаюсь, что кроме меня, найдется еще хоть один человек у кого в Home Assistant для теста было запущено сразу 21 стик SkyConnect

## В чем преимущества использования SkyConnect в Home Assistant

1. стик автоматически определяется и обновляется средствами Нome Аssistant, прошивка всегда поддерживается в актуальном состоянии.
2. доступна возможность смены протокола на [OpenThread Border Router](https://support.nabucasa.com/hc/en-us/articles/26124710072861-Enabling-Thread-support) и обратно на Zigbee в пару кликов, с сохранением работоспособности предыдущей конфигурации сети.

<div align="center">
<img src="https://github.com/DIYZi/EFR32MG21_SC_V5/blob/main/images/V5_HA.gif"/>
<br>
</div>

## Установка стика и настройка

Стик V5 подключается через любой USB data кабель длинной не менее 30 см. в порт USB2.0 вашего ПК на котором установлено ПО Вашего умного дома типа *Home Assistant [ZHA](https://www.home-assistant.io/integrations/zha/), [Zigbee2mqtt](https://www.zigbee2mqtt.io/guide/adapters/emberznet.html), [HOMEd](https://wiki.homed.dev/page/HOMEd) или аналогичные.*

Детально подробности работы SkyConnect описаны в [поддержке у Nabu Casa](https://support.nabucasa.com/hc/en-us/categories/24734620813469-Home-Assistant-Connect-ZBT-1).

> [!NOTE]
> Питается стик от usb порта *DC 5v USB-A* (потребление не более 300мА)

Для построения стабильной Zigbee сети рекомендую прочитать мою статью на [Github](https://github.com/DIYZi/Zigbee-network-instability/wiki).

Firmware в стике обновляется встроенными средствами Home Assistant, и не требуют отключения его от системы и стороннего софта!

<div align="center">
<img src="https://github.com/DIYZi/EFR32MG21_SC_V5/blob/main/images/V5_OTA.jpg"/>
<br><br>
</div>

В случае когда стик используется не в Home Assistant, принудительно обновить firmware можно на сайте [Connect ZBT-1 Firmware updates](https://home-assistant-skyconnect.netlify.app/firmware-update/).

> [!NOTE]
> не забудьте установить драйвер для usb порта [*CP210x USB to UART*](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)

<div align="center">
<img src="https://github.com/DIYZi/EFR32MG21_SC_V5/blob/main/images/V5_FLASH1.jpg"/>
<br>
<img src="https://github.com/DIYZi/EFR32MG21_SC_V5/blob/main/images/V5_FLASH2.gif"/>
<br>
</div>

## Видео гайд про это устройство, а также вся техническая документация

[![stickV5](https://img.shields.io/badge/YouTube-4A4A4A?logo=YouTube&logoColor=FF0000&labelColor=white&color=4A4A4A)](https://www.youtube.com/watch?v=sv2Clo8HdNs&t)  <sup>**- подробное видео о моем устройстве от популярного блогера Павла**</sup>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/EFR32MG21_SC_V5/tree/main/files) <sup>**- Gerber/BOM/Schematic для всех кто желает самостоятельно изготовить этот устройство**</sup>

[![EasyEDA](https://img.shields.io/badge/EasyEDA-white?logo=EasyEDA&logoColor=white&labelColor=1765F6)](https://oshwlab.com/novgorod73/v5-stick-skyconnect) <sup>**- Full open source project on EasyEDA**</sup>

## Где можно обсудить и купить Zigbee DIY устройства

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить любые DIY Zigbee устройства**</sup>

[**Вернутся в начало**](https://github.com/DIYZi/EFR32MG21_SC_V5/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!
