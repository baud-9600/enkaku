<img src="screenshots/icon-512.png" width="96" alt="">

# Remote

A Bluetooth remote, keyboard and mouse for a television, media box or computer, and a Wi-Fi remote for Kodi. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 9 or later.

| | | | |
|---|---|---|---|
| ![The remote](screenshots/1-remote.png) | ![Typing on the TV](screenshots/2-keyboard.png) | ![The touchpad](screenshots/3-touchpad.png) | ![Settings](screenshots/4-settings.png) |

## Features

- **Nothing to install:** the other device sees an ordinary Bluetooth remote, keyboard and mouse.
- **Controls:** a d-pad or touchpad, media and channel buttons, and the volume keys.
- **Typing:** two keyboards, for text on the other screen.
- **Kodi over Wi-Fi:** buttons, d-pad and text for any Kodi on your home network.
- **Fewer presses:** mouse, keyboard, more buttons and settings are each one press.
- **Made for E Ink:** black edges, no animation, and a Dark mode switch.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Good to know

- For Kodi, first turn on **Settings › Services › Control › Allow remote control via HTTP** in Kodi.
- Mouse and brightness work over Bluetooth only, not with Kodi.

## Install

Download [enkaku.apk](https://github.com/wanderwildwood/enkaku/releases/latest/download/enkaku.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium). It installs beside BT Remote, not over it.

## Privacy

It talks only to the device you pair over Bluetooth, or to the Kodi you choose on your home Wi-Fi. A Kodi password travels over plain HTTP, so use it on a network you trust. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

This is [BT Remote](https://gitlab.com/Atharok/BtRemote) by Atharok, dressed for E Ink; everything that makes it a good remote is his. Mudita Mindful Design ([MMD](https://github.com/mudita/MMD)) is © Mudita, Apache 2.0. Lato is © Łukasz Dziedzic, SIL Open Font License 1.1. Copyright © wander wildwood, and © Atharok for his parts.

[GPL-3.0-or-later](LICENSE), as BT Remote is. Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
