# Turbo C++ for Windows 11

The classic **Turbo C++ 3.0** IDE, packaged as a normal Windows installer.

Run the setup, click the desktop shortcut, and the IDE opens fullscreen. There is
no DOSBox to configure, no drive to mount by hand, no `C:\TURBOC3` folder to copy
around, and nothing else to download — the emulator, the compiler and the Visual
C++ runtime are all inside the installer.

Your source files are kept in **Documents\TurboC_Projects**, not in the install
folder, so nothing is lost when the app is updated or removed.

---

## Download

**[⬇ Download TurboCpp-Setup-1.0.0.exe](../../releases/latest)** — 94 MB, from the
[Releases page](../../releases/latest).

| | |
|---|---|
| Requires | Windows 11 or Windows 10, 64-bit |
| Prerequisites | None |
| Install scope | Per-user — **no administrator rights needed** |
| Uninstall | Settings → Apps → *Turbo C++ IDE* |

Verify the download if you like (PowerShell):

```powershell
Get-FileHash .\TurboCpp-Setup-1.0.0.exe -Algorithm SHA256
```

```text
2d0bedcab19728c2c95768164ea84a5eaabbb358b83dbc1785ca8bbd8581c9df
```

### "Windows protected your PC"

That is SmartScreen, not a virus warning. The installer is unsigned and has no
download reputation yet, so Windows warns on first run.

Click **More info → Run anyway**. If the button is not there, right-click the
downloaded file → **Properties** → tick **Unblock** → **OK**, then run it again.

---

## Install

1. Download `TurboCpp-Setup-1.0.0.exe` from the [Releases page](../../releases/latest).
2. Run it and follow the installer.
3. Launch **Turbo C++** from the desktop or the Start menu.

Windows never prompts for elevation — it installs to your own user folder
(`%LOCALAPPDATA%\Programs\Turbo C++`).

---

## Your first program

The IDE opens fullscreen, already pointed at your projects folder. Type this in:

```c
#include <stdio.h>
#include <conio.h>

void main()
{
    clrscr();
    printf("hello world");
    getch();
}
```

Press **F2** to save it as `HELLO.C`, then **Ctrl+F9** to compile and run.

That is the whole loop. `Ctrl+F9` builds and runs; **Alt+F5** brings the output
screen back if it disappears too fast.

### Where your files go

The IDE starts in your projects folder, so **File → Save** and the compiled
`.EXE` both land there without you doing anything.

| Drive inside the IDE | What it is |
|---|---|
| `D:` | **Your projects** — this is `Documents\TurboC_Projects` in Windows |
| `C:` | Turbo C++ itself — `C:\TC\BIN`, `C:\TC\INCLUDE`, `C:\TC\LIB` |

Open the folder from Windows any time to back your work up, email it, or print
it. Save your work on `D:` — files written to `C:` live inside the installed
program and are removed if you uninstall.

> **DOS filename limits:** 8 characters plus a 3-character extension.
> `MYPROG.C` is fine, `my_first_program.c` is not.

### Keys worth knowing

| Key | Action |
|---|---|
| `F2` | Save |
| `F3` | Open |
| `F9` | Build (compile + link) |
| `Alt`+`F9` | Compile only |
| `Ctrl`+`F9` | Compile and run |
| `Alt`+`F5` | Show the program's output screen |
| `Alt`+`Enter` | Toggle fullscreen / windowed |
| `Alt`+`X` | Exit — this closes the whole application |

---

## Troubleshooting

**The app does nothing when I launch it**
It reports missing or damaged files in a dialog box. If a dialog names a file,
reinstall. If nothing at all appears, make sure an earlier copy is not still
running in the background (Task Manager → end `dosbox.exe`), then try again.

**"Unable to create output file" when saving or compiling**
You are writing to `C:`, which is the program folder. Save to `D:` instead —
type the full path when saving, for example `D:\HELLO.C`.

**A second window titled "DOSBox Status Window" appears**
That is normal and expected. DOSBox always opens a status/log console alongside
the emulator; the IDE runs fullscreen in front of it. Closing the IDE with
`Alt`+`X` closes both.

**The output screen vanishes before I can read it**
Press `Alt`+`F5` to bring it back, or end your program with `getch();` so it
waits for a keypress.

**Silent install (for labs and deployments)**

```text
TurboCpp-Setup-1.0.0.exe /S /D=C:\path\to\install
```

The `/D=` part is **required**. `/S` on its own crashes the NSIS installer on
Windows 11 25H2 and installs nothing. Normal double-click installation is
unaffected.

---

## What is inside

| Component | Version | Role |
|---|---|---|
| Turbo C++ | 3.0 | The IDE and compiler |
| dosbox-staging | 0.82.2 | Runs the 16-bit DOS software on 64-bit Windows |
| Electron | 28.3.3 | Packaging host for the launcher (no browser window) |

Windows 11 cannot run 16-bit DOS programs at all, so Turbo C++ cannot execute
natively — DOSBox is what makes it work. The launcher's only job is to create
your projects folder, mount it, and start the IDE inside the emulator.

---

## Licensing — please read before redistributing

This repository distributes a **binary installer only**. No source code is
published here.

**dosbox-staging** is licensed **GPL-2.0-or-later**. The copy bundled in this
installer is the unmodified official Windows x64 build
(`dosbox-staging-windows-x64-v0.82.2.zip`). Its full licence text is in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), which also carries the written
offer for the corresponding source code required by GPL-2.0 section 3.

**Turbo C++ 3.0** is proprietary software owned by Borland / Embarcadero. It has
no current official free distribution, and **no redistribution licence is
granted here**. It is included for convenience of study and is widely circulated
for that purpose, but if you intend to mirror, rebrand, sell or bundle this
installer, confirm your own right to redistribute Turbo C++ first. If you are
Embarcadero and want this taken down, open an issue and it will be removed.

The launcher and packaging around them are the author's own work.
