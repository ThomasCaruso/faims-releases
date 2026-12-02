# FAIMS for Windows

FAIMS helps students find internships, prepare application drafts and keep track of next steps. The workspace stays on your computer.

## Install

1. Download the Windows ZIP from [Releases](https://github.com/ThomasCaruso/faims-releases/releases).
2. Extract the whole ZIP and open **Install FAIMS**. Then choose **Find internships first** in your browser.
3. To open it later, search for **FAIMS** in the Windows Start menu.

This is an unsigned Windows preview. Use the download from this repository and contact the person who sent you FAIMS if Windows blocks it. Email and Claude are optional.

## Updates

FAIMS checks for updates while it is running. When a verified update is ready, choose **Restart to update**. The previous version remains available in settings if you need to switch back.

If you already installed the original Windows preview, quit FAIMS from the notification area near the clock. Open Windows PowerShell and run this line once to open the preview with its update feed.

```powershell
$env:FAIMS_UPDATE_FEED = 'https://raw.githubusercontent.com/ThomasCaruso/faims-releases/main/update-manifest.json'; Start-Process (Join-Path $env:LOCALAPPDATA 'FAIMS/app/FAIMS.exe')
```

In FAIMS, choose **Settings → Check for updates → Download update → Restart to update**. Later versions check automatically. To reopen the updated app, use the FAIMS icon near the clock or pin the installed FAIMS app to your taskbar when it opens.
