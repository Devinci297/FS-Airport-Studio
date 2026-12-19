# FS AIrport Studio

A Windows desktop editor for Microsoft Flight Simulator 2024 airports. Create layouts, edit ground markings, place buildings and equipment, and prepare scenery for the simulator.

**[Download the latest Windows installer](https://github.com/Devinci297/FS-Airport-Studio/releases/latest)** · [All releases](https://github.com/Devinci297/FS-Airport-Studio/releases)

## Get started

1. Download the file ending in `-win-x64.exe` from the release page. This preview has no Windows publisher signature. To check the file, run `Get-FileHash .\FS-Airport-Studio-*-win-x64.exe` in PowerShell in your download folder and compare the SHA-256 with the release.
2. Run setup under your Windows account. Choose your shortcuts and whether to add Studio to **Open with**. No administrator access is needed.
3. Start Studio. Use **Ctrl+N** to create an airport or **Ctrl+O** to open a project. Store your airports outside the installation folder.

Windows 10 x64 build 19041 or newer, .NET Framework 4.8 and OpenGL 3.3 graphics are required. The MSFS 2024 SDK is needed to compile simulator scenery. Blender, the simulator and provider accounts are separate integrations.

## Updates

Once a day at startup, Studio checks GitHub for a new release. Choose **Download update** to get the verified installer or **Later** to keep working. Save your project and close Studio when setup asks. If you prefer manual updates, turn off **Tools → Check daily at startup**. Use **Tools → Check for updates** or the Start menu shortcut anytime.

Update checks request release metadata from GitHub over HTTPS. They do not upload airport data. The updater checks a signed version, size and SHA-256 before starting setup. GitHub's automatic source archives contain this download guide only.

Run the installer again to repair Studio. To roll back, uninstall through Windows Settings, install a previous version, and use a compatible project backup. Back up your project folders before upgrading. Uninstall leaves projects and settings in place.
