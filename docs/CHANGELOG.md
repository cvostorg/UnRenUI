# UnRen UI · Changelog

## 0.7.6 · Windows, Linux and macOS

**First public release.** The Windows x64 release is joined by two community test builds for Linux x64 and macOS (Apple Silicon and Intel). Each archive has a separate SHA-256 checksum. See the [installation instructions](../README.md#installation-and-launch) for requirements and platform differences.

### Projects and files

- Open a game folder, its `game` subfolder, or individual archives and scripts. You can also drag files and folders into the window.
- Switch between projects in one window. Each project remembers which folders you expanded and which files you selected.
- Filter archives and scripts by status, then search by filename or path. For example, you can find all scripts without source files in a single chapter.
- Check the Ren’Py version when the project provides it. Launch a game from UnRen UI and choose a default launcher for each project.

### Archives and scripts

- Browse an RPA archive before extracting it. Filters show which files are already in the game folder and which are missing.
- Extract RPA 2.0, 3.0 and 3.2 archives into the project or a separate folder. Existing files at the destination are skipped.
- After a complete extraction with no skipped files, you can disable the archive so the game reads the extracted files. Reverting to the checkpoint re-enables the archive.
- Build RPA 3.0 archives from selected files. The wizard lets you review the contents and excludes saves, other RPA archives and UnRen UI’s own files.
- Decompile RPYC and RPYMC scripts into readable RPY and RPYM files. Existing source files are preserved.

### Checkpoints and backups

- Undo extraction or decompilation with a checkpoint. UnRen UI keeps files you edited afterwards and removes only empty folders it created during extraction.
- Enable backups independently for archives and scripts. Restore an original file from the open project’s backups.
- See storage use and active checkpoints in All backups. You can remove empty backup folders in one go. Clearing activity history leaves checkpoints intact.

### Game options and quick commands

Apply or remove any of seven options individually. Support varies by game.

- **Interface and dialogue.** Assign an extra key to hide the interface, remove dialogue backgrounds, adjust text outlines and show the game’s Quick Menu if available.
- **Controls.** Choose quick save and load keys, enable mouse wheel rollback and skip unread text.
- **Console and developer menu.** Open the console with Shift + O and the developer menu with Shift + D.
- Quick commands can extract archives and decompile scripts in sequence, apply all game options or do both.

### Activity history and reports

- Reopen recent projects, review results for a single file and find operations with errors or skipped files.
- Copied reports omit filenames, paths, timestamps and error details by default. The copy menu also offers a full report.

### Settings and updates

- English and Russian are built in. Add a language or override individual translations with INI files.
- Choose a light, dark or system theme and one of seven accent colors.
- On Windows, add Open in UnRen UI to File Explorer’s context menu. If you move the app, you can update the command’s path in Settings.
- Check GitHub for updates manually or opt in to a startup check. When an update is available, the app offers to open the release page.
