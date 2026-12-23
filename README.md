# Aster downloads

Aster is a desktop browser that you and your AI agents share.

**[Download the newest version](https://github.com/Priyank911/Aster-releases/releases/latest)**

| System | File |
|---|---|
| Windows 10 and 11 | `Aster-Setup-<version>.exe` |
| Ubuntu, Debian, Mint | `Aster-<version>.deb` |
| Other Linux | `Aster-<version>.AppImage` |

## Install

**Windows:** open the file. It needs no administrator rights. Aster is not signed yet, so Windows shows "Windows protected your PC" the first time. Press **More info**, then **Run anyway**.

**Ubuntu, Debian, Mint:** in the folder with the file, run:

```sh
sudo apt install ./Aster-<version>.deb
```

**Other Linux:** allow the AppImage to run as a program in its properties, then open it. On Ubuntu use the `.deb`: Ubuntu does not let an AppImage use the browser's security sandbox.

## Update

Aster tells you when there is a new version. You can also look in **Settings**, **Updates**.

## Your data

Aster keeps your data in the `.aster` folder in your home folder. Updating or uninstalling does not delete it. To look for updates, Aster asks GitHub for the newest version number a few times a day.
