# <img src="docs/assets/unren-ui.png" width="44" height="44" alt="" align="absmiddle"> UnRen UI

[![Portable](docs/assets/badges/portable.svg)](https://github.com/cvostorg/UnRenUI/releases/latest) [![v0.7.6](docs/assets/badges/version.svg)](https://github.com/cvostorg/UnRenUI/releases/latest) [![Ren'Py](docs/assets/badges/renpy.svg)](https://github.com/cvostorg/UnRenUI/releases/latest) [![Rust](docs/assets/badges/rust.svg)](https://github.com/cvostorg/UnRenUI/releases/latest) [![Windows x64](docs/assets/badges/windows.svg)](https://github.com/cvostorg/UnRenUI/releases/latest)

**English** · [Русский](docs/README.ru.md)

UnRen UI is a portable Windows app for Ren’Py projects, built with **Rust**. Extract artwork, turn compiled scripts into readable text, build an RPA archive or customize dialogue and controls. History shows what changed in each project, and checkpoints let you undo extraction and decompilation.

[Download for Windows x64](https://github.com/cvostorg/UnRenUI/releases/latest) · [User guide](docs/GUIDE.en.md) · [What’s new](docs/CHANGELOG.md)

> ⚠️ Share UnRen UI using the [release link](https://github.com/cvostorg/UnRenUI/releases) to avoid sending anyone the settings, activity history and game folder paths stored in your copy of the app.

[![Lunar Harbor project tree with archive and script statuses](docs/assets/screenshots/en/project.png)](docs/assets/screenshots/en/project.png)

*The screenshots use a fictional project called Lunar Harbor. Click any image to view it at full size.*

## What would you like to do?

| Your goal | Where to start |
| --- | --- |
| Look through the artwork without changing the game | Choose **Extract to a separate folder**. All the original game files stay untouched. |
| Read a scene | If you only have a compiled RPYC script, choose **Decompile** and open the resulting RPY file in a text editor. |
| Share game files | Create an RPA archive from the files and folders you want to share. Review the contents before you build it. |
| Try a different look for dialogue | Set the outline color and width in **Game options**. |
| Pick up where you left off | Open **History** to return to a project or see exactly which files an action created. |

A **checkpoint** lets you remove unchanged files created by an operation. A **backup** keeps a separate copy of the original. You can use either or both. [See how to undo changes](docs/GUIDE.en.md#undo-changes).

## Try it in a minute

1. On the [release page](https://github.com/cvostorg/UnRenUI/releases/latest), open **Assets** and download **UnRenUI-0.7.6-x64.zip**.
2. Extract the whole ZIP to a writable folder outside the game. Launch **UnRenUI**. No installation is needed.
3. Close the game and drag its folder or the `game` subfolder into UnRen UI.
4. To get started, select one archive from the list and extract it to a separate folder.

Before changing any game files, back up your project and saves. Only work with trusted projects you have permission to use.

## More screenshots

| Game options | Quick commands |
| :---: | :---: |
| [![All seven game options with Hide interface and Transparent dialogue installed](docs/assets/screenshots/en/options.png)](docs/assets/screenshots/en/options.png) | [![Three shortcuts for processing files and applying game options](docs/assets/screenshots/en/quick.png)](docs/assets/screenshots/en/quick.png) |
| **Activity history** | **Settings** |
| [![Activity history showing extraction, checkpoint recovery and decompilation](docs/assets/screenshots/en/history.png)](docs/assets/screenshots/en/history.png) | [![Appearance, project and backup settings](docs/assets/screenshots/en/settings.png)](docs/assets/screenshots/en/settings.png) |

## Keep your work when updating

Close UnRen UI and extract the new release into the same folder. Keep `UnRen.ui` with your settings and history, along with your backups and translations. On first launch, the app moves older settings, history and the multilingual translation file into `UnRen.ui`.

`UnRen.lang` is optional. You can delete it if you only use the built-in English and Russian translations.

## Optional download check

Before extracting the archive, you can use [7-Zip](https://www.7-zip.org/) to compare the download with the published SHA-256 checksum. There’s no need to compare long strings by hand.

1. Download `UnRenUI-0.7.6-x64.zip` and `UnRenUI-0.7.6-x64.zip.sha256` from **Assets** on the same release page. Keep both files in the same folder with their original names.
2. Open that folder in **7-Zip File Manager**.
3. Select **the file ending in `.sha256`** and click **Test** on the toolbar. 7-Zip finds the ZIP and compares its SHA-256 checksum with the published checksum.

**Everything is Ok** means the checksums match. If 7-Zip can’t find the archive, check both filenames and their location. If the checksums differ, leave the archive unopened and download both files again from the [release page](https://github.com/cvostorg/UnRenUI/releases/latest).

### Check without installing 7-Zip

Open PowerShell in the folder with both files and paste these lines together.

```powershell
$zip = 'UnRenUI-0.7.6-x64.zip'
$expected = ((Get-Content -LiteralPath "$zip.sha256" -Raw -ErrorAction Stop).Trim() -split '\s+')[0]
(Get-FileHash -LiteralPath $zip -Algorithm SHA256 -ErrorAction Stop).Hash -eq $expected
```

`True` means the checksums match. If you see `False` or an error, check the filenames and download the files again.

## Credits and license

UnRen UI by **c.vostorg**, based on [UnRen.bat](https://github.com/F95Sam/UnRen) by [**Sam**](https://github.com/F95Sam).

**Free for noncommercial use only.** You may modify and share the app free of charge for noncommercial purposes. Selling it, using it for paid work or including it in a commercial product is prohibited. The ZIP includes the full terms and third-party notices in `UnRen.ui/licenses`.
