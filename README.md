# Lenovo_Ideapad_Slim_3_15APR10_Ryzen_7_7735HS_680M
Коллекция EFI для установки MacOS Sequoia на Lenovo IdeaPad Slim 3

EFI Install
---
1. Предназначен для установки и первого запуска. 

2. В установщике подготовить диск к установке системы через Дисковую утилиту.
3. Открыть терминал:

  * узнаём название тома с  нсталятором


```
 ls /Volumes/

```    
   
   * Запускаем инсталятор

```
  "/Volumes/РеальноеИмяТома/Install macOS Sequoia.app/Contents/MacOS/InstallAssistant"

```
4. Дожидаемся конца установки и перезагрузки.

Не забываем указать свои данные SMBios для MacBookPro16,3
---
Work EFI
---

Предназначен для повседневного использования.

После установки для запуска аппаратного ускорения необходимо собрать скрипт для установки фреймбуффера согласно инструкции проекта Radeonized

https://github.com/FranciumOS-org/Radeonized

Проект является форком https://github.com/PiyushAdy/Thinkbook_G7_7735HS_680M_Hackintosh
