### Disable OneDrive File Collaboration

"Use Office applications to sync Office files that I open" was a legacy setting that allowed users to toggle file collaboration on or off, particularly useful for managing multiple OneDrive accounts on a single machine. In current versions of OneDrive, this option is hidden by default and cannot be toggled through the standard settings menu.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/7e0f47de-2418-48b1-99fe-744b060eb2a5" />

In latest onedrive, it should be in advanced settings. But its not showing up.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/f3d71c0c-ca2e-44f2-82e1-85b61ce2f406" />


So, to bring it back, I followed these steps

1. Open PowerShell as an Administrator and execute the following command to terminate all relevant background processes related to onedrive:

   `Get-Process -Name "OneDrive", "OneDrive.Sync.Service", "FileCoAuth", "FileSyncHelper" -ErrorAction SilentlyContinue | Stop-Process -Force`

2. Navigate to the local configuration directory: `%localappdata%\Microsoft\OneDrive\settings`.

3. Locate the `global.ini` file within both the `Business1` and `Personal` subfolders also other folder based on how many accounts you have for onedrive. Open each file with a text editor and update the following setting:

   `CoAuthEnabledUserSetting = false`

4. Save the changes to `global.ini` files.

5. Navigate to the OneDrive installation directory (typically `C:\Program Files\Microsoft OneDrive\xx.xxx.xxxx.xxxx` and then in one of the folders with numbers based on the latest version for example `26.084.0504.0007`).

6. Locate `FileCoAuth.exe` and rename it to `FileCoAuth_bak.exe` to prevent the process from re-initializing.

7. Restart the OneDrive application. The file collaboration setting will now be disabled and visible within the OneDrive settings menu.

This way, the file collaboration can be successfully disabled

<img width="400" alt="image" src="https://github.com/user-attachments/assets/27ae704c-9c06-4d85-a3d9-d3dd2929b7b4" />
