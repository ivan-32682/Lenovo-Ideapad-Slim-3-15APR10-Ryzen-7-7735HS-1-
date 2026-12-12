# Lenovo_Ideapad_Slim_3_15APR10_Ryzen_7_7735HS_680M
Коллекция EFI для установки MacOS Sequoia на Lenovo IdeaPad Slim 3

Что работает


| Component | Exact Model / Hardware ID | Driver / Kext Used | 
| ----- | ----- | ----- | 
| **Laptop / Board** | Lenovo IdeaPad Slim (`LENOVO 15ARP10) | OpenCore (`MacBookPro16,3` Work / `iMacPro1,1` Install) | 
| **macOS Version** | **macOS Sequoia 15.8** | — | 
| **CPU** | AMD Ryzen 7 7735HS (`Rembrandt-R`, 8C/16T) | AMD Vanilla patches + `ForgedInvariant.kext` + `AMDRyzenCPUPowerManagement.kext` | 
| **iGPU** | AMD Radeon 680M (`1002:1681`, `Rembrandt`) | `RembrandtGfx.kext` + `ATY,bin_image` VBIOS injection | 
| **Internal Display** | `LEN9156` 1920×1200 @ 60 Hz | `SSDT-PNLF.aml` + `BrightnessKeys.kext` | 
| **NVMe SSD** | WDC PC SN520) | `NVMeFix.kext` + `SetApfsTrimTimeout = -1` | 
| **Wi-Fi** | Realtek 8852CE Wi-Fi 6E PCIe (`10EC:C852`) | `AirPort_RTW89.kext` + `IOSkywalkFamily` + `IO80211FamilyLegacy` + `AMFIPass` | 
| **Bluetooth** | Realtek Bluetooth Adapter (`0BDA:5852`, USB) | `RealtekBluetoothFirmware.kext` + `BlueToolFixup.kext` | 
| **Ethernet** | Realtek PCIe GbE (`10EC:8168`) | `RealtekRTL8111.kext` | 
| **Audio Codec** | Realtek ALC257 (`10EC:0257`, controller `1022:15E3`) | `AppleALC.kext` (`alcid=11` / `layout-id = 0x0b`) | 
| **Touchpad** | ELAN I2C HID (`ELAN06FA` / `04F3:327E`, 119×73 mm, `AMDI0010`) | `VoodooI2C` + `VoodooI2CHID` + custom [VoodooInput.kext](https://www.google.com/search?q=https://github.com/PiyushAdy/MacVodooWithBetterDragSupport) | 
| **Keyboard** | Standard PS/2 Keyboard (`IDEA0100`) | `VoodooPS2Controller.kext` + `VoodooPS2Keyboard.kext` | 
| **Embedded Controller** | ACPI EC (`PNP0C09`) | `ECEnabler.kext` + `SMCBatteryManager.kext` | 
| **USB / USB4** | AMD USB 3.10 xHCI (`1022:161E`, `1022:15D6`, `1022:15D7`) + USB4 (`1022:162F`) | `USBToolBox.kext` + `UTBMap.kext` | 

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
