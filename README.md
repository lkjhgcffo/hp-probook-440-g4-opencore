# HP ProBook 440 G4 OpenCore EFI

OpenCore EFI for the HP ProBook 440 G4. Tested on macOS Sonoma 14.8.9.

## Hardware

| Part | Model |
|---|---|
| CPU | Intel Core i3-7100U (Kaby Lake) |
| iGPU | Intel HD Graphics 620 |
| RAM | 8 GB DDR4 (4 GB stock plus 4 GB added) |
| SSD | Apacer AS350 256 GB SATA (not the stock drive) |
| Wi-Fi / BT | Intel Dual Band Wireless-AC 7265 |
| Audio | Conexant CX8200 |
| Ethernet | Realtek RTL8111 |
| Trackpad | Synaptics (SMBus) |

This unit is upgraded. Stock units can have other RAM and drives. RAM and drive do not need changes in the EFI.

SMBIOS is MacBookAir8,1.

## Working

- Graphics acceleration. Metal 3.
- Wi-Fi with AirportItlwm.
- Bluetooth.
- Speakers and headphones. Layout 23.
- Brightness slider and brightness keys.
- Sleep and wake on lid close. Wake with the power button.
- Keyboard.
- Trackpad with gestures (VoodooRMI).
- CPU power management (CPUFriend).
- USB ports (custom USB map).

## Not working

- SD card reader.
- AirDrop. The Intel card does not support it.

## Not tested

- HDMI.
- Ethernet.
- Battery. The battery in my unit is dead.

## BIOS settings

- Legacy support: off
- Secure Boot: off
- VT-d: off
- VT-x: on
- Fast Boot: off
- USB boot: on

## Before you use it

1. Generate your own SMBIOS for MacBookAir8,1 with GenSMBIOS.
2. Put MLB and SystemSerialNumber and SystemUUID in PlatformInfo > Generic.
3. Put your network card MAC in ROM.
4. CPUFriendDataProvider is made for the i3-7100U. On an i5 or i7 make a new one with CPUFriendFriend or disable CPUFriend.
5. USBMapHP.kext is made for this laptop. Other models need their own USB map.

## Kexts

- Lilu
- VirtualSMC
- SMCProcessor
- SMCBatteryManager
- WhateverGreen
- AppleALC
- ECEnabler
- BrightnessKeys
- NVMeFix
- RealtekRTL8111
- VoodooPS2Controller
- VoodooRMI
- VoodooSMBus
- AirportItlwm
- BlueToolFixup
- IntelBluetoothFirmware
- IntelBTPatcher
- CPUFriend
- CPUFriendDataProvider
- USBMapHP

## ACPI

- SSDT-PLUG-DRTNIA
- SSDT-EC-USBX-LAPTOP
- SSDT-PNLF
- SSDT-XOSI
- SSDT-HP-FixLidSleep

SSDT-HP-FixLidSleep stops a key press on lid close so the laptop sleeps without a beep.
