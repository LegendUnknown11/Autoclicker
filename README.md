# Autoclicker for Windows

Clicks the mouse for you at the interval you set.

**[Download the latest installer](https://github.com/LegendUnknown11/Autoclicker/releases/latest/download/AutoclickerSetup.exe)** (about 25 MB)

## Install

1. Download and run **AutoclickerSetup.exe**.
2. Windows may warn about an unknown publisher, because the installer has no Authenticode signature. Only continue if you downloaded it from this page.

## Use

1. Set the click interval.
2. Press **F6** to start clicking. Press it again to stop.
3. Press **F7** to save the cursor position.

Both shortcuts can be changed in the app. Open **Options** for the click type, repeat count, cursor position and interval randomization.

Closing the window keeps Autoclicker running in the notification area, next to the clock.

## Update

Installed copies check for updates every day. To check yourself, choose **Check for updates** in the notification-area menu or under **Options** (**Advanced** before version 1.2.2), then **Install and restart**.

The app waits for clicking to stop before it installs, and checks each update's release signature.

## Check your download

Each [release](https://github.com/LegendUnknown11/Autoclicker/releases) lists the SHA-256 of its files. To compare, run this in PowerShell from the download folder:

```powershell
Get-FileHash .\AutoclickerSetup.exe -Algorithm SHA256
```

[Release notes and previous versions](https://github.com/LegendUnknown11/Autoclicker/releases)
