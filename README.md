# Nag

Nag is a tiny macOS app for notifications that stay on screen. Launch it, type a title, press Return, and Nag posts a native notification that waits until you close it. Then Nag quits. More at [magia-practica.github.io/nag](https://magia-practica.github.io/nag/).

## Requirements

macOS 26 Tahoe or later.

## Install

**Download:** grab the latest `Nag-<version>.dmg` from the [Releases page](https://github.com/magia-practica/nag/releases/latest), open it, and drag Nag to your Applications folder. It is signed and notarized by Apple.

**Homebrew:**

```sh
brew install --cask magia-practica/tap/nag
```

Update with `brew upgrade --cask nag`.

## First run

1. Launch Nag and click **Allow** when macOS asks about notifications.
2. Open **System Settings → Notifications → Nag** and set the alert style to **Alerts**. With Banners, notifications disappear after a few seconds. Nag shows a hint with an **Open Settings** button until you do.

## Using it

- **Return** sends and **Esc** cancels. Title is required.
- In the Message field, **Option-Return** inserts a newline.
- Clicking a delivered nag opens a fresh Nag window.
- From a launcher or script: `open -a Nag`. In Alfred, use a keyword trigger connected to a **Launch Apps** action that targets `Nag.app`.

## Privacy

Nag makes no network connections and has no analytics or crash reporting. Your nags go straight to macOS Notification Center.

## Uninstall

Delete Nag from your Applications folder. If you installed with Homebrew, run:

```sh
brew uninstall --cask nag
```

## Support

Questions, bugs or ideas? Please open an issue on this repository's [Issues](https://github.com/magia-practica/nag/issues) page.
