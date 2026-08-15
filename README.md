# Feint for Mac

A Mac-controlled GPS location simulator for Android, built by [The Devs Tools](https://github.com/AbdullahDev0). Pairs with the [Feint Android companion app](https://github.com/AbdullahDev0/Feint---Android-App) to simulate device location for development and QA — no root required.

This repo hosts **binary releases only** — no source code.

## Install

1. Download the latest `Feint.dmg` from [Releases](../../releases/latest).
2. Open it, drag **Feint** into **Applications**.
3. **First launch only**: this build isn't notarized by Apple yet, so macOS Gatekeeper will block it as "unidentified developer." Either:
   - Right-click (or Control-click) **Feint.app** → **Open** → confirm **Open** in the dialog, or
   - Run `xattr -cr /Applications/Feint.app` in Terminal once.

   After that first launch, it opens normally.

You'll also need the [Feint Android app](https://github.com/AbdullahDev0/Feint---Android-App) installed on the phone you want to control.

## What it does

- Set a device's simulated location by map click, address search, or exact coordinates
- Plan multi-stop routes that snap to real roads, then drive them at a configurable speed — with the vehicle's live position tracked back on the map as it moves
- Movement simulation: GPS jitter, update interval, accuracy/altitude, vehicle type & speed — set per-device or overridden per-route
- Optional Google Maps / Mapbox integration for routing and search, free OSRM/Apple defaults otherwise
- Works over USB or wireless pairing (QR code or automatic discovery on the same Wi-Fi network)
- 12-language UI

## Requirements

- macOS (Apple Silicon)
- An Android device (6.0+) with the Feint companion app installed
