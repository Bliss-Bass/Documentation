---
label: Apps & Features
---
# Apps & Features

> **Android 17 Lineout and later.** **Apps & Features** is available on **Bass: Lineout** Android **17** (Lineout **24**) builds and future releases. The MDM screenshot on this page was taken on that generation. Earlier tab screenshots may still show the Android 16 store, which did not include the MDM tab.

**Apps & Features** is the on-device store. Use it to browse optional shells, system tools, MDM agents, and user apps, then install, update, open, switch, or release them.

![Experience listings](images/apps-and-features-experience.png)

## Open the store

- Open **Apps & Features** from the app grid, or
- Open **Settings → System → Apps & Features**

Wide windows use a side rail for **Apps**, **Updates**, and **Settings**. Narrow windows use a bottom bar.

## Browse

The home page has six tabs:

| Tab | What it lists |
|-----|----------------|
| **Experience** | Desktop, Gaming, and Kiosk shells |
| **Core** | System tools and services |
| **Backends** | App-store backends offered by this image |
| **MDM** | Device-management agents offered by this image |
| **Integrated** | Apps that add a Settings tile |
| **Apps** | Normal user apps |

![MDM tab](images/apps-and-features-mdm.png)

The **MDM** tab lists the agents this catalog drop can install, with the packaged vendor version under each name. Current helper listings include DeviceNexus, Headwind MDM, Hexnode UEM, SOTI MobiControl, and ScaleFusion. Only one MDM can be active at a time. After an agent is installed, its listing uses **Release device** instead of Uninstall. That action disables the agent, revokes device owner and admin, and restores Settings and ADB.

![Apps tab](images/apps-and-features-apps.png)

Use the search field to filter the current tab. Next to search, choose **List**, **Cards**, or **Compact**.

Cards show a preview, title, short description, version, and status. The Core tab is a good place to see that layout:

![Core cards](images/apps-and-features-cards.png)

A badge such as **Installed with this build** means the image already shipped that package. Those items can be opened, updated, or disabled when a different experience no longer needs them. They cannot be uninstalled from the store.

## Install or switch

Open a listing to see screenshots, the description, and the available actions.

![Experience details](images/apps-and-features-details.png)

![User app details](images/apps-and-features-app-details.png)

- **Install** adds a package that is not on the device yet.
- **Open** launches an installed app.
- **Use** switches to an installed experience. Installing an experience does not switch to it by itself.
- **Update** appears when the catalog has a newer version.
- **Disable** is offered for some image packages after you leave the experience that needed them.
- **Release device** is offered for an installed MDM agent. Use it when that agent locks Settings or ADB, or when you want to remove the agent and enroll a different one.

When more than one experience is installed, the Experience tab also shows an **Active experience** picker. Choose a shell, then **Use selected experience**. The others stay installed.

Some packages need a reboot after install. If Setup Wizard is still running, that reboot waits until first-boot setup finishes.

## Updates

The **Updates** page lists catalog packages with a newer `version_code` than the installed copy. Use **Refresh** if the list looks stale.

![Updates](images/apps-and-features-updates.png)

## Settings

Store settings control automatic updates and show whether a local catalog file is present.

![Store settings](images/apps-and-features-settings.png)

Local catalog files are an administrator / MDM option. See [Official channel vs local overlay](../features/apps-and-features.md#official-channel-vs-local-overlay) for the drop folders and [Restrictions](../features/apps-and-features.md#restrictions) for the user-app rule.

Retail images load the official Bass catalog. A client or vendor apps channel, such as `client001_apps`, is assigned with a custom image. Pre-baking that channel as the store default requires a custom build service agreement. See [Client and vendor apps channels](../features/apps-and-features.md#client-and-vendor-apps-channels).

## Related

- [Feature catalog and deployment](../features/apps-and-features.md)
- [Getting started](README.md)
- [Fleet Management](../features/fleet-management.md)
