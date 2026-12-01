# Dell XPS Laptop Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-12-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Dell XPS Laptop Intel** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Dell XPS 12 9250 - Latitude 7275** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-XPS-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Dell-XPS-12-9250-Latitude-7275-EFI.7z) · [Details](https://ocboot.com/dell-xps-12-9250-latitude-7275-efi/) |
| **Dell XPS 13 7390** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-XPS-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Dell-XPS-13-7390-EFI.7z) · [Details](https://ocboot.com/dell-xps-13-7390-efi/) |
| **Dell XPS 13 9350** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-XPS-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Dell-XPS-13-9350-EFI.7z) · [Details](https://ocboot.com/dell-xps-13-9350-efi/) |
| **Dell XPS 13 9360** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-XPS-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Dell-XPS-13-9360-EFI.7z) · [Details](https://ocboot.com/dell-xps-13-9360-efi/) |
| **Dell XPS 13 9365** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-XPS-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Dell-XPS-13-9365-EFI.7z) · [Details](https://ocboot.com/dell-xps-13-9365-efi/) |
| **Dell XPS 13 9370** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-XPS-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Dell-XPS-13-9370-EFI.7z) · [Details](https://ocboot.com/dell-xps-13-9370-efi/) |
| **Dell XPS 15 7590** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-XPS-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Dell-XPS-15-7590-EFI.7z) · [Details](https://ocboot.com/dell-xps-15-7590-efi/) |
| **Dell XPS 15 9500** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-XPS-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Dell-XPS-15-9500-EFI.7z) · [Details](https://ocboot.com/dell-xps-15-9500-efi/) |
| **Dell XPS 15 9550** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-XPS-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Dell-XPS-15-9550-EFI.7z) · [Details](https://ocboot.com/dell-xps-15-9550-efi/) |
| **Dell XPS 15 9560** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-XPS-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Dell-XPS-15-9560-EFI.7z) · [Details](https://ocboot.com/dell-xps-15-9560-efi/) |
| **Dell XPS 15 9570** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-XPS-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Dell-XPS-15-9570-EFI.7z) · [Details](https://ocboot.com/dell-xps-15-9570-efi/) |
| **Dell XPS 17 9700** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-XPS-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Dell-XPS-17-9700-EFI.7z) · [Details](https://ocboot.com/dell-xps-17-9700-efi/) |

## Model Notes & BIOS Settings

### Dell XPS 12 9250 - Latitude 7275

Webcam does not work.

Trackpad does not work.

Touchscreen works.

4K display.

Notes: There may be several hardware revisions of the XPS 5290, so two config files are provided corresponding to different RAM configurations—just try both.

### Dell XPS 13 9350

6th-gen Intel CPUs are recommended to run up to macOS Monterey 12; while Ventura is possible, it is not recommended.

The wireless card on this machine was replaced with a Broadcom DW1820A.

### Dell XPS 13 9360

Known Issues: Bluetooth is not supported; Thunderbolt hot-plugging is not supported.

Hackintosh EFI for Dell XPS 13 9360 (i5-7200U), equipped with a native/OOB Broadcom BCM4360 wireless card supporting Wi-Fi, Bluetooth, and AirDrop. iGPU-only configuration with working external display output.

### Dell XPS 15 9570

Tested working on macOS Sonoma 14, runs macOS Sequoia 15 effortlessly, and macOS Tahoe 26 is untested.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Dell-XPS-Laptop-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
