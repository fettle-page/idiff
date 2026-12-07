# Dropbox 281.4.5455

## Dropbox 281.4.5455: installed

- ⚠ Adds 4 background services: DbxSvc, Dropbox Elevation Service \(DropboxElevationService\), DropboxUpdater InternalService 123.0.6299.152 \(DropboxUpdaterInternalService123.0.6299.152\), DropboxUpdater Service 123.0.6299.152 \(DropboxUpdaterService123.0.6299.152\) \(starts with Windows\) \(full system rights\)
- ⚠ 1 scheduled task: runs an updater at sign-in, as SYSTEM
- ⚠ Starts with Windows
- ⚠ Allows incoming connections for dropbox.exe
- ✓ No drivers
- · Adds right-click menu entries
- · Opens dropbox-client:// links
- · Files in Program Files \(668 MB\)
- · Adds a Start menu entry
- · 2 Windows background changes hidden \(listed below\)

### Hidden: Windows background changes

- · Changed service "BITS"
- · Added store app "Windows Package Manager Source \(winget\) V2"

## After uninstall

### Dropbox 281.4.5455: after uninstall, 6 leftovers

- ✗ Service "DropboxUpdater InternalService 123.0.6299.152 \(DropboxUpdaterInternalService123.0.6299.152\)" is still there
- ✗ Service "DropboxUpdater Service 123.0.6299.152 \(DropboxUpdaterService123.0.6299.152\)" is still there
- ✗ Scheduled task "DropboxUpdaterTaskSystem123.0.6299.152{9526DAEE-8820-4243-B2AA-24ABFB2B3AE7}" is still there
- ✗ 12 MB in Program Files \(x86\)\\Dropbox
- ✗ 6 MB in Program Files\\Dropbox
- ✗ Store app "Dropbox" is still there

## Changed since the previous version

- \+ Adds 4 background services: DbxSvc, Dropbox Elevation Service \(DropboxElevationService\), DropboxUpdater InternalService 123.0.6299.152 \(DropboxUpdaterInternalService123.0.6299.152\), DropboxUpdater Service 123.0.6299.152 \(DropboxUpdaterService123.0.6299.152\) \(starts with Windows\) \(full system rights\)
- \+ Files in Program Files \(668 MB\)
- \- Adds 4 background services: DbxSvc, Dropbox Elevation Service \(DropboxElevationService\), DropboxUpdater InternalService 123.0.6299.117 \(DropboxUpdaterInternalService123.0.6299.117\), DropboxUpdater Service 123.0.6299.117 \(DropboxUpdaterService123.0.6299.117\) \(starts with Windows\) \(full system rights\)
- \- Files in Program Files \(641 MB\)

## How this was made

Installed silently with winget on a fresh GitHub Actions runner (win25-vs2026 20261129.326.1) by idiff 1.1.0 on 2026-12-07, then uninstalled silently. The app itself was never started. [Workflow run](https://github.com/fettle-page/idiff/actions/runs/47825829550). idiff only reads; see the README for how it decides what belongs to the app.

[How idiff decides what's the app's](../../README.md#how-it-decides-whats-the-apps)

## Older versions

- [270.4.3312](270.4.3312.md) (2026-11-04)
- [262.4.3183](262.4.3183.md) (2026-10-15)
