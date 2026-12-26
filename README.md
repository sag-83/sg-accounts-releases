# SG Accounts — downloads

Public distribution point for the **SG Accounts** desktop app (local accounting
for AK Gems / AK Diamonds). The source code lives in a separate private repo.

**Easiest:** open the [download page](https://sag-83.github.io/sg-accounts-releases/).
It picks the right installer for the computer you are on.

## Install (Windows)

1. Open the [latest release](https://github.com/sag-83/sg-accounts-releases/releases/latest).
2. Under **Assets**, download `SG Accounts-Setup-<version>.exe`.
3. Double-click it. If Windows shows "Windows protected your PC" → **More info**
   → **Run anyway** (the app is not code-signed).
4. Your data lives in `%APPDATA%\sg-accounts`, separate from the program.

## Install (Mac with an Apple chip: M1 or newer)

1. Download `SG-Accounts-<version>-mac.dmg` from the latest release.
2. Open it and drag **SG Accounts** into **Applications**.
3. The first time, right-click the app → **Open** → **Open**. (On newer macOS:
   System Settings → Privacy & Security → **Open Anyway**.) If macOS says the app
   is damaged, run in Terminal:
   `xattr -dr com.apple.quarantine "/Applications/SG Accounts.app"`
4. Intel Macs are not supported.

## Updating

The app checks for updates itself on both Windows and Mac. Your books are never
touched by an update. To move books between computers, use **Settings → Backup**
on one and **Restore** on the other.
