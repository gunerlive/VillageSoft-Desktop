# VillageSoft Desktop 2.1.0
UI uses the live website exclusively, without the old toolbar or separate native dashboard. Original PDF icon is embedded in both executables and shortcuts. Standard Windows title bar retained for accessibility.

## Build
Upload all files including .github to GitHub. Actions > Build Windows installer > Run workflow. Download and extract the entire artifact. Close the old app and run VillageSoft-Setup.exe. WebView2 Runtime required. Installer creates .lnk shortcuts and removes matching old .url shortcuts.

## Website
Upload website/desktop to the site's document root and place the built installer there. Set web_version in version.json to the actual deployed web revision each time it changes. The app checks every 15 minutes while running and asks before refreshing. Desktop updates open the official download page; no silent installation. Do not publish version.json announcing a new desktop release until its installer is uploaded.

## Limits
Source only; not compiled or tested on Windows here. Online only. No native PDF file association, offline engine, custom title bar or registered Windows uninstaller in this release. Browser file picker/downloads and web drag/drop depend on the existing site and WebView2. External links open in the default browser; external OAuth may need additional integration. No changes to website database.
