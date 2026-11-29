# XMD — Windows Command Environment

**XMD is a graphical command-line environment for Windows with file-system tools, integrated XMD Commander, and support for external command shells.**

![XMD](https://img.shields.io/badge/XMD-v2.1-blue?logo=windows-terminal)
![XMD Commander](https://img.shields.io/badge/XMD%20Commander-v2.1-0078D6?logo=files)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows)
![Python](https://img.shields.io/badge/Python-3.15-3776AB?logo=python&logoColor=white)
![Developer](https://img.shields.io/badge/Developer-Usersoft%20Inc.-black)

---

## About

**XMD (Xion Command)** is a Windows desktop command environment developed and published by **Usersoft Inc.**

The product combines a graphical terminal with a dedicated command set for file-system operations, configurable interface settings, and local diagnostics. Its companion component, **XMD Commander**, is a three-pane file manager with file preview and a built-in text editor. Commander can be opened inside the XMD terminal or run as a separate application.

XMD also includes **XionShell v3.0**, a portable command shell that can be launched in its own window.

## Components

### XMD — Terminal

The main application provides a graphical command-line interface and tools for working with the local file system.

**Features:**

- Directory navigation and file search.
- File and directory creation, reading, copying, moving, renaming, and deletion.
- File writing and overwrite operations.
- Configurable startup directory.
- Monospaced font selection and adjustable window dimensions.
- Window transparency (0–50%) and fullscreen mode.
- Terminal palettes: Default (XMD), Standard (CMD), Matrix, and Hacker.
- Configurable Windows code pages: 866, 1251, 437, 1252, or Custom.
- Optional directory selection with Tab, while retaining path autocomplete when disabled.
- Developer/debug mode and diagnostic logging.
- Integrated XMD Commander.
- Built-in and separate Windows CMD and PowerShell sessions.
- Separate XionShell v3.0 window.

### XMD Commander — File Manager

XMD Commander is a companion file manager that can run independently or as an integrated panel inside the XMD terminal.

**Features:**

- Three-pane interface: parent directory, current directory, and preview/editor.
- Directory navigation and file selection.
- Text-file preview and editing.
- Python syntax highlighting for `.py`, `.pyw`, and `.pyi` files.
- File creation, deletion, moving, and renaming.
- Keyboard-driven navigation and file selection.
- Preservation of the original file encoding and line endings when saving.
- Save / Discard / Cancel prompt for unsaved changes.
- File preview and editing limit of 5 MB; binary files are not editable.

**Integrated mode**
- Open Commander from the terminal with `xmd`.
- The terminal and Commander share the command environment.
- The current working directory is synchronized in both directions.
- Press `Esc` or `Ctrl+Q` to return to the terminal.

**Standalone mode**
- Runs as an independent application.
- Provides its own navigation, editor, and command interface.

### XionShell v3.0

XionShell is included as a portable companion shell and launched with the `xion` command. It opens in a separate fixed-size window (800 × 450) and continues running independently if XMD is closed.

## System Requirements

| Component | Requirement |
|---|---|
| Operating System | Windows 10 / Windows 11 |
| Architecture | x64 |
| Minimum Resolution | 1024 × 576 |
| Administrator Privileges | Not required |
| Python | Required only for source execution |
| Python version documented for v2.1 | 3.15.2 |
| PyQt6 | 6.12.0 |

## Installation

XMD and XMD Commander are installed independently.

| Application | Installer |
|---|---|
| XMD Terminal | `XMD_Setup_v2.1.exe` |
| XMD Commander | `XMD_Commander_Setup_v2.1.exe` |

The default installation locations are:

- XMD: `%LOCALAPPDATA%\Programs\XMD`
- XMD Commander: `%LOCALAPPDATA%\Programs\XMD Commander`

Administrator privileges are not required. The installer can create Start Menu shortcuts and, optionally, desktop shortcuts.

### Portable Mode

Both applications can be launched without installation:

- `xmd.exe` — XMD terminal.
- `xmd_commander.exe` — XMD Commander.

## Running from Source

### Requirements

- Windows 10 or Windows 11 (x64).
- Python 3.15.2, as specified in the v2.1 technical documentation.
- Dependencies from `requirements.txt`.

### Install dependencies

Open Command Prompt in the repository directory:

```bat
py -m venv .venv
.venv\Scripts\activate
py -m pip install --upgrade pip
py -m pip install -r requirements.txt
```

If the `py` launcher is unavailable, use `python` instead.

### Run XMD Commander

```bat
python xmd_commander.py
```

### Run XMD

```bat
python xmd.py
```

**Source execution note:** The XMD terminal loads its recovered core from the compiled module `main.recovered.pyc`. Keep this file in the location expected by the source/build configuration. The Commander component can be launched independently.

## Command Interface

XMD provides commands for file-system operations, navigation, settings, and external shells.

| Command | Description |
|---|---|
| `help` | Display the command reference |
| `xsh` | List directory contents |
| `xsh -l` | Display a detailed directory listing |
| `xsh -a` | Display absolute paths |
| `xsh -set <name>` | Display item information |
| `xsh -v <name>` | Display file-system dates |
| `xsh -boot <name>` | Open a file or enter a directory |
| `xsh -del <name>` | Delete an item |
| `cd <path>` | Change the current directory |
| `back` | Go to the parent directory |
| `pwd` | Display the current directory |
| `read <file>` | Display file contents |
| `read -boot <path>` | Open a file or directory |
| `add /f <name>` | Create a file |
| `add /d <name>` | Create a directory |
| `add /link <name> <target>` | Create a link |
| `add -copy <A> <B>` | Copy an item |
| `add -move <A> <B>` | Move an item |
| `add -ren <A> <B>` | Rename an item |
| `add -del <path>` | Delete an item |
| `add -rplc <A> <B>` | Swap file locations |
| `add -crplc <A> <B>` | Swap file contents |
| `add -frplc <A> <B>` | Swap file data and locations |
| `add -s <mask>` | Search for files by mask |
| `write -nw <file> <text>` | Create a file and write text |
| `write -ow <file> <text>` | Overwrite file contents |
| `write -lock / -unlock` | Lock / unlock writing |
| `write -lockr / -unlockr` | Lock / unlock reading |
| `write -alock / -aunlock` | Lock / unlock reading and writing |
| `setting` | Open terminal settings |
| `xmd` | Open XMD Commander |
| `-cmd -x` | Start an embedded Windows CMD session |
| `-cmd -b` or `-cmd -boot` | Start Windows CMD in a separate window |
| `-pwrshll -x` | Start an embedded Windows PowerShell session |
| `-pwrshll -b` or `-pwrshll -boot` | Start PowerShell in a separate window |
| `xion` | Launch XionShell v3.0 in a separate window |
| `ver` / `version` | Display product version |
| `about` | Display application information |
| `readme` | Display the product readme |
| `clear` / `cls` | Clear terminal output |
| `exit` / `quit` | Close XMD |

The `-cmd` and `-pwrshll` commands require exactly one mode: `-x`, `-b`, or `-boot`. The `-b` and `-boot` modes are equivalent. The `xion` command accepts no attributes or arguments.

### Commander Keyboard Shortcuts

| Key | Action |
|---|---|
| `Up` / `Down`, `j` / `k` | Move through the file list |
| `Right` / `Enter`, `l` | Enter a directory or open a file |
| `Left` / `Backspace`, `h` | Go to the parent directory |
| `Space` | Select / deselect an item |
| `Tab` | Move focus to the editor |
| `:` | Open the command line |
| `?` | Open Commander help |
| `Ctrl+S` | Save the current file |
| `Ctrl+Q` | Exit standalone Commander or return to the terminal |
| `Esc` | Cancel selection / return to the terminal |

## Data and Diagnostics

On first launch, XMD creates its local data directory:

```text
data/
└── xmd/
    ├── settings.json
    ├── logs/
    │   └── actions.log
    ├── crash_reports/
    ├── bin/
    │   └── xion.exe
    └── xion_data/
```

The directory stores terminal settings, diagnostic logs, crash reports, and writable XionShell data. If the application directory is not writable, XMD uses:

```text
%LOCALAPPDATA%\XMD\data\xmd
```

XMD works locally: the product documentation states that it has no telemetry and does not transmit application data over the network. Command text entered through `write -nw` and `write -ow` is redacted in diagnostic logs.

For troubleshooting, check `data/xmd/logs/actions.log` and the reports in `data/xmd/crash_reports`. Before destructive operations such as deleting or overwriting files, create backups of important data.

## Documentation

The XMD v2.1 documentation set (revision dated 29 November 2026) consists of:

- **User Manual** — installation, terminal usage, settings, Commander navigation, keyboard shortcuts, and troubleshooting.
- **Technical Documentation** — architecture, technologies, project structure, build process, command subsystem, diagnostics, and configuration.
- **End User License Agreement (EULA)** — usage rights, restrictions, third-party components, privacy, and liability terms.
- **OpenLicence document** — publication license issued to Usersoft Inc. (LICENCE OL-005-16112026).

The OpenLicence document governs the publication period for Usersoft Inc. (16 November 2026–16 November 2028). It is separate from the end-user terms governing use of XMD.

## License

XMD is distributed free of charge under the **Usersoft Inc. Proprietary Freeware License (UPFL) v1.0**, together with the applicable End User License Agreement.

- [UPFL — Usersoft Inc. Proprietary Freeware License](UPFL/UPFL.md)
- [EULA — End User License Agreement](EULA/EULA.md)

The product is freeware, not open-source software. Use is subject to the applicable license terms and the licenses of third-party components.

## Development

> **Developer and Publisher:** Usersoft Inc.  
> **Product:** XMD  
> **Components:** XMD Terminal, XMD Commander, XionShell v3.0  
> **Product Version:** 2.1  
> **Documentation Revision:** 29 November 2026  
> **Publication License:** LICENCE OL-005-16112026  
> **Publication License Period:** 16 November 2026 – 16 November 2028

XMD is part of the **XSystem** software ecosystem.

---

© 2026 Usersoft Inc. All rights reserved.
