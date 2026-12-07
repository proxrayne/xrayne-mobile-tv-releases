# XRayne Mobile

**Your connections, in one place.**

XRayne Mobile is an Xray-based VPN client for Android and iOS. Import your
connection details, choose a profile, and connect from an interface that follows
your device's look and feel.

[Download for Android](https://github.com/proxrayne/xrayne-mobile-tv-releases/releases/latest) · [All releases](https://github.com/proxrayne/xrayne-mobile-tv-releases/releases) · [Source code](https://github.com/proxrayne/xrayne-mobile)

## What you can do

- **Connect with Xray.** Start and stop a VPN connection using a configuration
  from your provider or your own server.
- **Add connections your way.** Import supported links and files, paste from the
  clipboard, or scan a QR code. You can also add a subscription to keep a group
  of configurations together.
- **Manage your subscriptions.** Organize configurations and adjust subscription
  update settings.
- **Make it yours.** Configure routing and DNS, choose excluded routes, and edit
  connection profiles.
- **Check your connections.** Run connection tests and view logs when you need
  help troubleshooting.
- **Use your preferred language.** The app supports English, Russian, Spanish,
  and Simplified Chinese, and follows your device's light or dark theme.

XRayne supports share links for VLESS, VMess, Shadowsocks, SOCKS, Trojan, and
Hysteria 2, as well as Xray JSON configurations. Support depends on the specific
link format and its settings. You will need a compatible configuration or
subscription from a provider, or your own server, to connect.

## Download

| Version             | Where to get it                                                                                 | Best for                                  |
| ------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------- |
| Android             | [Latest stable release](https://github.com/proxrayne/xrayne-mobile-tv-releases/releases/latest) | Most users                                |
| Android development | [All releases](https://github.com/proxrayne/xrayne-mobile-tv-releases/releases)                 | Trying pre-release versions of XRayne Dev |
| iOS                 | [All releases](https://github.com/proxrayne/xrayne-mobile-tv-releases/releases)                 | Check release assets for availability     |

### Which Android file should I choose?

Open the release page and look under **Assets**:

| File               | Device                                              |
| ------------------ | --------------------------------------------------- |
| `XRayne.apk`       | Android devices with 32-bit ARM or ARM64 processors |
| `XRayne-arm64.apk` | Devices with a 64-bit ARM processor                 |
| `XRayne-x86.apk`   | x86 or x86_64 devices and emulators                 |

Development pre-releases use the same names with `XRayne-dev` in place of
`XRayne`. If you are unsure which file to use, check your device's processor
architecture. The Android core targets Android 7.0 and later; check the release
notes for the requirements of the specific build.

## Get started on Android

1. Open the [latest stable release](https://github.com/proxrayne/xrayne-mobile-tv-releases/releases/latest)
   and download the APK that matches your device.
2. Open the downloaded file and follow the Android installation prompts. You may
   need to allow your browser or file manager to install apps from this source.
3. Open XRayne and add a configuration or subscription using a link, QR code,
   clipboard, or file.
4. Select a configuration and connect. Approve the system VPN permission when
   Android asks for it.

Android can check for app updates from within XRayne. You choose when to download
and install an update. Stable XRayne and the pre-release XRayne Dev are separate
apps and follow their respective update channels.

## Platform availability

XRayne Mobile is built for Android and iOS. Available downloads and platform
requirements can vary by release. For iOS, check the release assets and notes;
the source can also be built on a Mac. Web is not supported. Features and system
integrations may vary between platforms.

## More information

Visit the [source repository](https://github.com/proxrayne/xrayne-mobile) for
development instructions and technical documentation.
