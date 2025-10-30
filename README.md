# VSCode Share

## Table of Contents

- [Overview](#overview)
- [Create Backup Directory](#-create-backup-directory)
- [Export Extensions, Settings and Preferences](#-export-extensions-settings-and-preferences)
- [Restore Extensions, Settings and Preferences](#-restore-extensions-settings-and-preferences)
- [Note](#note)

## Overview

This Note provides a way to share your Visual Studio Code setup, including your installed extensions and settings.

## 📦 Create Backup Directory

Before exporting your extensions and settings, create a backup directory to store the exported files:

```bash
mkdir -p ./vscode-backup
```

## 🧩 Export Extensions, Settings and Preferences

To export a list of the installed VSCode extensions :

```bash
code --list-extensions > ./vscode-backup/vscode-extensions.txt
```

To export your VSCode settings and preferences :

```bash
cp ~/.config/Code/User/{settings.json,keybindings.json} ./vscode-backup/
```

## ✅ Restore Extensions, Settings and Preferences

To restore the VSCode extensions from the exported list :

```bash
cat ./vscode-backup/vscode-extensions.txt | xargs -n 1 code --install-extension
```

To restore your VSCode settings and preferences :

```bash
cp ./vscode-backup/{settings.json,keybindings.json} ~/.config/Code/User/
```

## ⚠️ Note

Make sure to `restart` VSCode after restoring settings and extensions to apply the changes.
