# VillageSoft Desktop 1.0.0
Source project only; Windows build not executed in this environment.
1. Upload App, Setup, .github to a GitHub repository (including hidden .github).
2. Actions > Build Windows installer > Run workflow. Download artifact and extract VillageSoft-Setup.exe.
3. Upload website/desktop directory to the web root and place the built EXE inside desktop/.
4. Increment web_version in desktop/version.json after each website deployment. The app checks every 15 minutes and offers reload, never forces reload. Desktop version changes show a notice; click Check updates to open official download page. Update desktop version in App/Program.cs and App/App.csproj before rebuilding.
5. Install WebView2 Evergreen Runtime if missing. Close running app before reinstalling. No admin privileges required. Internet required. Google OAuth popups open in browser and may not share sessions; test PDF downloads and login on Windows before distribution.
6. Installer is unsigned. SmartScreen may warn. Uninstall manually by closing app and removing %LOCALAPPDATA%/VillageSoft/App and VillageSoft PDF Studio.url shortcuts from Desktop and Start Menu. WebData can be retained or deleted separately (deleting removes drafts and sessions).
No automatic executable download or execution. No database credentials in desktop app.


## V1.0.1 installer repair
Replace the repository source including hidden .github folder. Run Build Windows installer. Download and extract the entire artifact, then run VillageSoft-Setup.exe. The workflow checks that the setup window appears before uploading. If startup fails, check Windows Event Viewer and %TEMP%\VillageSoft-Setup-error.log (if managed code started). WebView2 must be installed before continuing. Publish the website version manifest only after testing the new EXE.
