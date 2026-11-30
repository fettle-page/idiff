# TeamViewer 15.83.7.0

## TeamViewer 15.83.7.0: installed

- ⚠ Adds 1 background service: TeamViewer \(starts with Windows\) \(full system rights\)
- ⚠ Allows incoming connections for teamviewer.exe, teamviewer\_service.exe
- ✓ No drivers
- · Opens blizzv1://, teamviewer10://, teamviewer8://, teamviewerapi://, tvassign1://, tvchat1://, tvcontrol1://, tvfiletransfer1://, tvjoinv8://, tvoneweblogin://, tvpresent1://, tvsendfile1://, tvsqcustomer1://, tvsqsupport1://, tvvideocall1://, tvvpn1:// links
- · Files in Program Files \(218 MB\)
- · Files in your user folder \(4 MB\)
- · Adds a desktop shortcut
- · Adds a Start menu entry
- · 4 Windows background changes hidden \(listed below\)

### Hidden: Windows background changes

- · Changed scheduled task "PrintJobCleanupTask"
- · Added folder "AppData\\Local\\Mozilla"
- · Added folder "AppData\\Roaming\\Mozilla"
- · Added store app "Windows Package Manager Source \(winget\) V2"

## After uninstall

### TeamViewer 15.83.7.0: after uninstall, 2 leftovers

- ✗ 58 KB in Program Files\\TeamViewer
- ✗ 4 MB in AppData\\Local\\TeamViewer

## Changed since the previous version

- \+ Allows incoming connections for teamviewer.exe, teamviewer\_service.exe
- \- Allows incoming connections for teamviewer\_service.exe, teamviewer.exe

## How this was made

Installed silently with winget on a fresh GitHub Actions runner (win25-vs2026 20261123.321.1) by idiff 1.1.0 on 2026-11-30, then uninstalled silently. The app itself was never started. [Workflow run](https://github.com/fettle-page/idiff/actions/runs/46427023427). idiff only reads; see the README for how it decides what belongs to the app.

[How idiff decides what's the app's](../../README.md#how-it-decides-whats-the-apps)

## Older versions

- [15.83.5.0](15.83.5.0.md) (2026-11-04)
- [15.82.6.0](15.82.6.0.md) (2026-10-15)
