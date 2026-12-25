# Pulse — SideStore / AltStore source

Public auto-update source for Pulse (`app.noop.gym.local.noop`). The app source code lives in a separate private repository.

**Source URL**

```
https://raw.githubusercontent.com/0xFloppyFish/pulse-dist/main/source.json
```

## Install (first time)

1. Install [SideStore](https://sidestore.io) or [AltStore](https://altstore.io) on your iPhone.
2. Open the app and go to **My Apps → + (top right) → Add Source**.
3. Paste the source URL above and tap **Add**.
4. Find **Pulse** and tap **FREE / Install** to sideload it.

## Auto-updates

With the source added, SideStore/AltStore checks it on refresh. When a new Pulse version is available, the app shows an **Update** badge — tap it to install the new build in place.

## Notes

- Bundle ID stays `app.noop.gym.local.noop`, so updates install in place and keep your data.
- Requires iOS 17.0 or later.
- Sideloading with a free Apple ID may require refreshing the app every 7 days in SideStore/AltStore.
- Current release: **12.4.0** (build 442), iOS 17.0+.
- SideStore compares the marketing version (`12.4.0`), so future updates must bump the version string, not just the build number.
