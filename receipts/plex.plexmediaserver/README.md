# Plex Media Server 1.43.6.11212

## Plex Media Server 1.43.6.11212: installed

- ⚠ Adds 1 background service: Plex Update Service \(starts with Windows\) \(full system rights\)
- ⚠ Allows incoming connections for plexscripthost.exe, plex dlna server.exe, plex media server.exe, plex tuner service.exe
- ✓ No drivers
- · Files in Program Files \(223 MB\)
- · Files in your user folder \(3 MB\)
- · Adds a Start menu entry
- · 6 Windows background changes hidden \(listed below\)

### Hidden: Windows background changes

- · Changed service "BITS"
- · Changed service "PcaSvc"
- · Added folder "AppData\\Local\\PeerDistRepub"
- · Added folder "AppData\\Local\\Programs"
- · Added folder "AppData\\Local\\Programs\\Common"
- · Added store app "Windows Package Manager Source \(winget\) V2"

## After uninstall

### Plex Media Server 1.43.6.11212: after uninstall, 2 leftovers

- ✗ Folder "Program Files\\Plex" is still there \(empty\)
- ✗ 4 MB in AppData\\Local\\Plex Media Server

## Changed since the previous version

- \+ Allows incoming connections for plexscripthost.exe, plex dlna server.exe, plex media server.exe, plex tuner service.exe
- \+ Files in Program Files \(223 MB\)
- \- Allows incoming connections for plexscripthost.exe, plex media server.exe, plex dlna server.exe, plex tuner service.exe
- \- Files in Program Files \(227 MB\)

## How this was made

Installed silently with winget on a fresh GitHub Actions runner (win25-vs2026 20261129.326.1) by idiff 1.1.0 on 2026-12-07, then uninstalled silently. The app itself was never started. [Workflow run](https://github.com/fettle-page/idiff/actions/runs/47825829550). idiff only reads; see the README for how it decides what belongs to the app.

[How idiff decides what's the app's](../../README.md#how-it-decides-whats-the-apps)

## Older versions

- [1.43.5.11079](1.43.5.11079.md) (2026-11-04)
