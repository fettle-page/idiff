# Tailscale 1.106.4

## Tailscale 1.106.4: installed

- ⚠ Adds 1 background service: Tailscale \(starts with Windows\) \(full system rights\)
- ⚠ Starts with Windows
- ⚠ Allows incoming connections for tailscaled.exe
- ✓ No drivers
- · Opens tailscale:// links
- · Adds to PATH: C:\\Program Files\\Tailscale\\
- · Files in Program Files \(98 MB\)
- · Files in ProgramData \(5 KB\)
- · Files in your user folder \(1 KB\)
- · Adds a Start menu entry
- · 3 Windows background changes hidden \(listed below\)

### Also changed while installing \(couldn't tell if it was this app\)

- · Added driver "wintun"
- · Added store app "Windows App Runtime DDLM 2.6.5.0-x6"
- · Added store app "Windows App Runtime DDLM 2.6.5.0-x8"
- · Added store app "WinAppRuntime.Main.2"
- · Added store app "WinAppRuntime.Singleton"

### Hidden: Windows background changes

- · Changed service "BITS"
- · Changed service "PcaSvc"
- · Added store app "Windows Package Manager Source \(winget\) V2"

## After uninstall

### Tailscale 1.106.4: after uninstall, 3 leftovers

- ✗ Firewall rule "Tailscale-Process" is still there
- ✗ 32 KB in ProgramData\\Tailscale
- ✗ 2 KB in AppData\\Local\\Tailscale

## Changed since the previous version

- \+ Files in Program Files \(98 MB\)
- \- Files in Program Files \(71 MB\)

## How this was made

Installed silently with winget on a fresh GitHub Actions runner (win25-vs2026 20261129.326.1) by idiff 1.1.0 on 2026-12-07, then uninstalled silently. The app itself was never started. [Workflow run](https://github.com/fettle-page/idiff/actions/runs/47825829550). idiff only reads; see the README for how it decides what belongs to the app.

[How idiff decides what's the app's](../../README.md#how-it-decides-whats-the-apps)

## Older versions

- [1.104.5](1.104.5.md) (2026-11-04)
