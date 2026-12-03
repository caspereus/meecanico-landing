<img src="public/logo.png" alt="Meecanico logo" width="96">

# Meecanico

**Your Mac keyboard, finally mechanical.**

Meecanico is a free macOS menu bar app that plays mechanical switch sounds as you type, in every app.

**[Download Meecanico 1.0.0](public/releases/Meecanico-1.0.0.dmg)** · Apple Silicon · macOS 26.3 or later

## Why Meecanico

- **19 switch profiles:** Holy Panda, MX Blue, Tealios and more, with preview.
- **Spatial audio:** each key sounds positioned on a real board.
- **Lives in your menu bar:** change profiles, adjust volume or mute in a click.
- **Global hotkeys:** toggle sounds and switch profiles without leaving your work.
- **Typing speed visualizer:** optional live WPM and KPM.

## Private by design

Meecanico reads key codes only, never the text you type. No keystroke logging, no network access, no analytics in the app.

## Get started

1. Download the DMG and drag Meecanico into Applications.
2. Open it. If macOS blocks it, go to **System Settings → Privacy & Security** and choose **Open Anyway**.
3. Allow **Input Monitoring** when asked. The app needs it to hear your key presses.
4. Pick a switch from the menu bar and start typing.

## About this repository

This is the source of the Meecanico website, including a browser typing playground. The source of the macOS app is not included.

```bash
git clone https://github.com/caspereus/meecanico-landing.git
cd meecanico-landing
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000). Requires Node.js 20 or later. Built with Next.js, React and Tailwind CSS.

## Contact

[hello@meecanico.app](mailto:hello@meecanico.app)

Copyright © 2026 Meecanico.
