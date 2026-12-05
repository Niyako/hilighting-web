# HiLighting Web

**▶ Live: https://niyako.github.io/hilighting-web/**

A browser-based controller for Bluetooth LED strips sold with the **HiLighting** app, using Web Bluetooth. No install, no account, and no app demanding your location.

## Features

- power on/off, colour, brightness (15 levels)
- **colour correction**: gamma, white balance and channel order (RGB/GRB/…), so colours stop looking washed out and white stops looking blue
- **black level**: lit channels never drop below a set minimum, so dark shades don't step or flicker off
- **smooth transitions** between your own colours, with presets (sunset, ocean, rainbow, fireplace, neon), in two modes: *blend* (colour into colour) or *through dark* (fade out, fade in the next colour)
- **music mode**: reacts to audio from your computer (screen/tab share with audio) or the microphone, with three modes: *pulse* (brightness follows the bass), *beat* (each beat switches colour) and *spectrum* (bass/mids/highs drive red/green/blue)
- the controller's 10 built-in effects with speed control
- settings are remembered in the browser

## Usage

1. Close the HiLighting app on your phone. The strip accepts only one connection at a time.
2. Open the [live page](https://niyako.github.io/hilighting-web/) (or `index.html`) in **Chrome** or **Edge** (Windows, macOS, Android).
3. Click **Połącz z taśmą** (Connect) and pick the device from the list. It usually has a cryptic name such as `L7161`.

Firefox and Safari are not supported, and no browser on iPhone supports Web Bluetooth.

**"Web Bluetooth API globally disabled" error:** enable the flag in your browser and restart it.
- Brave: `brave://flags/#brave-web-bluetooth-api`
- Chrome/Edge on Linux: `chrome://flags/#enable-experimental-web-platform-features`

## Limitations

- A plain (non-addressable) RGB strip shows one colour along its whole length, so per-LED gradients aren't possible.
- Smooth transitions are computed in the browser, so the page has to stay open. It can sit in a background tab or a minimised window (timing runs in a Web Worker to avoid background-tab throttling).
- The interface is currently in Polish.

- Music mode captures system audio on Windows and ChromeOS; on macOS and Linux Chrome can only share audio from a browser tab, so use the microphone for other apps.

## Protocol

The controller exposes a Nordic UART service (`6e400001-b5a3-f393-e0a9-e50e24dcca9e`). Commands are written to the `6e400002-…` characteristic.

| Function | Bytes (hex) |
|---|---|
| Power on / off | `55 01 02 01` / `55 01 02 00` |
| RGB colour | `55 07 01 RR GG BB` |
| Brightness (1–15) | `55 03 01 FF NN` |
| Effect (0–9) | `55 04 01 NN` |
| Effect speed (0–255) | `55 04 04 SS` |

The protocol was reverse-engineered by [8none1/hilighting_homeassistant](https://github.com/8none1/hilighting_homeassistant). Thanks!

## License

MIT
