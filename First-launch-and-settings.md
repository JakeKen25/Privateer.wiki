> Documentation checked against development **0.9.8.1**, October 7, 2026. [Versions and feature status](https://github.com/JakeKen25/Privateer/wiki/Versions-and-feature-status).

**First Run Configuration** appears before initial setup is complete. Confirm the following locations and backup options.

- **Rule the Waves 3 location:** the game installation folder containing `Data`. A typical Steam location is `C:\Program Files (x86)\Steam\steamapps\common\Rule the Waves 3`.
- **Save game location:** the parent `Save` folder containing `Game1`, `Game2`, and the other slots. A typical location is `C:\Users\<name>\Documents\My Games\Rule the Waves 3\Save`.
- **Create backups:** enabled by default. This controls whether an in-place save retains a complete copy of the original campaign folder.
- **Backup location:** optional. Leave it blank to retain backups beside the original save folder, or choose a separate directory. Turning backups off disables the location controls.

Privateer checks the standard Steam installation and current user's Documents save locations. It fills a field only when the standard folder exists; use **Browse** for other drives, Steam libraries, or custom locations.

Select **Save configuration** to finish setup. **Skip for now** postpones it, so the dialog may appear again on the next launch.

Open **Settings** at the bottom right of the main window to change these preferences later. In Settings, **Apply** saves preferences immediately; **Cancel** leaves them unchanged. These preferences are separate from campaign edits.

<img width="631" height="365" alt="image" src="https://github.com/user-attachments/assets/3e1c9f00-960f-4564-9fde-754ad85576cf" />

## Dark mode

In development **0.9.8.1**, enable **Dark mode** in Settings and choose **Apply**. The theme changes immediately and is remembered on the next launch. Clear the checkbox and Apply to return to light mode, the default. Cancel leaves the theme unchanged.

The main window, managers, text areas, menus, and striped tables use the selected theme. Windows-owned file pickers, message dialogs, and title bars may follow the Windows theme instead. This preference does not change game saves.

---
[Home](https://github.com/JakeKen25/Privateer/wiki/Home) · [Troubleshooting and current limits](https://github.com/JakeKen25/Privateer/wiki/Troubleshooting-and-current-limits)
