---
label: Welcome
icon: home
---

# Welcome to Bass OS Documentation

**Bass** helps organizations run Android on everyday PC hardware - tablets, panel PCs, POS systems, mini PCs - with optional kiosk, desktop, fleet, and branding features.

You do **not** need an engineering degree to use most of these guides. Start with the path that matches your role.

---

## Start here

| I want to... | Go to... |
|---|---|
| Understand what Bass is and which product to choose | [Bass Product Family Guide](product-guide/bass-product-family.md) |
| See how the software layers fit (simple pictures) | [High Level Overview](development/bass-high-level-overview.md) |
| Install Bass on a PC | [Install A13-A16 (Aaropa)](Installation/x86_64-v2/bass_os_aaropa_install_process.md) |
| Set up kiosk / lockdown | [Booting into lockdown builds](setup_and_configuration/booting-into-lockdown-builds.md) |
| Manage a fleet (with or without GMS / MDM) | [Fleet Management](features/fleet-management.md) |
| Browse or install optional apps and shells | [Apps & Features](features/apps-and-features.md) |
| Learn about the desktop shell | [SmartDock DFC Guide](applications/SmartDockDFC/SALES_GUIDE.md) |

**Tip:** In customer-facing material, use product names such as **Bass: Lineout** and **Bass: Submix** - not internal project codenames.

---

# Table of contents

## Install Bass OS

#### Legacy Installer - x86_64-v2/x86_64-v3 (A12)

* [Install From Bootable USB](Installation/x86_64-v2/install-from-bootable-usb.md)
* [Collecting bug reports](Installation/x86_64-v2/collecting-bug-reports.md)
* [Using Android-x86 GUI Installer](Installation/x86_64-v2/using-android-x86-installer.md)

#### Aaropa Installer - x86_64-v2/x86_64-v3 (A13-A16)

* [Install A13-A16](Installation/x86_64-v2/bass_os_aaropa_install_process.md)

#### Raspberry Pi (A13) aarch64

* [Raspberry Pi Installation](Installation/raspberry-pi/raspberry-pi-installation.md)

#### VirtIO - x86_64 & aarch64 (A14)

* [VirtIO Installation](Installation/virtio/virtio-installation.md)

#### Devuan Based Installer (Aaropa based initrd/installer)

* [Installation Using Aaropa Installer](Installation/x86_64-v2/bass_os_aaropa_install_process.md)

#### Bass Submix Install (Aaropa based initrd/installer)

* [Installation Guide For Bass Submix](Installation/submix/submix-install.md)

## Configuration

* [Configuration through Command Line Parameters](setup_and_configuration/Configuration-through-Command-Line-Parameters.md)
* [Codec2 and media overrides](setup_and_configuration/codec2-media-overrides.md)
* [ADB Client Mode Overrides](setup_and_configuration/adb-client-mode-overrides.md)
* [Booting into generic builds](setup_and_configuration/booting-into-generic-builds.md)
* [Booting into lockdown builds](setup_and_configuration/booting-into-lockdown-builds.md)
* [Configuring Aaropa builds after install](setup_and_configuration/configuring-aaropa-builds-after-install.md)
* [License Activation](setup_and_configuration/license-activation.md)
* [Updating Legacy Grub](setup_and_configuration/updating_legacy_grub.md)
* [Creating an input-port-addon.xml file](setup_and_configuration/input-port-associations.md)
* [Using IDC Addon](setup_and_configuration/addon_idc.md)
* [Bass boot options](setup_and_configuration/bass-boot-options.md)
* [Apps & Features catalog](features/apps-and-features.md)

## Troubleshooting

* [Debug Mode Guide](troubleshooting/debug_mode_guide.md)

## Features

* [Admin Restriction](features/admin-restriction.md)
* [DNS Internet Restriction](features/dns-internet-restriction.md)
* [Fleet Management](features/fleet-management.md)
* [Lockdown install / uninstall block](features/lockdown-install-block.md)
* [Updates and OTA](features/updates-and-ota.md)
* [Apps & Features](features/apps-and-features.md)

## Applications

* [Ax86 Button Manager](applications/Ax86ButtonManager/Ax86ButtonManager.md)
* [Ax86 Docs](applications/Ax86Docs/Ax86Docs.md)
* [Ax86 Logger](applications/Ax86Logger/Ax86Logger.md)
* [Ax86 Power](applications/Ax86Power/Ax86Power.md)
* [BassView](applications/BassView/BassView.md)
* [Bliss Config Overrides](applications/BlissConfigOverrides/BlissConfigOverrides.md)
* [Bliss Display Mapper](applications/BlissDisplayMapper/BlissDisplayMapper.md)
* [Bliss Touch Mapper](applications/BlissTouchMapper/BlissTouchMapper.md)
* [Bliss Tweaks](applications/BlissTweaks/BlissTweaks.md)
* [BlissDeck](applications/BlissDeck/BlissDeck.md)
* [Boot Config](applications/BootConfig/BootConfig.md)
* [BootSight](applications/BootSight/BootSight.md)
* [BT Ferry](applications/BTFerry/BTFerry.md) (A16 Lineout only for now)
* [GameNativeX64](applications/GameNativeX64/GameNativeX64.md)
* [Ethernet Config](applications/EthernetConfig/EthernetConfig.md)
* [Bliss Ethernet Manager](applications/BlissEthernetManager/BlissEthernetManager.md) (legacy)
* [Bliss Kiosk Launcher](applications/BlissKioskLauncher/BlissKioskLauncher.md)
* [Bliss Restricted Launcher](applications/BlissRestrictedLauncher/BlissRestrictedLauncher.md)
* [Linux Services](applications/LinuxServices/LinuxServices.md) (A16 Lineout, x86_64)
* [SmartDock DFC](applications/SmartDockDFC/README.md)
  * [Feature Overview](applications/SmartDockDFC/SMARTDOCK_FEATURES.md)
  * [Vendor Implementation Guide](applications/SmartDockDFC/VENDOR_GUIDE.md)
  * [A14 Physical Pointer Routing](applications/SmartDockDFC/INPUT_ROUTING_A14.md)
  * [Sales Guide](applications/SmartDockDFC/SALES_GUIDE.md)
  * [Marketing](applications/SmartDockDFC/MARKETING.md)

## Interfaces

* [Ax86 Power AIDL](applications/Ax86Power/AIDL_INTERFACE.md)
* [Power Management API](interfaces/BlissPowerManagerAIDL/power-management-aidl.md) (legacy BlissPowerManager)
* [Ethernet Config AIDL](applications/EthernetConfig/AIDL_INTERFACE.md)
* [Button Manager AIDL](applications/Ax86ButtonManager/AIDL_INTERFACE.md)
* [Linux Services AIDL](applications/LinuxServices/AIDL_INTERFACE.md)
* [Bliss Ethernet Manager](applications/BlissEthernetManager/BlissEthernetManager.md) (legacy)

## Development

* [High Level Overview](development/bass-high-level-overview.md)
* [Building Bass OS](development/building-bass.md)
* [Addon Development: Bass Lineout](development/addon-development.md)
* [BootSight Offline Licensing (Internal Runbook)](development/bootsight-offline-licensing.md)
* [Addon Development: Legacy Bass OS](development/addon-development-legacy-bass.md)
* [Development FAQ](development/development-faq.md)
* [Maintaining Proper Authorship](development/maintaining-proper-authorship.md)
* [Contributing Documentation](development/contributing-documentation.md)
* [What are Linux Drivers?](development/what-are-linux-drivers.md)
* [Porting Linux Drivers](development/porting-linux-drivers.md)

## Product Guide

* [Bass Product Family Guide](product-guide/bass-product-family.md)
* [SmartDock DFC Guide](applications/SmartDockDFC/SALES_GUIDE.md)
* [SmartDock DFC Marketing](applications/SmartDockDFC/MARKETING.md)

## Remote Management

* [Using DroidVNC-NG](remote_management/using_droidvnc-ng.md)
* [Using Scrcpy for remote management](remote_management/using_scrcpy_for_remote_management.md)

## Legal

* [End User License Agreement](legal/END_USER_LICENSE_AGREEMENT.md)
* [Licensing](legal/licensing.md)
* [Privacy Policy](legal/Navotpala_Tech_Privacy_Policy.md)
* [Website Privacy Policy](legal/Privacy_Policy_for_Bass_OS_Website.md)

## Other Resources

* [Bliss OS Documentation](https://docs.blissos.org)
