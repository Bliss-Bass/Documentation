---
label: Apps & Features
icon: package
---

# Apps & Features

> **Android 17 Lineout and later.** **Apps & Features** is available on **Bass: Lineout** Android **17** (Lineout **24**) builds and future releases. The MDM screenshot on this page was taken on that generation. Earlier tab screenshots may still show the Android 16 store, which did not include the MDM tab.

**Apps & Features** is the Bass catalog store. The image ships the store itself. Optional shells, system tools, MDM agents, and user apps can stay off a minimal build and be added later from the catalog.

This page is the public reference for the store screens, the `feature_catalog.yaml` format, the folders a deployment script or MDM can write, and the install restrictions.

End-user steps: [Apps & Features user guide](../UserGuides/apps-and-features.md).

## Store screens

Open **Apps & Features** from the app grid or from **Settings → System**.

### Home, tabs, and view modes

The home page splits the catalog into **Experience**, **Core**, **Backends**, **MDM**, **Integrated**, and **Apps**. Search filters the current tab. **List**, **Cards**, and **Compact** sit next to search and persist across visits.

Experience compact view, after scrolling past the featured banner:

![Experience compact](images/apps-and-features/01-experience-compact.png)

Experience list view:

![Experience list](images/apps-and-features/02-experience-list.png)

Core cards view. Cards show preview art, title, description, version, and status together:

![Core cards](images/apps-and-features/03-core-cards.png)

A second Core cards screen, scrolled:

![Core cards scrolled](images/apps-and-features/03b-core-cards-scrolled.png)

Core compact and list views:

![Core compact](images/apps-and-features/04-core-compact.png)

![Core list](images/apps-and-features/04b-core-list.png)

Backends, MDM, Integrated, and Apps:

![Backends](images/apps-and-features/05-backends.png)

MDM list view. Each row shows the agent name, helper summary, and packaged vendor version:

![MDM](images/apps-and-features/05b-mdm.png)

The current helper listings are DeviceNexus `0.1.0`, Headwind MDM `6.43`, Hexnode UEM `24.0.0`, SOTI MobiControl `2026.0.1 Build 1158`, and ScaleFusion `23.0.10-IC`. The store shows that packaged agent version, not the helper zip version.

![Integrated](images/apps-and-features/06-integrated.png)

![Apps](images/apps-and-features/07-apps.png)

Apps in cards view:

![Apps cards](images/apps-and-features/07b-apps-cards.png)

Search filters the current tab:

![Search](images/apps-and-features/08-search.png)

### Details, Updates, and Settings

A listing page shows screenshots, status, and the actions that package allows.

![User app details](images/apps-and-features/09-app-details.png)

![Experience details](images/apps-and-features/10-experience-details.png)

![Core details](images/apps-and-features/11-core-details.png)

![Backend details](images/apps-and-features/12-backend-details.png)

Installing an experience does **not** switch the active shell. Use **Use**, or the Experience tab picker, when you want that shell to become HOME.

**Updates** lists catalog packages whose `version_code` is newer than the installed copy.

![Updates](images/apps-and-features/13-updates.png)

**Settings** holds auto-update switches and the local catalog path, if one was found.

![Settings](images/apps-and-features/14-settings.png)

## How the catalog is loaded

Each image is baked with a feature channel token. At runtime the store reads that channel and downloads:

```text
https://features.examplecorp.com/{channel}/feature_catalog.yaml
```

`{channel}` is a short token of letters, digits, `.`, `_`, or `-`.

The same host also serves the signed artifacts named in the YAML. The store does not resign packages on the device.

Official images and custom client images use different channel tokens and different signed package sets. A device loads the channel baked into that image. An image can also bake extra channel tokens; the store merges those catalogs onto the primary channel. Official retail already includes the MDM helper listings. A local catalog can add extra user apps on top of that channel.

### Client and vendor apps channels

When a client or vendor asks Bass to manage their store apps, those packages are published on a dedicated apps channel. Example token: `client001_apps`.

The signed catalog and artifacts live at:

```text
https://dl.navotpala.tech/client001_apps/feature_catalog.yaml
https://dl.navotpala.tech/client001_apps/{package_name}/{package_name}_{version_code}.apk
https://dl.navotpala.tech/client001_apps/{package_name}/{package_name}_{version_code}.zip
```

A custom client image can bake that channel in either of these ways:

| Image default | What the store loads |
|---------------|----------------------|
| Primary channel `client001_apps` | Only the client apps catalog |
| Primary channel `bass_retail`, extra channel `client001_apps` | Official retail listings, then the client apps catalog merged on top |

A later extra listing with the same `package_name` replaces the primary listing. The channel token is baked into the image at build time. Devices do not switch store channels from Settings.

Pre-baking a primary or extra store channel as the image default requires a **custom build service agreement**. That agreement covers the managed catalog, the signed package set, and the custom product keys used for that client's system apps. A retail image keeps `bass_retail` unless that agreement is in place.

The catalog host and channel for a given product are assigned with the image. Do not hard-code a public download URL into MDM scripts; push a local catalog or use the channel that shipped with that build.

## `feature_catalog.yaml`

The document is a channel name plus a package list:

```yaml
channel: examplecorp
packages:
  - package_name: com.example.notes
    name: Example Notes
    version_code: 12
    version_name: "1.2"
    category: app
    delivery: apk
    summary: Notes app for this fleet
    description: Installs as a normal user app.
    changelog: First fleet drop.
    apk_file: com.example.notes_12.apk
    icon: icon.png
    size: 1843200
    screenshot_objects:
      - name: Home
        file: screenshot-home.png
```

A top-level package list is also accepted. Relative `apk_file`, `icon`, and screenshot paths resolve against the directory that holds the YAML. Absolute device paths and `file:` URIs are also accepted for a local catalog.

### Fields

| Field | Values / type | Default | Notes |
|-------|----------------|---------|--------|
| `package_name` | Android package id | required | Merge key. A local listing replaces a remote listing with the same id. |
| `name` | string | required | Store title |
| `version_code` | integer | `1` | Compared with the installed package |
| `version_name` | string | `version_code` | Shown in the store |
| `category` | `app` \| `addon` \| `experience` \| `core` \| `backend` \| `mdm` \| `integrated` | `app` | Chooses the home tab. Legacy `addon` appears under Core. `mdm` stays on the MDM tab. |
| `delivery` | `apk` \| `zip` \| `apex` | `apk` for apps, `zip` for addons | User apps use `apk`. Privileged or extra-bearing packages use `zip`. |
| `summary` | string | empty | Card and list subtitle |
| `description` | string | empty | Details page body |
| `changelog` | string | empty | What's new |
| `apk_file` | path or URL | derived from package and version | APK or zip artifact |
| `icon` | path or URL | empty | Listing icon |
| `size` | bytes | `0` | Shown on details |
| `screenshot_objects` | list of `{name, file}` | `[]` | At most six images |
| `supported_abi_list` | ABI objects | empty | Optional ABI filter |
| `depends_on` | package name list | `[]` | Store installs missing dependencies first |
| `image_hooks` | string list | `[]` | Image-side pieces this listing expects to already exist |
| `home_activity` | component string | empty | Experience HOME |
| `settings_activity` | component string | empty | Integrated Settings entry |
| `privileged` | boolean | `false` | Zip installs a priv-app |
| `partition` | `system` \| `system_ext` \| `product` | empty | Priv-app partition |
| `reboot` | boolean | `false` | Ask for a reboot after install |
| `conflicts_with` | package name list | `[]` | Store asks to remove the other package first |
| `image_default` | boolean | `false` | Hint only. The device decides from the installed package. |
| `channel` | token | image channel | Informational |
| `options` | backend install choices | `[]` | Used only by backend listings that need a choice before install |
| `block_updates` | boolean | `false` | Keep the package off Updates and auto-update. MDM helper listings use this so an enrolled agent is not replaced by a later store check. |
| `mdm_owner` | component string | empty | Device-owner admin component for an MDM listing |
| `mdm_helper` | boolean | `false` | Vendor APK comes from a local or customer drop |

Updates compare catalog `version_code` with the installed package. The same version is not offered again.

## MDM agents

`category: mdm` listings use `delivery: zip`. The helper grants the extras that agent needs, asks before device-owner enrollment, and switches the device into MDM fleet mode. BootSight stays installed. Only one MDM package can be active. Restricted Launcher Kiosk conflicts while it is HOME or device owner. Tablet, Desktop, Gaming, and Bliss Kiosk Launcher stay available.

Commercial agents are helper listings. Official retail catalogs publish those helper listings and do not host the vendor APKs unless redistribution is confirmed. The vendor APK comes from a customer channel or a local drop. DeviceNexus installs Companion, the Bass Bridge, and DeviceView Host. It does not install Google Play Store or Android Device Policy.

Installed MDM listings use **Release device** instead of Uninstall. That action disables the agent, revokes owner and admin, restores Settings and ADB, then removes the package. Current helper listings install a user-space APK and do not ask for a reboot after install or release.

`version_code` and `version_name` on an MDM listing are the packaged vendor agent, not the helper zip.

## Official channel vs local overlay

The baked image channel, plus any extra channels assigned with that custom build, is the source of truth for shells, privileged apps, and anything signed with product keys.

A device may also overlay a **local** `feature_catalog.yaml`. Local packages merge onto the channel catalog. The first readable file wins, in this order:

1. App files, readable without shared-storage access  
   `/storage/emulated/0/Android/data/com.bliss.systemappsupdater/files/bass-catalog/feature_catalog.yaml`
2. Shared drop folders  
   `/sdcard/bass/feature_catalog.yaml`  
   `/sdcard/Download/bass/feature_catalog.yaml`  
   `/sdcard/Documents/bass/feature_catalog.yaml`
3. App-private files, for adb root or a privileged MDM  
   `/data/user/0/com.bliss.systemappsupdater/files/bass-catalog/feature_catalog.yaml`
4. Image or root-deployed defaults  
   `/system_ext/etc/system_apps_store/local/feature_catalog.yaml`  
   `/system/etc/system_apps_store/local/feature_catalog.yaml`
5. Temporary adb staging, searched last  
   `/data/local/tmp/bass-catalog/feature_catalog.yaml`

`/sdcard/...` and `/storage/emulated/0/...` are the same shared storage. Shared folders need storage access. The app-files folder is the reliable MDM / adb drop that the store can always read.

Open Apps & Features → **Settings** to confirm which local file the store found.

## Deployment scripts

Put `feature_catalog.yaml` and every relative artifact in one folder, then copy that folder to a drop path. Make the files world-readable.

### adb, app-files folder

This path does not need a remount and does not need shared-storage access:

```bash
DEVICE=192.168.1.50:5555
SRC=./bass-catalog
DEST=/storage/emulated/0/Android/data/com.bliss.systemappsupdater/files/bass-catalog

adb -s "$DEVICE" shell "mkdir -p '$DEST'"
adb -s "$DEVICE" push "$SRC/." "$DEST/"
adb -s "$DEVICE" shell "chmod 644 '$DEST'/*"
```

Restart Apps & Features, or reopen it, then check **Settings** for the local catalog path.

### adb, shared `/sdcard/bass`

```bash
DEVICE=192.168.1.50:5555
SRC=./bass-catalog

adb -s "$DEVICE" shell "mkdir -p /sdcard/bass"
adb -s "$DEVICE" push "$SRC/." /sdcard/bass/
adb -s "$DEVICE" shell "chmod 755 /sdcard/bass; chmod 644 /sdcard/bass/*"
```

If Settings still says the local catalog is missing, the store cannot read shared storage on that image. Use the app-files folder instead.

### MDM file push

Have the MDM write the same layout:

```text
/storage/emulated/0/Android/data/com.bliss.systemappsupdater/files/bass-catalog/feature_catalog.yaml
/storage/emulated/0/Android/data/com.bliss.systemappsupdater/files/bass-catalog/com.example.notes_12.apk
/storage/emulated/0/Android/data/com.bliss.systemappsupdater/files/bass-catalog/icon.png
```

or, when the MDM can write shared storage the store can read:

```text
/sdcard/bass/feature_catalog.yaml
/sdcard/bass/com.example.notes_12.apk
```

Keep artifact names identical to `apk_file` / `icon` / screenshot `file` values. After the push, the next catalog refresh merges the local user apps onto the image channel.

### Temporary lab staging

`/data/local/tmp/bass-catalog/` still works for a short adb session. Prefer a persistent folder for fleet use. Temporary staging is searched last, so a later persistent drop replaces it.

## Restrictions

Local catalogs and customer deployment scripts are limited to **user apps**.

Allowed in a local catalog:

- `category: app`
- `delivery: apk`
- `privileged` omitted or `false`
- a normal APK signed with the publisher's own app key
- optional icon and screenshots next to the YAML

Not allowed in a local catalog:

- experience shells
- privileged / system apps
- MDM helper zips and vendor MDM agents
- `delivery: zip` priv-app bundles
- backends or other packages that must land under `/system`, `/system_ext`, or `/product`
- packages that need platform, shared, or media signatures

Those packages ship only on a feature channel for a **custom build**. Pre-baking that channel, or an extra client apps channel, as the image default requires a custom build service agreement and access to the **custom product keys** issued for that client. Those keys sign the client's system apps. They are not published with the catalog, and they are not given out for retail or unmanaged images.

A local YAML cannot grant platform signatures, remount privileges, or a different product channel. If a listing needs those, it belongs on the custom client channel, signed with that client's product keys, not in an MDM drop folder.

Image-default packages stay non-removable. Apps & Features itself cannot be disabled or uninstalled.

## Signing and hosting

- User-app APKs in a local catalog keep the publisher's app signature.
- System packages on a custom client channel are signed with that client's product keys before they are published.
- Private product keys stay on the build side. Do not upload them to the catalog host, MDM, or device storage.
- Publish one signed set per channel: `{channel}/feature_catalog.yaml` plus `{channel}/{package_name}/{package_name}_{version_code}.apk` or `.zip`.

## Related

- [Apps & Features user guide](../UserGuides/apps-and-features.md)
- [Fleet Management](fleet-management.md)
- [Updates and OTA](updates-and-ota.md)
