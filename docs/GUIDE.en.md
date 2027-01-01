# UnRen UI user guide

[About UnRen UI](../README.md) · [Russian guide](GUIDE.ru.md) · [What’s new](CHANGELOG.md)

> ⚠️ Share UnRen UI using the [release link](https://github.com/cvostorg/UnRenUI/releases) to avoid sending anyone the settings, activity history and game folder paths stored in your copy of the app.

Looking for the background from a favorite scene? Start with one archive and an empty folder. You can browse the artwork before deciding whether to change anything in the game.

[First steps](#first-steps) · [Python 3](#install-python-3) · [Archives and scripts](#archives-and-scripts) · [Undo changes](#undo-changes) · [Game options](#game-options) · [Create an archive](#create-an-archive) · [History and reports](#history-and-reports) · [Settings](#settings-and-updates)

## First steps

1. Download the archive for your system from [Releases](https://github.com/cvostorg/UnRenUI/releases). Extract the whole archive to a writable folder outside the game.
2. Launch **UnRenUI**. To switch languages, click the language icon just left of Settings. Each language has a code, such as **[EN] English**. Your choice is saved automatically.
3. Close the game and drag the game folder or its `game` subfolder into UnRen UI.

**Windows x64.** Extract the ZIP and open `UnRenUI`. The Windows build includes Python for decompilation.

**Linux x64 · community build.** Extract the entire `.tar.gz` into a writable folder. Open a terminal in the extracted `UnRenUI` folder and run `./UnRenUI`. The app needs a desktop session with OpenGL. Folder selection uses your desktop portal. Update checks use curl and opening folders requires xdg-utils. The launch menu lists executable `.sh` scripts next to `game`. The File Explorer menu and the option to reuse an existing window are Windows-only.

**macOS 11 or later · community build for Apple Silicon and Intel.** Unzip the archive and move `UnRenUI.app` to Applications. The app is ad hoc signed without Developer ID or Apple notarization. macOS may block it. [How macOS checks apps](https://support.apple.com/en-us/102445).

**Mac projects.** Test on a copy of your game. Drop the game’s `.app` into UnRen UI to look for `game` inside `Contents/Resources/autorun` or `Contents/Resources`. Changing a signed bundle can invalidate its signature. Extract archives into a separate folder to leave the original intact.

**Mac data.** Settings, history, backups and custom translations use `UnRen.ui`, `UnRen.backups` and `UnRen.lang` under `~/Library/Application Support/UnRenUI`. Open the language folder from the language menu to add a translation. Guides, licenses and example translations stay in the extracted folder.

The download includes guides and licenses in `UnRen.ui`. The optional `UnRen.lang` folder contains translation examples.

Before making changes to the game, back up your project and saves. Only open trusted files you have permission to use.

### Install Python 3

UnRen UI only needs Python to decompile scripts, including quick commands that decompile them. You can browse, extract and create RPA archives without it. **Windows already includes Python in the UnRen UI download.**

On Linux or macOS, open Terminal and run `python3 --version`. If you see a version such as `Python 3.12.3`, try decompiling a script in UnRen UI. If the command is missing or your Mac asks to install developer tools, follow the steps for your system below.

**Linux.** Install `python3` from your distribution’s package repository. Run only the command for your distribution.

| Distribution | Terminal command |
| --- | --- |
| [Ubuntu](https://packages.ubuntu.com/noble/python3) or [Debian](https://packages.debian.org/stable/python3) | `sudo apt update && sudo apt install python3` |
| [Fedora](https://packages.fedoraproject.org/pkgs/python3.14/python3/) | `sudo dnf install python3` |

For other distributions, look for `python3` in your software center or see the [official Python documentation for Linux](https://docs.python.org/3/using/unix.html).

**macOS · Apple Silicon and Intel**

1. Open [Python for macOS](https://www.python.org/downloads/macos/). Under **Stable Releases**, choose **macOS installer** for a recent Python 3 release.
2. Open the downloaded `.pkg` file and follow the installer using the default options.
3. In the new Python folder in Applications, double-click `Install Certificates.command` to [finish setup](https://docs.python.org/3/using/mac.html).

**After installation**, open a new Terminal window and run `python3 --version` again. Once it shows Python 3, reopen UnRen UI. The decompiler is bundled, so you don’t need to install anything with `pip`.

### What can I drop onto the window?

| Drop this | What opens |
| --- | --- |
| A game folder | UnRen UI finds the `game` folder directly inside it and lists archives and scripts in that folder and its subfolders. |
| The `game` folder itself | The scan starts in the folder you selected. |
| One or more RPA, RPYC or RPYMC files | You see only the files you dropped. You can work with them without the rest of the game. |

You can also press **Ctrl + O** for a folder or **Ctrl + Shift + O** for files. If UnRen UI can’t find `game`, open the game folder in your file manager and drag `game` itself onto the window. Creating an archive and applying game options require a project folder.

## Archives and scripts

### Browse an archive without changing the game

1. In **Project**, check one RPA archive.
2. Click the **arrow beside Extract** and choose **Extract to a separate folder**.
3. Pick an existing empty folder, perhaps on your desktop. Choose a location outside `game` and `UnRen.backups`. The destination cannot contain the original `game` folder either.
4. Check the destination and the list of archives. You can still change your selection or cancel. Click **Extract** in the dialog to begin.
5. Open the destination in your file manager. The files keep their original names and subfolders. You can find the destination again in History.

When you choose several archives, they share the same destination. If two contain the same path, the first file written stays in place. To compare versions, extract each archive to a different folder.

**You control the files in the external folder.** Reverting the project won’t remove them. The original archive keeps its name. If you turned on RPA backups, UnRen UI also saves a copy of the archive.

### Extract into the project

The main **Extract** button writes files to `game`. For example, `images/room.webp` becomes `game/images/room.webp`. If that file already exists, UnRen UI keeps it regardless of its date and adds only the missing files.

If you opened a standalone `art.rpa`, the main button creates an `art_extracted` folder beside it.

Use **Disable RPA** if you want the game to read the extracted files. After a complete extraction with no skipped files, the app renames `art.rpa` to `art.rpa.bc`. The archive stays in place, but the standard Ren’Py loader stops opening it. A partial extraction leaves the original name intact.

The checkbox resets after one extraction. Quick commands and extraction to a separate folder ignore it. To enable the archive again, revert to the checkpoint or remove the final `.bc` yourself if the original name is free.

### Read a scene

Select a script and click **Decompile**. You’ll find `scene.rpy` beside `scene.rpyc` or `module.rpym` beside `module.rpymc`. Open the new file in a text editor. If the script is inside an RPA, extract that archive first.

- **RPY exists** or **RPYM exists** means there is already a source file. Click the folder icon beside the name to find it. Decompilation is disabled to protect that file.
- **Decompiled** means UnRen UI created the source. To generate it again, first revert that script.
- If the status indicates manual changes, save your edits separately before continuing.

Decompilation cannot always reproduce the original text. For example, comments beginning with `#` may have disappeared when the game was built. Keep the original source if you have it. When processing a project folder, UnRen UI skips scripts whose base name is `un`.

### Find a file

Use the box icon for archives, the code icon for scripts or **All** for both. Folders start collapsed. UnRen UI remembers which branches you open.

Open **All statuses** beside the search field to see how many files have each status. Choose **Not extracted** to show only archives awaiting extraction and the folders that contain them. Click the × beside the status to clear the filter.

Press **Ctrl + F** to narrow the results by name, path or status. Matching branches open automatically. Clear the search and status filter to restore the previous view. Checking a folder selects matching files in all subfolders. Batch extraction and decompilation process only checked files that match the active filters and search.

Click the list icon in a file’s row. **Overview** shows the last action, the current file tree, and totals for folders and files. Use **Present** and **Missing** to check which files are on disk. Filters do not change what a rollback covers. Open **Activity** to see earlier actions and whether a backup was made.

Press **F5** after changing files in your file manager.

## Undo changes

Choose the action that matches what you want to recover.

| What happened | What to do |
| --- | --- |
| The game behaves differently after extraction or decompilation | Click the return arrow in that file’s row and confirm **Revert to checkpoint**. |
| You lost or replaced the original archive or script | If you made a copy, open **Backups** and restore it. |
| The game stopped starting after you applied an option | Close the game. In **Game options**, select the installed option and click **Delete** twice. |
| You extracted files to a separate folder | Review that folder in your file manager and remove unwanted files yourself. |

### What a checkpoint protects

UnRen UI records which files an operation created. When you revert it, the app checks the results and removes only those that are still unchanged. Existing files, your edits and replacement files stay in place. The app removes only empty folders it created for that operation. An archive renamed with `.bc` gets its original name back.

**Example.** You extracted `scripts.rpa` and then decompiled `chapters/epilogue.rpyc` from it. Revert the script first, then the archive. This order protects work you did after extraction.

A checkpoint works without an original file backup. But if you lose the original, a checkpoint alone cannot replace it. Keep `UnRen.backups` when moving or updating the app. Do not substitute checkpoint data from someone else.

### When to make a backup

If you intend to edit or move originals, check the appropriate boxes **before processing**.

- **RPA** saves a copy of each archive before extraction.
- **Scripts** saves copies of RPYC and RPYMC files before decompilation.

These settings apply across projects. Check your free disk space. If a copy fails, the app stops processing that input and reports the error.

Click **Backups** at the bottom of the window. Find the original by name, date and size, then click **Restore** twice. If a different version already exists, UnRen UI keeps it alongside the restored file with a numbered `.before-restore` suffix. Extracted files and decompiled sources remain in place.

**Backup folder** opens the current project’s folder. Read `project.txt` to identify the game even without UnRen UI. Files with identical names are kept in separate subfolders.

### Why is a folder with zero backups still in use?

Open **All backups** from the project’s backup dialog or from Settings. A folder with no copies can still hold active checkpoints.

- Open the project before restoring an original. Deleting a backup using the trash button leaves the working file in place.
- To free space, choose the empty-folder cleanup action and click again to confirm. UnRen UI rechecks the contents and skips folders with active checkpoints, backups, unexpected files or edited notes.
- If a folder needs attention, hover over its row and open it in your file manager. Clearing backup folders does not erase your history.

## Game options

Close the game and open its folder in UnRen UI. Options start unchecked. Click a card, choose **Apply options**, and restart the game. Changing a setting within a card does not select the option.

The icon below each checkbox shows its status. A circled check means installed, a minus means absent, and a lock means unavailable or a protected filename. Hover for details.

| Option | What changes |
| --- | --- |
| Console and developer menu | Use **Shift + O** for the console and **Shift + D** for the menu. |
| Quick save and load | **F5** saves and **F9** loads by default. Choose different keys on the card. |
| Skip unread text | **Tab** or **Ctrl** lets you skip new dialogue too. |
| Mouse wheel rollback | Scroll up or press **Page Up** to go back through dialogue, up to 256 steps. |
| Show Quick Menu | Requests the existing shortcut panel during dialogue. If the author removed that screen, it may stay hidden. |
| Transparent dialogue | Removes standard dialogue and name backgrounds. Adjust the text outline on the card. |
| Hide interface | Adds shortcuts to hide the interface so you can see the whole scene. |

**Preview an outline.** Click the swatch or enter a color as `#RRGGBB`. The default is `#222222` at 2 px. Set the width to 0 for transparent dialogue without an outline. The word Quick shows a sample. Your game may use a different font. If the background is a separate image, check the game’s own display settings.

**Assign a shortcut.** Select a key or click the keyboard icon and press one key. **Esc** cancels. Backslash and apostrophe are separate hide shortcuts by default. The usual H key remains available unless you check **Disable «H»**.

Choose a letter other than H, a number on the top row, punctuation or F1–F12. Key combinations and separate numpad bindings are not supported. When the game reports the physical key position, the extra hide shortcut follows that position across keyboard layouts. The labels follow the US layout.

These choices are saved across projects. Apply an option again to update a particular game. If **F1** opens Help or the game uses another shortcut you picked, try a free key. Some games limit controls or rollback.

**Remove an option.** Select the installed cards and click **Delete** twice. Clearing the checkbox only changes your selection. UnRen UI removes its unchanged scripts and their compiled copies. Modified files and other scripts remain in place. This cannot undo changes the game has already written to saves.

## Create an archive

An RPA is handy when you want to share several resources as one file. Suppose you’ve drawn new backgrounds and want to send only those images. Keeping the original folder structure lets the game find each background at the path it already uses.

### Pack a folder of backgrounds

1. Find `game` in your test copy. Suppose one of the backgrounds is `game/images/backgrounds/room.webp`. If you only have archives, extract the relevant one into your project copy first.
2. Choose **Project → Create RPA** and select **Images**. Click **Entire game folder** and choose `images/backgrounds` inside it. This keeps unrelated images out of the list.
3. Expand individual folders with the arrow or check an entire branch. The button beside Size expands or collapses the tree. Choose **Review contents**. The wizard includes checked files that match the current filter.
4. Check the path inside the archive. Our example should read `images/backgrounds/room.webp`. It keeps both subfolders and leaves off the leading `game/`.
5. Review the name and destination. The wizard suggests `images.rpa` beside `game` or another free name if it’s taken. Click **Change** to choose a different location, then **Create archive**. The original files stay where they are.

**Test the archive.** Put it inside `game` in your test copy. Temporarily move the matching loose files outside that folder. Otherwise the game may show the old background from disk, leaving you unsure whether the archive works. Open the same scene. If the background is missing, remove the new archive and put the loose files back.

### Choose a resource set

| Set | When to use it |
| --- | --- |
| Images | Backgrounds and sprites in `images` or menu graphics in `gui`. |
| Music and sounds | Tracks and effects in folders such as `audio` and `music`. |
| Video | A clip from `movies`, for example. |
| Compiled scripts | RPYC and RPYMC files. If you edited the source, rebuild the scripts in Ren’Py first. |
| Custom selection | Mixed resources. Nothing starts checked. Review each selected path. |

**Can menu art and music share one archive?** Yes. Choose **Custom selection** and check `gui/menu.png` and `audio/theme.mp3`, for example. This is convenient if you’re sharing them together. The script still has to use those paths for the image to appear and the track to play.

The wizard excludes saves, other RPAs, backups and the app’s own files. Cache files are hidden by default. Changing sets resets the filter and selection. **What to pick?** opens the built-in tips. Before sharing, check for personal documents, unwanted source files and third-party add-ons.

UnRen UI reads standard RPA 2.0, 3.0 and 3.2 archives and writes RPA 3.0. Packing resources does not build a playable game or guarantee a smaller download. If paths appear in multiple archives, the result depends on [Ren’Py’s loading settings](https://www.renpy.org/doc/html/config.html#var-config.archives).

## Switch projects and launch a game

Open another folder or a single file. Click the number beside the current project name to switch between open projects. Closing an entry removes it from the session and keeps the files and history.

Click the chip icon to see the Ren’Py version. You can continue even if the app cannot identify the engine.

**Launch game** appears at the bottom of the window when UnRen UI finds programs beside `game`. Click it and choose a name you recognize. For a pair such as `Harbor` and `Harbor-32`, the first is highlighted. The list can include other utilities. Highlighting does not establish safety.

- **Launch once** by clicking the name.
- **Remember your choice** by clicking the star. This saves your choice without starting the game. The next click on Launch game starts that version directly.
- **Change or clear your default** with the gear and play button. Choose another star or click the checkmark beside your current choice.

The choice is stored in that project’s history. If an update changes or removes the file, choose again. The launch menu is unavailable when working with standalone files.

### Quick commands

Click once to reveal the play icon, then click the same command again to start. Press **Esc** or click elsewhere to cancel.

| Command | What it does |
| --- | --- |
| Archives and scripts | Extracts eligible archives, refreshes the list, then decompiles scripts that lack source files, including newly extracted scripts. |
| All game options | Applies all seven options using your current settings. |
| All operations | Runs both commands in sequence. |

Quick commands cover the entire project regardless of search and selection. Stopping a task keeps completed files. If there’s an error, check History. Creating an archive is always a separate action.

## History and reports

Click the clock icon. History opens on your current project or the last one you worked on. Choose **All projects** to see everything. Click **Load project** to resume. The app checks the folder and returns to Project without replaying earlier actions.

If the folder has moved, the old report remains readable. Open the folder at its new location to continue.

**If an operation fails**, History opens the latest entry and marks errors in red. Click the red count at the bottom of the window to reopen it. Check the filename and the reason. If a damaged archive is replaced, press F5 and retry only that archive. Other archives may already have been extracted successfully. Sizes appear beside created files. Hover over a line for the exact byte count.

**Find a problem.** Search for `errors` to show operations with at least one error, or `skipped` for operations that skipped files. Try `deleted 12` to find operations that removed exactly 12 files. You can also search names, paths, `created`, `restored` and `done`.

**Share a result.** Expand an entry and click its copy icon. For several actions, check the ones you need and choose **Selected**. **Full report** includes all projects, even those hidden by filters.

By default, the copy buttons replace paths with placeholders and omit names, timestamps and detailed errors. Review the summary before sharing. The arrow menu’s **Include full paths** option, copying an individual line, and saving a TXT file all retain original data.

**Trim a long history.** Close the app and back up `UnRen.ui/UnRen.history.json` first. Reopen History and use the trash button for one record, or check several and click **Delete** twice. This leaves the game, backups and checkpoints intact. You can filter projects older than six months. The app does not delete old entries automatically.

A large history can slow down startup. If the app cannot save the history file, save any report you need before closing the app.

## Settings and updates

Click the sliders icon. Follow the system theme or choose Light or Dark, pick an accent, or restore the 880 × 660 window size. On a narrow screen, **Tips** takes you to the explanations below the settings.

- **Keep the current tab** keeps your current view. Turn it off to return to each project’s last tab.
- **Open projects in this window** (Windows only) adds a folder or file to the open window. If it’s busy, the app waits for the task or dialog to finish. Turn it off for separate windows.
- **Windows context menu** is off by default. Enable it to open folders, archives and scripts with a right-click. On Windows 11, check Show more options. If the icon is missing, click the small logo next to Disable. After moving UnRen UI, choose **Update path**. Disable integration before removing the app.
- **Open history after each action** helps you review the results. Errors open History even when this is off.

### Where is my data?

| File or folder | What to keep when moving the app |
| --- | --- |
| `UnRen.ui/UnRen.ini` | Preferences, window placement and the last update check. If you enable the last-folder option, this also stores the folder path. |
| `UnRen.ui/UnRen.history.json` | Activity, project paths and the launch choice for each game. |
| `UnRen.backups` | Backups and checkpoints. |
| `UnRen.lang` | Optional custom translations. The `docs` subfolder contains the examples supplied in the download. |

On Windows and Linux, UnRen UI moves legacy settings, history and the multilingual translation file from beside the app into `UnRen.ui`. If the destination file already exists, it takes precedence and both files are kept. The backups folder stays where it was.

If you want to send the app itself, share the original archive from [Releases](https://github.com/cvostorg/UnRenUI/releases) so your settings, activity history and backups stay private.

To reset preferences, close the app and rename `UnRen.ui/UnRen.ini`. A new file appears on the next launch. File Explorer integration is stored separately in Windows.

### How do I add a language?

English and Russian are built in. `UnRen.lang` is optional and the app runs without it. To use a single multilingual file without this folder, place `lang-universal.ini` in `UnRen.ui`. No other translation files load from `UnRen.ui`. For individual translations, use `UnRen.lang`. The app reads the multilingual file in `UnRen.ui` first, then its counterpart in `UnRen.lang`, then individual files in alphabetical order. The last valid translation for a key wins.

Click the language icon, then the plus sign at the bottom. You can open the language folder and export a template there. Try copying `es.ini` from `UnRen.lang/docs` into `UnRen.lang` and click **Reload**. The examples inside `docs` stay inactive. To change just one label, translate that key alone. See `UnRen.lang/docs/README.md` in the download for details.

### How do I update?

Click the version number to the right of **History** to open **About**. Click **Check for updates** there or in Settings. Opening About alone makes no request.

When a new version is available, a dialog shows both version numbers. Click **View release** to open GitHub. If you close the notice, the link stays at the bottom of the main window. Startup checks won’t repeat a dismissed notice for that release.

Download the new archive and close UnRen UI. On macOS, replace the app in Applications. On Windows and Linux, extract the release to the same folder, keeping your data. The updated guides are in `UnRen.ui`.

Startup checks are off by default. When enabled, they reuse a successful result for up to six hours. If there’s no public release yet, the app remembers that for ten minutes. Manual checks are usually available after one minute. If you close the app during a check, the next startup check waits for the rest of that minute. If GitHub asks you to wait, a countdown shows how long. You can also open the list of releases.

The app checks GitHub without signing in. GitHub sees the app name, version and normal connection details such as your IP address. Your files, settings and project history stay on your computer. Clicking a link opens it in your browser.

Found a bug? [Open a GitHub issue](https://github.com/cvostorg/UnRenUI/issues/new) with the app version, OS, CPU architecture, steps to reproduce and expected result. Remove personal details from logs and screenshots before sharing.

[Back to UnRen UI](../README.md) · [Terms of use](LICENSE)
