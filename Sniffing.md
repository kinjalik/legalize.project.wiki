# Sniffing Guide
**Общий дисклеймер:** все делается по данной [инструкции](https://www.zigbee2mqtt.io/how_tos/how_to_sniff_zigbee_traffic.html), **ШАГ ЗА ШАГОМ**, для каждой ОС. Ниже приведена инструкция для Windows, соответствующие файлы сохранены в ветке `resurces`.

## Подготовка системы
### Windows
1. Установить **прошивальщик** из файла `SmartRF Flash Programmer.exe`
2. Установить **драйвер для программатора**  `CC Debugger Driver Windows/Setup_SmartRF_Drivers-1.2.0.exe`
3. Скачать портабельный **сниффер** -- папку `ZBOSS Sniffer Windows`

## Прошивка CC2531
1. Подключите все необходимое
    1. Программатор к компьютер
    2. Программатор к свистку
    3. Свисток в компьютер
2. Если на программаторе горит красная лампочка -- нажмите на кнопку *Reset*
3. Откройте SmartRF Flash Programmer
4. Выберите следующие параметры
    - Interface: *fast*
    - Flash Image: файл `CC2531 Firmware/sniffer.hex`
    - Location: *primary*
    - Retain IEEE address when reprogramming the chip: *галочка снята*
    - Actions: *Erase, program and verify*
    - Write protect: *пустота*
    - Block debug commands: *галочка не стоит*
5. Нажмите **Perfom actions**
6. ???
7. PROFIT

## Сниффинг
### Windows
1. Запускаем файл `ZBOSS Sniffer Windows/gui/zboss_sniffer.exe`
2. Нажимаем `start`
3. Запускается **Wireshark**
4. Добавляем следующие ключи в Wireshark
    - **default global trust center link key**: `5A:69:67:42:65:65:41:6C:6C:69:61:6E:63:65:30:39`
    - **light link master key**: `9F:55:95:F1:02:57:C8:A4:69:CB:F4:2B:C9:3F:EE:31`
    - **light link commissioning key**: `81:42:86:86:5D:C1:C8:B2:C8:CB:C5:2E:5D:65:D1:B8`
5. Находим *transport key*
6. ???
7. PROFIT!