# Lenovo_Ideapad_Slim_3_15APR10_Ryzen_7_7735HS_680M
Коллекция EFI для установки MacOS Sequoia на Lenovo IdeaPad Slim 3

Что работает


| Component | Exact Model / Hardware ID | Status | 
| ----- | ----- | ----- | 
| **Laptop / Board** | Lenovo IdeaPad Slim (`LENOVO 15ARP10) | OpenCore (`MacBookPro16,3` Work / `iMacPro1,1` Install) | 
| **macOS Version** | **macOS Sequoia 15.8** | — | 
| **CPU** | AMD Ryzen 7 7735HS (`Rembrandt-R`, 8C/16T) | **Working** | 
| **iGPU** | AMD Radeon 680M (`1002:1681`, `Rembrandt`) | **Working** | 
| **Internal Display** | `LEN9156` 1920×1200 @ 60 Hz | **Working** | 
| **NVMe SSD** | WDC PC SN520 | **Working** | 
| **Wi-Fi** | Realtek 8852CE Wi-Fi 6E PCIe (`10EC:C852`) | **Working** | 
| **Bluetooth** | Realtek Bluetooth Adapter (`0BDA:5852`, USB) | **Working** | 
| **Ethernet** | Realtek PCIe GbE (`10EC:8168`) | **Working** | 
| **Audio Codec** | Realtek ALC257 (`10EC:0257`, controller `1022:15E3`) | **Working** | 
| **Touchpad** | ELAN I2C HID (`ELAN06FA` / `04F3:327E`, 119×73 mm, `AMDI0010`) | **Working** | 
| **Keyboard** | Standard PS/2 Keyboard (`IDEA0100`) | **Working** | 
| **Embedded Controller** | ACPI EC (`PNP0C09`) | **Working | 
| **USB** | AMD USB 3.10 xHCI (`1022:161E`, `1022:15D6`, `1022:15D7`)| **Working** | 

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
