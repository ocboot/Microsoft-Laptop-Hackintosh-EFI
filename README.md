# Microsoft Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-9-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Microsoft Laptop** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Microsoft Surface Book 1** | - | - | macOS | [Download 7z](https://github.com/ocboot/Microsoft-Laptop-Hackintosh-EFI/releases/download/latest/Microsoft-Surface-Book-1-EFI.7z) · [Details](https://ocboot.com/microsoft-surface-book-1-efi/) |
| **Microsoft Surface Book 2** | - | - | macOS | [Download 7z](https://github.com/ocboot/Microsoft-Laptop-Hackintosh-EFI/releases/download/latest/Microsoft-Surface-Book-2-EFI.7z) · [Details](https://ocboot.com/microsoft-surface-book-2-efi/) |
| **Microsoft Surface Go 2** | - | - | macOS | [Download 7z](https://github.com/ocboot/Microsoft-Laptop-Hackintosh-EFI/releases/download/latest/Microsoft-Surface-Go-2-EFI.7z) · [Details](https://ocboot.com/microsoft-surface-go-2-efi/) |
| **Microsoft Surface Go 3** | - | - | macOS | [Download 7z](https://github.com/ocboot/Microsoft-Laptop-Hackintosh-EFI/releases/download/latest/Microsoft-Surface-Go-3-EFI.7z) · [Details](https://ocboot.com/microsoft-surface-go-3-efi/) |
| **Microsoft Surface Laptop 1 & 2** | - | - | macOS | [Download 7z](https://github.com/ocboot/Microsoft-Laptop-Hackintosh-EFI/releases/download/latest/Microsoft-Surface-Laptop-1-2-EFI.7z) · [Details](https://ocboot.com/microsoft-surface-laptop-1-2-efi/) |
| **Microsoft Surface Laptop 3** | - | - | macOS | [Download 7z](https://github.com/ocboot/Microsoft-Laptop-Hackintosh-EFI/releases/download/latest/Microsoft-Surface-Laptop-3-EFI.7z) · [Details](https://ocboot.com/microsoft-surface-laptop-3-efi/) |
| **Microsoft Surface Pro 3** | - | - | macOS | [Download 7z](https://github.com/ocboot/Microsoft-Laptop-Hackintosh-EFI/releases/download/latest/Microsoft-Surface-Pro-3-EFI.7z) · [Details](https://ocboot.com/microsoft-surface-pro-3-efi/) |
| **Microsoft Surface Pro 6** | - | - | macOS | [Download 7z](https://github.com/ocboot/Microsoft-Laptop-Hackintosh-EFI/releases/download/latest/Microsoft-Surface-Pro-6-EFI.7z) · [Details](https://ocboot.com/microsoft-surface-pro-6-efi/) |
| **Microsoft Surface Pro 7** | - | - | macOS | [Download 7z](https://github.com/ocboot/Microsoft-Laptop-Hackintosh-EFI/releases/download/latest/Microsoft-Surface-Pro-7-EFI.7z) · [Details](https://ocboot.com/microsoft-surface-pro-7-efi/) |

## Model Notes & BIOS Settings

### Microsoft Surface Book 1

Built-in Wi-Fi and Bluetooth do not work; only Big Sur or newer was attempted, though compatibility may vary.

iGPU, audio, trackpad movement, keyboard, and CPU power management work; Wi-Fi, Bluetooth, and battery percentage readout do not work.

### Microsoft Surface Book 2

Microsoft Surface Book 2 Hackintosh.

1. The Marvell Wi-Fi card is unsupported; Wi-Fi requires an external USB adapter.

2. The GTX 1050 dGPU is unsupported.

### Microsoft Surface Go 2

Microsoft Surface Go 2 (m3-8100Y) Hackintosh.

Hardware support is quite good: Wi-Fi, Bluetooth, and the card reader all work. However, installation is complex and requires solid Hackintosh experience (a recovery image install is recommended). Disable Secure Boot in BIOS; if OpenCore fails to boot from the internal drive, you can place OC on a USB drive to boot.

Important Notes:

Disable Secure Boot in BIOS.

When setting up the OpenCore boot entry, disable the original Windows Boot Manager or place OpenCore at the top of the boot order; otherwise it will always boot straight into Windows.

Currently, this EFI may only support Catalina. iGPU, audio, battery, USB-C, Wi-Fi, Bluetooth, SD card reader, and trackpad all work; webcam, touchscreen, and sleep do not work.

This device is fairly tricky—especially setting up the bootloader. If OpenCore on the internal SSD won't boot, keeping OC on a USB flash drive is easier, though needing the USB drive for every boot is inconvenient—up to you.

### Microsoft Surface Go 3

Microsoft Surface Go 3 (i3-10100Y) Hackintosh, Sonoma 14.7.1.

Partial Hackintosh: trackpad works, but touchscreen does not; no battery percentage readout. Basic features work well enough for trying out macOS.

Battery level cannot be displayed; touchscreen and trackpad status unknown.

### Microsoft Surface Laptop 1 & 2

Microsoft Surface Laptop 2 (8th Gen i5-8250U) Hackintosh, Big Sur 11.3.1.

A less-than-perfect Hackintosh: the built-in keyboard remains unsupported (does not work), so you must use an external keyboard; Wi-Fi and Bluetooth are also unsupported. Other components are fine: iGPU, audio, USB, battery status, and trackpad all work normally.

Notes: A 128GB SSD is very tight; installing Big Sur requires leaving at least 60GB of free space.

Surface Laptop 1 and 2 share the same EFI. Built-in Wi-Fi, Bluetooth, and webcam are unsupported.

### Microsoft Surface Laptop 3

Theoretically supports macOS Tahoe 26, though Sequoia 15 is recommended.

Set Secure Boot to NONE in BIOS.

### Microsoft Surface Pro 6

Microsoft Surface Pro 6 (i5-8350U) Hackintosh.

This device is relatively difficult to set up. Currently tested only on Catalina 10.15.7; newer versions should work in theory, pending user testing.

### Microsoft Surface Pro 7

Microsoft Surface Pro 7 (i7-1065G7 / i5-1035G4; the i3 model is NOT supported).

More complete than earlier Surface models since built-in Wi-Fi works.

Hardware support is fairly thorough: iGPU, audio, Wi-Fi, Bluetooth, battery, trackpad, and USB Type-C all work; webcam does not work.

i3 models are not supported.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Microsoft-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
