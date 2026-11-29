# SevenPlasma

**The Windows 7 look and programs for KDE Plasma 6**

> Early test release 0.1. Bug reports are welcome in [Issues](https://github.com/Vigurov/SevenPlasma/issues).

SevenPlasma turns KDE Plasma into Windows 7. It changes the look and also brings the programs: a Control Panel
with dozens of pages, Explorer, Paint, Windows Media Player, Calculator, Snipping Tool, gadgets, Task Manager,
Computer Management, Help and Support, the boot, logon and shutdown screens, and the Windows 7 games.

The project is built on the excellent [AeroThemePlasma](https://gitgud.io/wackyideas/aerothemeplasma) by
**wackyideas** and the AeroShell contributors. The shell, taskbar, Start menu, window frames (SMOD), Aero
effects, logon screen and UAC are their work. SevenPlasma adds its own changes and programs on top.

## What is included

| | |
|---|---|
| **Shell** | AeroThemePlasma with changes: Start menu (with Windows 7 jump lists: a program's tasks and recent files), taskbar, tray, tooltips, desktop, logon and lock screens (including accounts without a password, as in Windows 7) |
| **Explorer** | Dolphin and KIO with changes: command bar, navigation pane (files can be dropped on its folders and disks), libraries, address bar, Open / Save dialogs, Properties, Open with, folder thumbnails; copying into C:\ and other system folders asks "Destination Folder Access Denied" → Continue, as in Windows 7; copying, moving and deleting show the Windows 7 progress window (animated banner, the green bar with its moving glow, More details); several files moved at once (e.g. dropped on the Recycle Bin) leave the folder together, not one by one |
| **Control Panel** | Getting Started, sound, volume mixer, display, personalization, network, firewall, Windows Update (with its notification-area icon when updates are waiting), Action Center, user accounts, backup, fonts, indexing, accessibility, performance and the Experience Index, devices and printers… |
| **Administrative tools** | Computer Management, Event Viewer, Disk Management, Windows Firewall with Advanced Security, Device Manager, Task Manager, Resource Monitor |
| **Accessories** | Calculator, Notepad, Paint, Snipping Tool, Sticky Notes, Character Map, On-Screen Keyboard, Magnifier, Photo Viewer, Windows Media Player 12, Windows Media Center (music, pictures, videos and the games as extras; TV needs a tuner and is not set up), Windows DVD Maker (real DVD-Video discs with the menu styles of Windows 7, slide shows with music), gadgets, Run |
| **Help and Support** | the Windows 7 Help window (Start menu → Help and Support) instead of KDE's online manual |
| **Keyboard** | the shortcuts of Windows 7 (Win+E, Win+R, Win+P, Win+U, Win+L, Win+arrows, Ctrl+Shift+Esc, Print, Alt+Space…); KDE's own extra shortcuts are turned off |
| **Several screens** | Win+P display switcher (Computer only, Duplicate, Extend, Projector only); a screen connected later gets the same background |
| **Graphics cards** | NVIDIA Control Panel, AMD Catalyst Control Center, Intel HD Graphics: only the one for your graphics card is shown |
| **Boot** | "Starting Windows", "Welcome", "Shutting down…" |
| **Games** | Minesweeper, Solitaire, Spider Solitaire, Chess, Mahjong, Purble Place and more, from your Windows 7 image via Wine |

## Why a Windows 7 image is needed

SevenPlasma contains **no Microsoft files**, only code. Icons, sounds, the Segoe UI fonts, wallpapers, the boot
animation, program pictures and the games are extracted **on your computer from your own copy of Windows 7**
(`install.wim` in the ISO), following the recipes in `extract/recipes.json`. Without an image the theme still
installs, with AeroThemePlasma's icons and sounds and the free Selawik font, but without the games.

## Where to get a Windows 7 image

Microsoft no longer offers Windows 7 for download (support ended in 2020), and SevenPlasma does not link to
copies of it. Use one you are entitled to:

- **your own Windows 7 disc** (retail box or the one that came with a computer); make an ISO of it, e.g.
  `dd if=/dev/sr0 of=Windows7.iso`;
- **a Microsoft subscription** of your work or school (MSDN / Visual Studio), where Windows 7 images are often
  still available.

Windows is not installed or activated: no product key is needed, only the files in the image are read. Any
edition, language and architecture works (tested with 64-bit Ultimate and 32-bit Professional SP1, which give
the same result). Without an image SevenPlasma installs with free replacements and without the games.

## Installation

Three systems are supported, tested on clean installs:

- **Kubuntu 26.04** (Plasma 6.6, X11 session): everything described here;
- **Arch Linux** (Plasma 6.8, Wayland session; Plasma 6.8 has no X11 session): everything described here,
  with the few differences listed in [Known limitations](#known-limitations);
- **Fedora 45 KDE Plasma Desktop** (Plasma 6.8, Wayland session): the same as on Arch.

You need your Windows 7 image (`.iso`, see above) and an internet connection. The steps are the same on both
(the pictures are from Kubuntu).

**1.** Open a terminal (**Konsole**, in the application menu) and type these commands, pressing Enter after each:

```bash
git clone https://github.com/Vigurov/SevenPlasma.git
cd SevenPlasma
./install.sh --iso ~/Downloads/Windows7.iso
```

Instead of `~/Downloads/Windows7.iso` write where your image is. When the installer asks
`Continue? [Y/n]`, press Enter, then type your password (the terminal shows nothing while you type it).

![Starting the installer](docs/images/install-1-start.png)

**2.** The installer installs the packages and takes the Windows 7 resources from your image. When GitHub has
already built SevenPlasma for exactly your system (the distribution and its versions of Plasma, KDE Frameworks and
Qt), it downloads that and compiles nothing: **about 5 minutes**. Otherwise it builds AeroThemePlasma, the patched
Dolphin / KIO / Kvantum and the programs on your computer: **10–40 minutes**. When it says `Done`, restart the
computer.

![The installer has finished](docs/images/install-2-done.png)

**3.** The logon screen is now the Windows 7 one, with the AeroThemePlasma session already selected
("AeroThemePlasma (X11)" on Kubuntu, "AeroThemePlasma" (Wayland) on Arch and Fedora). On Fedora the logon
screen is SDDM's (Fedora's own Plasma Login Manager comes back when SevenPlasma is removed).
Type your password and press Enter.

![The logon screen](docs/images/install-3-logon.png)

**4.** The first login sets everything up by itself (wallpaper, taskbar, Start menu, effects, keyboard
shortcuts), with no wizards or questions. A few minutes later the Windows Experience Index of your computer is
rated in the background, as on a new Windows 7 (Control Panel → System shows it).

The first login also turns off background helpers of KDE and the distribution that Windows 7 has no counterpart
of, so the desktop needs less memory after login (measured: Fedora 1.88 → 1.44 GB, Kubuntu 1.32 → 1.22 GB): calendar reminders, which start
Akonadi (the mail and calendar store of KDE programs with its database), screen sharing for X11 programs
(xwaylandvideobridge), KDE Connect, the crash report pop-ups (abrt, apport) and KDE's push messages. Nothing is
uninstalled: KMail and Kontact start Akonadi themselves when you open them, and KDE Connect and the calendar
reminders can be turned back on in Control Panel → Programs → Turn Windows features on or off. The notification
area loads only the items Windows 7 has a counterpart of.

Full-screen games are not allowed to switch the compositor off (KWin's "Allow applications to block
compositing"), so the Start menu and the taskbar opened over a game keep their glass instead of turning black.

On a computer without graphics acceleration (software rendering, for example a virtual machine without 3D or a
missing graphics driver) the first login also picks "Let Windows choose what's best for my computer" in Control
Panel → System → Advanced system settings → Performance: glass, window animations and Aero Peek are off there, as
Windows 7 used its Basic look without a proper display driver. "Adjust for best performance" turns all effects off
on any computer; "Adjust for best appearance" turns them back on.

![The desktop after the first login](docs/images/install-4-desktop.png)

Options: `--no-games` (no games), `--no-forks` (no patched Dolphin / KIO / Kvantum), `--yes` (no questions),
`--from-source` (build everything here even when a prebuilt version for your system exists),
`--boot-splash` (Arch only: also turns on the "Starting Windows" boot screen, which needs a Plymouth hook in the
initramfs and the `splash` kernel option; the uninstaller puts both back. On Kubuntu and Fedora the boot screen is
always installed).
If the Dolphin / KIO / Kvantum versions on your system differ from the tested ones, those parts are skipped
with a warning. The installer speaks Ukrainian on a Ukrainian system and English otherwise. If it stops
(for example the internet connection dropped), just run `./install.sh` again.

## Removing

`./uninstall.sh` puts the computer back the way it was before the install:

- SevenPlasma's programs, resources and services are removed;
- the files of AeroThemePlasma and of the patched Dolphin / KIO / Kvantum / libplasma are removed, and the
  original packages of your distribution are reinstalled;
- the boot screen, the logon screen and session, the keyboard and account settings are as before;
- the KDE background helpers the first login turned off start again;
- your Plasma settings from before the install (theme, panel, wallpaper, shortcuts...) come back at the next
  login. Changes you made to them while SevenPlasma was installed are not kept;
- if you agree, the packages installed only for building SevenPlasma are removed too. Updates of system
  packages the installer brought in stay.

**1.** Open a terminal in the SevenPlasma folder and start the uninstaller. Press Enter to confirm, then type
your password:

```bash
cd SevenPlasma
./uninstall.sh
```

![Starting the uninstaller](docs/images/uninstall-1-start.png)

**2.** It asks whether to remove the packages installed for building SevenPlasma, then shows the list:
press Enter both times (or answer `n` to keep them).

![Removing the build packages](docs/images/uninstall-2-packages.png)

**3.** When it says `Done`, restart the computer.

![The uninstaller has finished](docs/images/uninstall-3-done.png)

**4.** The logon screen and session are your usual ones again, and your Plasma settings come back when you
log in.

![Back to the usual logon screen](docs/images/uninstall-4-back.png)

The state from before the install is kept in `~/.local/share/sevenplasma-backup` (made by the first
`install.sh`; installs made with an older version have none, then only SevenPlasma's own files are removed).

## Repository layout

- `apps/` – our programs (Qt 6 / KDE Frameworks 6) and Plasma widgets
- `patches/` – our changes to AeroThemePlasma, Dolphin, KIO, Kvantum and libaero-qt; the versions they apply
  to are listed in `patches/BASES.txt`
- `extract/` – extraction of resources from the Windows 7 image (`seven-extract.py`, `recipes.json`), of the
  Kvantum themes (`kvbuild.py`) and of the boot screen (`plymouth-build.py`)
- `kvantum/` – Kvantum themes without pictures (`kvbuild.py` puts them back)
- `boot/`, `data/` – boot screen, launchers, services, settings
- `tools/` – developer tools (finding the sources of resources in Windows, generating the patches)

## Known limitations

- Plasma 6.6 (Kubuntu 26.04, X11) and Plasma 6.8 (Arch Linux, Fedora 45, Wayland) only; other versions and distributions
  are not supported yet.
- On Arch and Fedora (Plasma 6.8, Wayland):
  - on Arch the "Starting Windows" boot screen is only installed with `--boot-splash` (it changes the initramfs and the
    kernel options);
  - after the password the screen stays black for about a second before "Welcome";
  - "Digital Vibrance" / hue of the graphics card panels are made with an ICC profile of the screen, and the lower
    resolutions of a laptop panel with KWin's scale (Wayland gives programs no other way);
  - the Snipping Tool takes its pictures through Spectacle (installed with SevenPlasma);
  - on Fedora the firewall is firewalld: Windows Firewall (on / off, allowed programs, restore defaults) works with it,
    the rules of "Windows Firewall with Advanced Security" can be seen but changed only with ufw (Kubuntu, Arch).
- Copying, moving, new folders and renaming in C:\ and other system folders go through kio-admin after the
  UAC password prompt; files and folders made there belong to the administrator (root). Deleting there is not done
  as administrator yet, and declining the password prompt shows "Access denied" with Retry / Cancel (Windows 7 just
  stops).
- The banner animation of the copy window (the flying sheets) is a Windows 7 vector animation that SevenPlasma
  cannot draw yet: the window shows the banner's colours without the sheets. The progress bar, its moving glow and the
  rest of the window are as in Windows 7.
- Windows DVD Maker makes still menus in the styles of Windows 7 (the moving menus of the original are not drawn);
  burning needs dvdauthor and growisofs (installed with SevenPlasma) and a DVD burner.
- Every interface picture comes from your Windows 7 image or is drawn by SevenPlasma; the pictures of the
  graphics card panels, Microsoft Office and WinRAR are not in Windows 7 (the panels use your Linux driver's
  icons).
- Translations of the programs: English and Ukrainian (the language follows the system, like the display language of
  Windows 7). More languages are welcome: add `apps/<program>/i18n/<lang>.ts` (Qt Linguist) for the programs and
  `apps/seven-common/i18n/sevenplasma/<lang>.po` (gettext) for the shell, Explorer and the file dialogs.

## Credits and licence

[AeroThemePlasma](https://gitgud.io/wackyideas/aerothemeplasma) and the [AeroShell](https://gitgud.io/aeroshell)
repositories (wackyideas, catpswin56 and others), [dolphin-aero and libaero-qt](https://gitgud.io/atmk), KDE,
[Kvantum](https://github.com/tsujan/Kvantum).

SevenPlasma is distributed under the **GNU AGPL-3.0** licence (see `LICENSE`), like AeroThemePlasma.
Microsoft, Windows and Windows 7 are trademarks of Microsoft Corporation; SevenPlasma is not affiliated with
Microsoft. All Windows resources belong to Microsoft and are used only from your own copy of Windows.
