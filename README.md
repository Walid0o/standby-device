# Standby Device

Turns an old iPhone into a desk or bedside display. It's one web page that runs full-screen from the home screen.

- **Clock:** big time, date, greeting and live weather. Tap the time to switch 12h/24h.
- **Focus:** Pomodoro timer (25/50/15 min) with automatic breaks and a daily round count.
- **Tasks:** a small to-do list for today, saved on the device.
- **Night:** dim red clock for the bedside. Tap to change brightness.

Weather comes from [Open-Meteo](https://open-meteo.com) (free, no API key). It uses the phone's location if you allow it, and falls back to Amman otherwise.

## Setup

1. Push this folder to a GitHub repo, then turn on **Settings → Pages → Deploy from branch → main / root**.
2. On the iPhone, open `https://<username>.github.io/standby-device/` in Safari.
3. Tap **Share → Add to Home Screen** and launch it from the icon.
4. Set **Settings → Display & Brightness → Auto-Lock → Never**, plug it in, and put it on a stand in landscape.

To change the greeting name, edit `const NAME` near the top of the script in `index.html`.

Built for an iPhone XS. Works on any phone or tablet.
