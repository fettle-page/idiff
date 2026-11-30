# TightVNC 2.8.91.0

## TightVNC 2.8.91.0: installed

- ⚠ Adds 1 background service: TightVNC Server \(starts with Windows\) \(full system rights\)
- ⚠ Starts with Windows
- ⚠ Allows incoming connections for tvnserver.exe
- ✓ No drivers
- · Files in Program Files \(3 MB\)
- · Files in ProgramData
- · Adds a Start menu entry
- · 4 Windows background changes hidden \(listed below\)

### Hidden: Windows background changes

- · Changed scheduled task "PrintJobCleanupTask"
- · Added folder "AppData\\Local\\Mozilla"
- · Added folder "AppData\\Roaming\\Mozilla"
- · Added store app "Windows Package Manager Source \(winget\) V2"

## After uninstall

### TightVNC 2.8.91.0: after uninstall, 1 leftover

- ✗ Folder "ProgramData\\TightVNC2-Logs" is still there \(empty\)

## How this was made

Installed silently with winget on a fresh GitHub Actions runner (win25-vs2026 20261123.321.1) by idiff 1.1.0 on 2026-11-30, then uninstalled silently. The app itself was never started. [Workflow run](https://github.com/fettle-page/idiff/actions/runs/46427023427). idiff only reads; see the README for how it decides what belongs to the app.

[How idiff decides what's the app's](../../README.md#how-it-decides-whats-the-apps)

## Older versions

- [2.8.89.0](2.8.89.0.md) (2026-11-04)
