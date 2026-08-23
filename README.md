## AIC8800 Windows Drivers for WiFi 6 USB/PCIe Adapters

**Correct Drivers for Cheap WiFi 6 USB & PCIe Adapters from AliExpress, Amazon, Temu & Other No-Name Sellers**
- Latest AIC8800 WiFi 6 drivers for generic adapters – Pulled from various brands that actually work
- WiFi 6 USB adapter drivers for Windows 11, 10 & 7
- Drivers for AX1800 / AX900 / AX600 / AX300 / AX286 USB WiFi 6 dongles
- Drivers for AX1800 / AX900 PCIe WiFi 6 cards

#### Table of Contents

1. [AIC8800 Family Windows Compatibility Overview](#aic8800-family-windows-compatibility-overview)
2. [Driver Release Notes](#driver-release-notes)
3. [Extracting INF Drivers from Installers](#extracting-inf-drivers-from-installers)
4. [Driver Download](#driver-download)
    - [AX1800 USB WiFi Drivers](#ax1800-usb-wifi-drivers)
    - [AX900 USB WiFi Drivers](#ax900-usb-wifi-drivers)
    - [AX600 USB WiFi Drivers](#ax600-usb-wifi-drivers)
    - [AX286 AX300 USB WiFi Drivers](#ax286-ax300-usb-wifi-drivers)
    - [AX900 PCIe WiFi Drivers](#ax900-pcie-wifi-drivers)
    - [AX1800 PCIe WiFi Drivers](#ax1800-pcie-wifi-drivers)
5. [Supported Devices](#supported-devices)
    - [AX900 USB Driver 2026-02-02 — 14.46.40.664](#ax900-usb-driver-2026-02-02--144640664)
    - [AX900 USB Driver 2025-08-06 — 14.46.40.644](#ax900-usb-driver-2025-08-06--144640644)
    - [AX286 AX300 USB Driver 2025-07-31 — 20.55.41.146](#ax286-ax300-usb-driver-2025-07-31--205541146)
    - [AX900 PCIe Driver 2025-12-09 — 16.0.9.396](#ax900-pcie-driver-2025-12-09--1609396)
    - [AX900 PCIe Driver 2025-02-08 — 17.52.48.402](#ax900-pcie-driver-2025-02-08--175248402)
    - [AX1800 PCIe Driver 2026-01-09 — 17.16.59.388](#ax1800-pcie-driver-2026-01-09--171659388)

## AIC8800 Family Windows Compatibility Overview

*(Legend: ✅ Full Support | ❌ Not Supported | ⚠️ Limited / Partial Support / Driver-dependent / Unknown)*
| Form Factor | Speed Rating     | WPA3 Support  | Chipset(s)                   | Win11 & Win10 WiFi BT* | Win7 WiFi  | Win7 BT     |
|-------------|------------------|:-------------:|:-----------------------------|:--------------------------:|:----------:|:-----------:|
| **USB**     | AX286 / AX300    | ❌           | AIC8800FC <br> AIC8800DC     | ✅                         | ✅         | ❌          |
| **USB**     | AX600            | ❌           | AIC8800M40 <br> AIC8800M40B | ✅                         | ✅         | ❌          |
| **USB**     | AX900            | ❌           | AIC8800D80 <br> AIC8800M80   | ✅                         | ✅         | ❌          |
| **USB**     | AX1800           | ✅           | AIC8800D80X2 <br> AIC8800M80X2U | ✅                         | ❌         | ❌          |
| **PCIe**    | AX900            | ⚠️           | AIC8800D80P <br> AIC8800M80P | ✅                         | ⚠️         | ⚠️          |
| **PCIe**    | AX1800           | ✅           | AIC8800D80X2P                | ✅                         | ❌         | ❌          |

\* Bluetooth capability depends on the chipset.

<br>

## Driver Release Notes

| **Applicable to:** *Single-band Devices* | **Applicable to:** *Dual-band Devices*  |
|:-----------------------------------|:-----------------------------------|
| **Date:** 2024-10-09              | **Date:** 2024-11-09               |
| **Source:** Ugreen                | **Source:** Enmane                |
| [Release Notes (Chinese)](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/docs/release_note.txt) | [Release Notes (Chinese)](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/docs/release_note2.txt)  |
| [Release Notes (English, Translated by GPT-4o mini)](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/docs/release_note.translated.txt) | [Release Notes (English, Translated by Grok 4.1)](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/docs/release_note2.translated.txt) |
<br>

## Extracting INF Drivers from Installers

Many **AIC8800** driver installers are packaged with **Inno Setup**. You can extract the **.inf driver files** without running the full installer by using **innoextract**.

**Quick Steps:**
1. Download the latest **innoextract** from [https://github.com/dscharrer/innoextract/releases](https://github.com/dscharrer/innoextract/releases).
2. Place `innoextract.exe` in the same folder as your driver installer `.exe` file.
3. Drag and drop the installer onto `innoextract.exe`.
4. Look in the extracted `app` folder for the `.inf` driver files.

**YouTube Tutorial**:  
[How to Extract most Setup EXE Files without having to install! [INNOEXTRACT TUTORIAL]](https://www.youtube.com/watch?v=deizeKvEDxw)

<br>

## Driver Download
* The driver date and version values displayed in the tables are based on Windows 10/11 x64 driver.

### AX1800 USB WiFi Drivers

| Dual-band Devices &nbsp; &nbsp; &nbsp;                      | Driver Date | Driver Version | Number of <br> Supported <br> Devices |  Official Link                                                                                                        | Mirror Link                      |
|-------------------------------------------------------------|-------------|----------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------|----------------------------------|
| <br> Comfast CF-735BF      <br> &nbsp;                      | 2025-07-18  | 19.36.38.3     | 32                                    | [Download Page](https://www.comfast.com.cn/index.php?m=content&c=index&a=show&catid=30&id=932)                                                             | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/20260609024146808.rar)   |
<br>

### AX900 USB WiFi Drivers

| Dual-band Devices &nbsp; &nbsp; &nbsp;                      | Driver Date | Driver Version | Number of <br> Supported <br> Devices |  Official Link                                                                                                        | Mirror Link                      |
|-------------------------------------------------------------|-------------|----------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------|----------------------------------|
| <br> BrosTrend WB2P      <br> &nbsp;                        | 2026-04-28  | 14.46.40.668   | 44 🏬[^2]                            | [Download](https://cdn.shopify.com/s/files/1/0270/1023/6487/files/Latest_Driver_AX900_USB_WiFi_6_and_Bluetooth_Adapter.exe)               | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/Latest_Driver_AX900_USB_WiFi_6_and_Bluetooth_Adapter.exe)   |
| <br> Tenda U11 <br> Tenda U11 Pro      <br> &nbsp;          | 2026-02-02  | 14.46.40.664   | 44                                    | [Download Page](https://www.tenda.com.cn/material/show/787881267925061?proPath=U11Pro)                                                                 | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/Setup_U11ProV1.0_V1.0.0.24.zip)   |
| <br> LB-Link BL-AX90BT   <br> &nbsp;                        | 2025-12-27  | 14.53.59.778   | 2                                     | [Download Page](https://b-link.net.cn/downloads_16.html)                                                                                               | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/BL-AX90BT_windows_driver(2512).zip)   |
| <br> Comfast CF-943F V2 <br> &nbsp;                         | 2025-08-06  | 14.46.40.644   | 31                                    | [Download Page](https://www.comfast.com.cn/index.php?m=content&c=index&a=show&catid=30&id=933)                                                          | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/20260609024422398.rar)   |
| <br> Cudy WU900 1.0     <br> &nbsp;                         | 2025-08-06  | 14.46.40.644   | 31                                    | [Download](https://www.cudy.com/cdn/shop/files/Driver_for_WU900_1.0_windows_7_10_11.zip)                                                               | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/Driver_for_WU900_1.0_windows_7_10_11.zip)   |
| <br> TP-Link TL-XDN7000 <br> TP-Link TL-XDN7000H <br> &nbsp;| 2025-08-05  | 14.46.40.658   | 1                                    | [Download Page](https://resource.tp-link.com.cn/pc/docCenter/showDoc?id=1766645405078389)                                                               | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/TL-XDN7000H免驱版%20V1.1驱动程序20251125.zip)   |
| <br> Prolink DH-5106U   <br> &nbsp;                         | 2025-06-27  | 6.40.60.213    | 39                                    | [Download](https://cdn.shopify.com/s/files/1/0569/4357/5113/files/Setup_DH-5106U-PLK01_V1.0.6.4.zip?v=1769048974)                                      | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/Setup_DH-5106U-PLK01_V1.0.6.4.zip)   |
| <br> Comfast CF-943AX V2 <br> &nbsp;                        | 2025-06-26  | 14.46.40.660   | 31                                    | [Download Page](https://www.comfast.com.cn/index.php?m=content&c=index&a=show&catid=30&id=905)                                                          | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/20260518025309671.rar)   |
| <br> BrosTrend AX7P     <br> &nbsp;                         | 2025-02-18  | 6.40.60.208    | 33                                    | [Download](https://cdn.shopify.com/s/files/1/0270/1023/6487/files/Latest_Driver_for_Windows_11_10_7_-_AX7P.exe?v=1743142938)                            | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/Latest_Driver_for_Windows_11_10_7_-_AX7P.exe)   |
| <br> Fenvi AX900+BT5.4  <br> &nbsp;                         | 2024-11-13  | 6.40.60.312    | 31                                    | [Download](https://download.fenvi.com/support/USB/AX900BT54(AIC8800).zip)                                                                              | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/AX900BT54(AIC8800).zip)   |
| <br> Enmane EM-AX900S   <br> Enmane EM-AX900D <br> &nbsp;   | 2024-10-08  | 6.40.60.214    | 30                                    | [Download](https://www.enmangroup.cn/link/EM-AX900S_Windows_WiFi%206_Driver.zip)                                                                        | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/EM-AX900S_Windows_WiFi%206_Driver.zip)   |
| <br> Enmane EM-AX902B   <br> &nbsp;                         | 2024-09-20  | 6.40.60.212    | 31                                    | [Download](https://www.enmangroup.cn/link/EM-AX902B_Windows_WiFi6_Driver.zip)                                                                           | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/EM-AX902B_Windows_WiFi6_Driver.zip)   |
| <br> LB-Link BL-AX900   <br> &nbsp;                         | 2024-09-12  | 6.40.60.210    | 30                                    | [Download Page](https://b-link.net.cn/downloads_16.html)                                                                                                | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/BL-AX900_windows_driver(2409).zip)   |
| <br> Ugreen CM763-35265 <br> &nbsp;                         | 2024-09-12  | 6.40.60.210    | 30 🚩[^1]                             | [Download Page (EN)](https://www.support.ugreen.com/download-center/CM763) <br> [Download Page (CN)](https://www.lulian.cn/download/154.html)            | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/绿联USB无线网卡驱动AIC8800M80芯片（Windows%2BLinux）丨CM763%20%2035265.zip) <br> [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/绿联USB无线网卡驱动AIC8800M80芯片(Windows%2BLinux)_CM763-35265_20241114.zip) <br> [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/CM763-35265_USB无线网卡驱动_V1.2.zip)  |
| <br> BrosTrend AX7      <br> &nbsp;                         | 2024-07-08  | 6.40.60.196    | 27                                    | [Download](https://cdn.shopify.com/s/files/1/0270/1023/6487/files/Latest_Driver_for_Windows_11_10_7-AX7.exe?v=1729911456)                               | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/Latest_Driver_for_Windows_11_10_7-AX7.exe)   |
| <br> Ugreen CM762-35264 <br> &nbsp;                         | 2024-05-08  | 6.40.60.192    | 27                                    | [Download Page](https://www.lulian.cn/download/135.html)                                                                                                | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/AIC8800D80.zip) <br> [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/AIC8800D80_20241114.zip) <br> [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/CM762-35264_USB无线网卡驱动_V1.2.zip)  |
| <br> Comfast CF-941AX   <br> &nbsp;                         | 2024-03-30  | 6.40.60.18     | 25                                    | [Download](https://en.comfast.com.cn/uploadfile/driver/CF-941AX.zip)                                                                                    | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/CF-941AX.zip)   |
| <br> Arvox AX900        <br> &nbsp;                         | 2024-03-02  | 6.40.60.10     | 7                                     | [Google Drive](https://drive.google.com/drive/folders/1qRon7CmS5sJFOBwek72gHWKLBbLti202?usp=sharing)                                                    | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/ARVOX%20AX900%200501_24%20driver.zip)   |
| <br> Microsoft®Update <br> Catalog <br> &nbsp;              | 2023-01-12  | 15.20.28.526   | 2                                     | [Download](https://catalog.s.download.windowsupdate.com/d/msdownload/update/driver/drvs/2023/02/551b8062-965e-4c98-a68a-fe20e8fea8e6_953a26b4ca290decbaea7f2b5899df10c67a6453.cab)                                                                                        | -                                |
<br>

### AX600 USB WiFi Drivers

| Dual-band Devices &nbsp; &nbsp; &nbsp;                      | Driver Date | Driver Version | Number of <br> Supported <br> Devices |  Official Link                                                                                                        | Mirror Link                      |
|-------------------------------------------------------------|-------------|----------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------|----------------------------------|
| <br> Comfast CF-731B      <br> &nbsp;                      | 2025-08-06  | 14.46.40.644     | 31                                    | [Download Page](https://www.comfast.com.cn/index.php?m=content&c=index&a=show&catid=30&id=930)                                                             | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/20260609024422398.rar)   |
| <br> Comfast CF-941AX <br> Comfast CF-941F <br> &nbsp;     | 2025-06-26  | 14.46.40.660     | 31                                    | [Download Page](https://www.comfast.com.cn/index.php?m=content&c=index&a=show&catid=30&id=790)                                                             | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/20260520101625891.rar)   |
<br>

### AX286 AX300 USB WiFi Drivers

| Single-band Devices                                         | Driver Date | Driver Version | Number of <br> Supported <br> Devices | Official Link                                                                                                                         | Mirror Link                                                                                                                                        |
|-------------------------------------------------------------|-------------|----------------|---------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| <br> Ugreen CM860-75511 <br> &nbsp;                         | 2025-07-31  | 20.55.41.146   | 25                                    | [Download Page](https://www.lulian.cn/download/339.html)                                                                          | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/UGREEN_WiFi6_AX300_Driver_Windows_CM860-75511_V1.6.zip)       |
| <br> TP-Link Archer TX1U Nano <br> &nbsp;                   | 2025-06-13  | 20.55.41.154   | 26                                    | [Download](https://static.tp-link.com/upload/driver/2025/202509/20250904/Archer%20TX1U%20Nano(US)_V1_20.55.41.154_win7x32x64_win10x86x64_win11x64.zip)  | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/Archer%20TX1U%20Nano(US)_V1_20.55.41.154_win7x32x64_win10x86x64_win11x64.zip)                                                  |
| <br> Comfast CF-940F    <br> &nbsp;                         | 2025-06-13  | 20.55.41.154   | 26                                    | [Download](https://www.szcomfast.com/uploadfile/driver//940Faic8800fc_windows_driver_.zip)                                            | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/940Faic8800fc_windows_driver_.zip)                                                  |
| <br> Comfast CF-940AX V2 <br> &nbsp;                        | 2025-01-14  | 20.55.41.148   | 21                                    | [Download Page](https://www.comfast.com.cn/index.php?m=content&c=index&a=show&catid=30&id=903)                                         | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/20260512084041610.rar)   |
| <br> Cudy WU300 1.0     <br> &nbsp;                         | 2024-11-26  | 20.55.41.142   | 21                                    | [Download](https://www.cudy.com/cdn/shop/files/Driver_for_WU300_1.0_windows_7_10_11.zip)                                              | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/Driver_for_WU300_1.0_windows_7_10_11.zip)                                              |
| <br> Ugreen CM761-35263 <br> Ugreen CM760-35262 <br> &nbsp; | 2024-11-26  | 20.55.41.142   | 21 🚩[^1]                             | [Download Page](https://www.lulian.cn/download/340.html)                                                                             | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/UGREEN_WiFi6_AX300_Driver_Windows_CM760-25262_CM761-35263_V1.6.zip)       |
| <br> Tenda U2v5.0       <br> &nbsp;                         | 2024-10-11  | 20.55.41.134   | 19                                    | [Download Page](https://www.tenda.com.cn/material/show/624836677918789?proPath=u2v50)                                                 | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/Setup_U2V5.0_V1.0.0.15.zip)                                              |
| <br> Tenda W311MIv6.0   <br> &nbsp;                         | 2024-10-11  | 20.55.41.134   | 19                                    | [Download Page](https://www.tenda.com.cn/material/show/3938?proPath=w311miv60)                                                        | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/Setup_W311MIV6.0_V1.0.0.15.zip)                                          |
| <br> LB-Link BL-300AX   <br> &nbsp;                         | 2024-09-03  | 20.55.41.132   | 19                                    | [~~Download Page~~](https://b-link.net.cn/downloads_16.html)                                                                          | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/BL-300AX_windows_driver(2409).zip)                                      |
| <br> Comfast CF-940AX   <br> &nbsp;                         | 2023-10-18  | 21.8.51.313    | 16                                    | [Download](https://en.comfast.com.cn/uploadfile/2023/1220/20231220091946673.zip)                                                      | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/20231220091946673.zip)                                                  |
| <br> Enmane EM-AX300S   <br> &nbsp;                         | 2023-10-04  | 21.6.12.33     | 16                                    | [Download](https://www.enmangroup.cn/link/EM-AX300S_Windows_WiFi6_Driver.zip)                                                         | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/EM-AX300S_Windows_WiFi6_Driver.zip)                                     |
| <br> BrosTrend AX5      <br> &nbsp;                         | 2023-08-19  | 19.20.4.894    | 15                                    | [Download](https://cdn.shopify.com/s/files/1/0270/1023/6487/files/AX300_Nano_USB_Adapter-Driver_for_Windows_11_10_7.exe?v=1695803771) | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/AX300_Nano_USB_Adapter-Driver_for_Windows_11_10_7.exe)                  |
| <br> Enmane EM-AX286    <br> &nbsp;                         | 2023-02-09  | 16.7.10.200    | 3                                     | [Download](http://www.enmangroup.cn/link/EM-AX286_Windows_WiFi_Driver.zip)                                                            | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/EM-AX286_Windows_WiFi_Driver.zip)                                       |
| <br> Fenvi WIFI 6 AX286 <br> &nbsp;                         | 2023-02-09  | 16.7.10.200    | 3                                     | [Download](https://download.fenvi.com/support/USB/18286.rar)                                                                          | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/18286.rar)                                                              |
<br>


[^1]:🚩: Some USB Wi-Fi adapters (especially non-Ugreen models) remain stuck in CD-ROM/storage mode and fail to switch to Wi-Fi mode because the USB Mode Switch service (AicWifiService.exe) does not work on them.
[^2]:🏬: This driver does not support Windows 7.

### AX900 PCIe WiFi Drivers

| PCIe Devices                                         | Driver Date | Driver Version | Number of <br> Supported <br> Devices | Official Link                                                                                                                         | Mirror Link                                                                                                                                        |
|-------------------------------------------------------------|-------------|----------------|---------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| <br> Ugreen CM958-75615 <br> &nbsp;                                                         | 2025-12-09  | 16.0.9.396     | 1                                   | [Download Page](https://www.lulian.cn/download/378.html)                                                  | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/UGREEN-CM958-75615_Windows_Drive_V1.0.zip)       |
| <br> Fenvi FV-AX900+BT5.4 <br> Fenvi FV-AX900 Pro+BT5.4 <br> Fenvi AX900 M.2 <br> &nbsp;    | 2025-02-08  | 17.52.48.402   | 2                                    | [Download](https://download.fenvi.com/support/AX900%20PCIE/ax900_pciewifi_20250208.zip)                          | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/ax900_pciewifi_20250208.zip)       |
| <br> Comfast CF-AX90 <br> &nbsp;                                                            | 2024-07-22  | 12.32.48.604   | 2                                     | [Download Page](http://www.comfast.cn/index.php?m=content&c=index&a=show&catid=30&id=804)                        | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/20240731104235129.zip)       |
<br>

### AX1800 PCIe WiFi Drivers

| PCIe Devices                                         | Driver Date | Driver Version | Number of <br> Supported <br> Devices | Official Link                                                                                                                         | Mirror Link                                                                                                                                        |
|-------------------------------------------------------------|-------------|----------------|---------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| Ugreen CM960-75617                                                            | 2026-06-10  | 11.54.47.669   | 1                                     | [Download Page](https://www.lulian.cn/download/429.html)                        | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/UGREEN_CM960-75617_Setup_V1.0.exe)       |
| TP-Link TL-XDN7180                                                            | 2026-01-09  | 17.16.59.388   | 1                                     | [Download Page](https://resource.tp-link.com.cn/pc/docCenter/showDoc?id=1772186125915946)                        | [Download](https://github.com/peckishrine/aic8800_windows_drivers/raw/main/drivers/TL-XDN7180免驱版%20V1.0驱动程序20260109.zip)       |
<br>

## Supported Devices

#### AX900 USB Driver 2026-02-02 — 14.46.40.664
| Device Description                              | Device ID(s) |
|------------------------------------------------|--------------|
| AIC8800D80 USB WiFi                            | USB\VID_368B&PID_8D81&MI_02<br>USB\VID_368B&PID_8D84<br>USB\VID_A69C&PID_8D83<br>USB\VID_368B&PID_8D83<br>USB\VID_368B&PID_8D8C |
| AIC88DC USB WiFi                               | USB\VID_A69C&PID_88DC<br>USB\VID_A69C&PID_88DD<br>USB\VID_A69C&PID_88DE<br>USB\VID_368B&PID_88DF |
| AX900 Dual-Band Wi-Fi 6 USB Adapter            | USB\VID_368B&PID_8D89<br>USB\VID_368B&PID_8D8A |
| AX900 Wi-Fi 6 Dual Band USB Adapter            | USB\VID_368B&PID_8D86 |
| AX900 WiFi 6 Wireless USB Adapter              | USB\VID_368B&PID_8D8F |
| FAST Wireless USB Adapter                      | USB\VID_2357&PID_014F |
| H3C Magic USB WiFi Adapter                     | USB\VID_368B&PID_8D8B<br>USB\VID_368B&PID_8D8D<br>USB\VID_368B&PID_88E2<br>USB\VID_368B&PID_88E3 |
| HIKVISION Wireless USB Adapter                 | USB\VID_368B&PID_88E0<br>USB\VID_368B&PID_88E1 |
| MERCURY Wireless USB Adapter                   | USB\VID_2357&PID_014B |
| MERCUSYS Wireless USB Adapter                  | USB\VID_2C4E&PID_0114 |
| Nano adaptdor USB doble banda Wi-Fi 6          | USB\VID_368B&PID_8D8E |
| TP-LINK Wireless N Adapter                     | USB\VID_2357&PID_0147 |
| TP-LINK Wireless USB Adapter                   | USB\VID_2357&PID_014E |
| TP-Link Wireless USB Adapter                   | USB\VID_3625&PID_0110 |
| Tenda WiFi 6 Wireless USB Adapter              | USB\VID_2604&PID_001F<br>USB\VID_2604&PID_0020<br>USB\VID_2604&PID_0023&MI_02<br>USB\VID_2604&PID_0024&MI_02 |
| Tenda Wireless USB Adapter                     | USB\VID_2604&PID_0013<br>USB\VID_2604&PID_0014 |
| UGREEN Wi-Fi 6 USB Adapter                     | USB\VID_368B&PID_8D88 |
| Ugreen WIFI6 Wireless USB NIC                  | USB\VID_368B&PID_8D85 |
| Wireless LAN WIFI 6 USB Adapter                | USB\VID_2604&PID_0015<br>USB\VID_2604&PID_0016<br>USB\VID_2604&PID_0017<br>USB\VID_2604&PID_0018<br>USB\VID_2604&PID_0019<br>USB\VID_2604&PID_001A<br>USB\VID_2604&PID_001B<br>USB\VID_2604&PID_001C<br>USB\VID_2604&PID_001D<br>USB\VID_2604&PID_001E |
<br>

#### AX900 USB Driver 2025-08-06 — 14.46.40.644
| Device Description                  | Device ID(s)                                                                 |
|-------------------------------------|------------------------------------------------------------------------------|
| AIC USB WiFi                        | USB\VID_A69C&PID_8801&MI_02                                                  |
| AIC88DC USB WiFi                    | USB\VID_A69C&PID_88DC<br>USB\VID_A69C&PID_88DD<br>USB\VID_A69C&PID_88DE<br>USB\VID_368B&PID_88DF |
| AIC8800D80 USB WiFi                 | USB\VID_A69C&PID_8d81&MI_02<br>USB\VID_368b&PID_8d81&MI_02<br>USB\VID_368b&PID_8d84<br>USB\VID_A69C&PID_8d83<br>USB\VID_368b&PID_8d83<br>USB\VID_368b&PID_8d86 |
| FAST Wireless USB Adapter           | USB\VID_2357&PID_014F                                                        |
| MERCURY Wireless USB Adapter        | USB\VID_2357&PID_014B                                                        |
| Tenda WiFi 6 Wireless USB Adapter   | USB\VID_2604&PID_001F<br>USB\VID_2604&PID_0020                               |
| Tenda Wireless USB Adapter          | USB\VID_2604&PID_0013<br>USB\VID_2604&PID_0014                               |
| TP-LINK Wireless N Adapter          | USB\VID_2357&PID_0147                                                        |
| TP-LINK Wireless USB Adapter        | USB\VID_2357&PID_014E                                                        |
| UGREEN Wi-Fi 6 USB Adapter          | USB\VID_368b&PID_8d88                                                        |
| Ugreen WIFI6 Wireless USB NIC       | USB\VID_368b&PID_8d85                                                        |
| Wireless LAN WIFI 6 USB Adapter     | USB\VID_2604&PID_0015<br>USB\VID_2604&PID_0016<br>USB\VID_2604&PID_0017<br>USB\VID_2604&PID_0018<br>USB\VID_2604&PID_0019<br>USB\VID_2604&PID_001A<br>USB\VID_2604&PID_001B<br>USB\VID_2604&PID_001C<br>USB\VID_2604&PID_001D<br>USB\VID_2604&PID_001E |
<br>

#### AX286 AX300 USB Driver 2025-07-31 — 20.55.41.146
| Device Description                  | Device ID(s)                                      |
|-------------------------------------|---------------------------------------------------|
| AIC88DC USB WiFi                    | USB\VID_A69C&PID_88DC<br>USB\VID_A69C&PID_88DD<br>USB\VID_368B&PID_88DF |
| H3C Magic USB WiFi Adapter          | USB\VID_368B&PID_88e2<br>USB\VID_368B&PID_88e3 |
| HIKVISION Wireless USB Adapter      | USB\VID_368B&PID_88e0<br>USB\VID_368B&PID_88e1 |
| MERCUSYS Wireless USB Adapter       | USB\VID_2C4E&PID_0114<br>USB\VID_2C4E&PID_0126 |
| Tenda Wireless USB Adapter          | USB\VID_2604&PID_0013<br>USB\VID_2604&PID_0014 |
| TP-LINK Wireless N Adapter          | USB\VID_2357&PID_0147                             |
| TP-Link Wireless USB Adapter        | USB\VID_3625&PID_0110                             |
| Ugreen USB WiFi                     | USB\VID_A69C&PID_88DE                             |
| Ugreen WIFI6 Wireless USB Adapter   | USB\VID_368B&PID_88e5                             |
| Wireless LAN WIFI 6 USB Adapter     | USB\VID_2604&PID_0015<br>USB\VID_2604&PID_0016<br>USB\VID_2604&PID_0017<br>USB\VID_2604&PID_0018<br>USB\VID_2604&PID_0019<br>USB\VID_2604&PID_001A<br>USB\VID_2604&PID_001B<br>USB\VID_2604&PID_001C<br>USB\VID_2604&PID_001D<br>USB\VID_2604&PID_001E |
<br>

#### AX900 PCIe Driver 2025-12-09 — 16.0.9.396
| Device Description                  | Device ID(s)                                                                 |
|-------------------------------------|------------------------------------------------------------------------------|
| Ugreen Wi-Fi 6 Wireless PCIe NIC    | PCI\VEN_A69C&DEV_8D80                                                        |
<br>

#### AX900 PCIe Driver 2025-02-08 — 17.52.48.402
| Device Description                  | Device ID(s)                                      |
|-------------------------------------|---------------------------------------------------|
| AIC8800D80 PCIe WiFi                | PCI\VEN_A69C&DEV_8D80&SUBSYS_00000000             |
| AIC8800D80 PCIe WiFi                | PCI\VEN_A69C&DEV_8D80&SUBSYS_00010000             |
<br>

#### AX1800 PCIe Driver 2026-01-09 — 17.16.59.388
| Device Description                  | Device ID(s)                                                                 |
|-------------------------------------|------------------------------------------------------------------------------|
| TP-LINK Wireless PCIe Adapter    | PCI\VEN_A69C&DEV_8D90                                                        |
<br>
