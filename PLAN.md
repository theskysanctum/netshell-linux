# Venus plan: NetShell for Linux

## Goal

NetShell for Linux is the same product as the Windows NetShell, on Linux. It is
the shell of Venus, the Linux game console OS.

**1:1** means: every feature of the Windows NetShell works on Linux with the
same screens, keys, pad buttons and results. A Windows-only part gets a Linux
backend with the same input and output. Shared code stays shared.

Baseline: `theskysanctum/netstar-launcher`, branch `nightly`, commit `e05ca95`
(2026-12-11). The `stable` branch is the older launcher and is not the target.

## Base and session

- Base: **Fedora Sway Atomic**, built into the Venus image (BlueBuild or bootc).
- **Sway is the one compositor** for both modes. No KDE, no second session.
- Login starts Sway with the Venus config. NetShell starts with it.
- **Console mode:** the same session with the console layout. NetShell overlay
  and bar, NetShell Play full screen, games full screen.
- **Desktop mode:** the same session with normal windows and keybindings.
  NetShell's bar and overlay stay, the way NetShell sits over the Windows
  desktop. Desktop apps are an item on the rail, not a reboot.
- Sway draws no bar, so NetShell's bar is the only bar. There is no taskbar to
  hide, unlike Explorer's taskbar on Windows.
- Games start full screen. Gamescope runs nested for a game when VRR, scaling
  or focus needs it.

## One interface, two backends

Shared code comes from the Windows NetShell: all pages in `src/`, and the
main-process logic for tiles, search, recents, web lists, parental controls,
settings, pointer mapping, keyboard, menus, toasts, sound, pad feed, emulation
wiring, RetroArch keys and NetShell Connect.

Windows-only work moves behind `electron/platform/`. Each module has the same
functions on both systems:

| Module | Functions | Windows backend | Linux backend |
| --- | --- | --- | --- |
| windows | list, focus, close, minimize, maximize, fullscreen, foreground app | `windows.ps1`, `windows.js`, `foreground.js`, `fullscreen.js` | Sway IPC (`swaymsg -t get_tree`), focused view `app_id` |
| bar surface | draw bar, window buttons, step aside on fullscreen | `bar.js`, `taskbar.js` | layer-shell surface (wlr-layer-shell), Sway IPC window list |
| input | pointer, click, scroll, key, text | `sendinput.js` (SendInput), `cursor.js` | virtual mouse and keyboard through `/dev/uinput` |
| pad | read pads, virtual pad, LEDs, triggers | `gamepad.js`: custom SDL3 + ViGEmBus Xbox 360 pad, `leds.js`, `triggers.js` | SDL3 Linux build (hidraw + libusb) + uinput virtual gamepad, DualSense reports over hidraw |
| audio | devices, volume, mute | Core Audio | PipeWire (`wpctl` or PipeWire D-Bus) |
| wifi | radio, scan, connect | Windows WLAN API | NetworkManager D-Bus |
| bluetooth | radio, paired, scan, pair | Windows Bluetooth API | BlueZ D-Bus with a pairing agent |
| power | lock, sleep, sign out, restart, shut down | Windows power API | logind (`systemctl`), `swaylock`, end Sway session |
| status | battery, clock | Windows battery API | `/sys/class/power_supply`, UPower |
| programs | launch, icon, running | `.exe/.lnk/.bat`, Windows icon extraction | `.desktop`, AppImage, Flatpak, icon themes |
| update | check, download, install, restart | Inno Setup + PowerShell helper | Venus image update (one step, rollback) |

## Feature map: Windows to Linux

1. **Launcher overlay.** Tabs (Applications, Games, Hubs, Media, Shopping, and
   the hidden emulation Games tab), chips, search, Recent, add/edit/remove,
   icon cache, fonts, sound and toasts. Same web code. Profile path changes
   from `%APPDATA%\netshell` to `~/.config/netshell` (Venus:
   `/userdata/system/netshell`).
2. **Show and hide.** Windows key, `Ctrl+Alt+Space`, tray icon become Sway
   binds for Super and `Ctrl+Alt+Space`. The guide button still opens the
   launcher. No tray in the console session.
3. **Bar.** Same bar, buttons, counts and icons. Window list, focus,
   maximize, minimize and close come from Sway IPC. The close request uses
   `kill` so the program can still prompt to save. The "close this window?"
   dialog is the same page.
4. **Fullscreen and foreground.** The bar steps aside and the pointer turns
   off when the focused Sway view is full screen or fills the display. Brave
   check uses the Linux `app_id`.
5. **Controllers.** SDL3 Linux build with the same GameControllerDB, the same
   one-pad rule (cable before Bluetooth, last pad wins, no phantom pad,
   hot-plug, Joy-Cons merged, wired Switch pads), and a virtual Xbox-layout
   pad through uinput. Emulators on Linux also read real pads directly. HidHide
   is not needed: hidraw reads the real pad, uinput holds the virtual one.
6. **LEDs and triggers.** The same DualSense output reports, sent over
   `/dev/hidraw*` (udev rule for the user). Per-pad values stay in `leds.json`
   and `triggers.json`.
7. **Pointer from a pad.** Same mapping: left stick, face clicks, right stick
   scroll with coasting, L1/R1, L2/R2, touchpad drag, deadzone and curve,
   held-button release, off on fullscreen. Input goes through uinput. The
   accent-dot `.ani` cursor becomes the system Xcursor, or a CSS pointer in the
   shell (listed difference).
8. **On-screen keyboard.** Same grid, controller loop, `Ctrl+Alt+K` and L3
   toggle, modifier row (Win becomes Super), digits-only PIN keypad, typing
   into the focused window through uinput. Accent and IME text falls back to
   clipboard paste.
9. **Pad feed and pad guard.** Same loopback socket and token in the profile.
   The guard watches the focused view through Sway IPC.
10. **RetroArch wiring.** Same function-key saves and loads, same config
    without menu and hotkey combos, RetroAchievements keys. Config path is
    the Linux one (`~/.config/retroarch` or the Flatpak path); cores come
    from the netstar-core Linux map.
11. **Emulated library and Play.** Same platforms and views. Emulator
    registry gains Linux entries (system, Flatpak, AppImage). Paths stay
    Batocera-style: `/userdata/roms/<system>`, `/userdata/bios`, saves under
    `/userdata/saves`.
12. **Gaming tab.** Steam and Heroic run on Linux unchanged in behavior.
    Lutris and NetShell Play join them. Browser games and the genre strips
    keep the same lists. RetroBat and Playnite are Windows-only; NetShell Play
    with RetroArch is their Linux answer (listed difference).
13. **Applications tab.** `.desktop` entries, AppImage, Flatpak and plain
    programs. Icons come from `Icon=`, the icon theme and pixmaps. Same store
    UI. Store/UWP apps, `.lnk` and `.exe` do not run without Wine (listed).
14. **Web tabs.** Brave on Linux (deb, rpm or Flatpak) opens `--app=` windows,
    one per address, with the same favicon cache. Media player, Hubs, Media
    and Shopping lists are the same files.
15. **Quick controls.** Audio through PipeWire; Wi-Fi through NetworkManager;
    Bluetooth through BlueZ; battery from sysfs. Same panels, same pad
    controls.
16. **Settings, PIN, kiosk.** Same sections and saved values. "Start with
    Windows" becomes "Start with Venus" (always on in the image). The folder
    picker uses Electron's Linux dialog. Games folder, emulators folder and
    drive pools keep working.
17. **Guide panel over a game.** Same card: leave the game, stop the music,
    bring the pointer back. Leaving closes the game window only after the
    panel hides, as on Windows.
18. **Power menu.** Lock (swaylock), Sleep, Sign out (end the Sway session and
    log back in), Restart, Shut down, Exit NetShell. Kiosk rules stay the
    same.
19. **Updates.** NetShell is part of the Venus image and updates with it, in
    one step, with rollback. Outside Venus, the app folder is replaced and
    NetShell restarts. No setup wizard (listed difference).
20. **NetShell Connect.** Same server, port 8787, pairing, WebSocket pages and
    phone app. Clipboard uses `wl-copy`/`wl-paste` instead of PowerShell and
    `clip.exe`. Trackpad, keyboard and notification relay stay the same.
21. **Sibling programs.** NetShell Play, Store, Downloads, RGSX and Escapes
    run from the same repos on NetShell's Electron. Store and Downloads
    install Linux builds; aria2c comes from Fedora; netstar-core gains Linux
    paths and an emulator map.
22. **Installer.** The Inno Setup installer becomes an RPM built into the
    image. A Flatpak or AppImage is optional for other distros.
23. **Profiles and saves.** Same profile registry, first-run migration into the
    first profile **Main**, fullscreen startup picker, `--profile=<id>` and
    `--profile-chosen` flags, and **Settings -> Profiles** section as Windows
    (shared `electron/profiles.js` and `src/profiles/`). The base folder is
    `~/.config/netshell` (Venus: `/userdata/system/netshell`), with
    `profiles.json` and `profiles/<id>/` inside; a profile folder becomes
    Electron's `userData` for that run, so every store follows the profile.
    Shared files stay in the base: `gaming.json`, `api.json`,
    `netshell-connect.json`, `netconnect.json` and the phone app APK, so games,
    BIOS, API keys and Connect stay shared. Per-profile saves live in
    `profiles/<id>/saves/`. RetroArch gets the same `savefile_directory` and
    `savestate_directory` lines in its kiosk append config, pointing at
    `saves/retroarch` and `saves/retroarch/states`. The standalone emulators'
    real save and memory card folders are linked to the active profile's copy
    with symbolic links (no junction on Linux) by
    `electron/platform/linux/saves-linux.js`: PCSX2 (`memcards`, `sstates`),
    DuckStation (`memcards`, `savestates`), Dolphin (`GC`, `StateSaves`) and
    PPSSPP (`PSP/SAVEDATA`, `PSP/PPSSPP_STATE`), in their native or Flatpak
    config and data folders. On Venus `/userdata/saves` itself links to the
    active profile's `saves/` folder, so Batocera-style add-ons and ports keep
    writing to `/userdata/saves` while the files follow the profile. Real
    folders move into the active profile on the first link, as on Windows.
    Saves written beside the ROM (melonDS and the like) stay shared (same
    limitation as Windows).

## Accepted differences (the complete list)

- No Windows key, tray icon or Explorer taskbar. Sway binds replace them.
- RetroBat and Playnite are Windows-only. NetShell Play replaces them.
- No ViGEmBus or HidHide. Kernel hidraw and uinput replace them.
- No `.ani`/`.cur` accent cursor. The system Xcursor or a CSS pointer is used.
- Updates come from the Venus image, not a setup program.
- Store/UWP apps and `.exe`/`.lnk` programs do not run on Linux without Wine.

Any other difference is a bug against this plan.

## Repository layout

```
src/                      shared pages, synced from NetShell nightly
src/fonts/                shared fonts and Material Symbols
assets/                   shared images
electron/                 shared main-process code
electron/platform/        loader and the common interface
electron/platform/win32/  thin wrappers over the existing Windows modules
electron/platform/linux/  sway.js, uinput.js, pipewire.js, networkmanager.js,
                          bluez.js, logind.js, hidraw.js, programs-linux.js,
                          saves-linux.js
vendor/                   SDL3 Linux build, GameControllerDB, licenses
installer/                RPM spec and image hooks
scripts/                  harvest tools and Linux build scripts
test/                     node --test, one file per platform module
PLAN.md                   this plan and the checklist
```

Shared code comes from `netstar-launcher` `nightly` the way `netshell-core` is
vendored: a sync tool copies it here and records the source commit and a hash,
and `--check` reports drift. Shared fixes go to Windows first, then sync here.
Linux-only work stays under `electron/platform/linux/` and `installer/`.

## Sunset add-ons

- Sunset stays the Pygame add-ons app on Batocera. On Venus, NetShell is the
  user interface.
- The catalogs stay the same: `official.json` and `third-party.json`, with
  kinds `script`, `archive` and `github`, and external install scripts.
- Venus reads those catalogs as an add-ons section in NetShell (or a
  NetShell Store source). SkyDisc and later add-ons install with the same
  scripts.
- Scripts detect Venus with `SUNSET_PLATFORM=venus` and call Venus helpers
  instead of Batocera ones: `venus-service` (systemd units), `venus-notify`,
  and a library refresh call for NetShell Play.
- `/userdata` stays: ROMs, saves, BIOS, ports. Night Sky and GDL stay on
  Batocera. SkyDisc carries over: disc tools, builder and a loader service
  rewritten as a systemd unit.
- Add-on rule: write only under `/userdata`, never the system, never an
  overlay save.

## Phases

1. **Baseline and skeleton.** Import the nightly tree. NetShell opens on
   Fedora Sway with its overlay, tabs, tiles, search and settings. The path
   shim works. Done when one tile opens a browser window.
2. **Window layer.** Sway IPC backend, bar with window buttons, focus, close,
   maximize, minimize, fullscreen and foreground detection, close dialog.
   Done when two apps switch and close from the bar.
3. **Input layer.** uinput pointer and keyboard, on-screen keyboard,
   shortcuts. SDL3 pad bridge, uinput virtual pad, GameControllerDB, DualSense
   lights and triggers, pad feed and guard. Done when a pad moves the pointer,
   types text and plays in RetroArch.
4. **System layer.** PipeWire audio, NetworkManager Wi-Fi, BlueZ Bluetooth,
   battery and status, logind power, guide panel. Done when the quick
   controls change volume, join Wi-Fi and pair a headset, and the power menu
   works.
5. **Apps and web.** `.desktop`, Flatpak and AppImage launch and icons, Brave
   per-address windows, Gaming tab, media player. Done when one `.desktop`
   app, one Flatpak app and one web tile all launch.
6. **Sibling programs and core.** Play, Store, Downloads, RGSX and Escapes on
   Linux. netstar-core Linux paths, emulator registry and RetroArch config.
   Done when a ROM starts in RetroArch and returns to Play.
7. **Connect, updates, add-ons.** Connect clipboard, image update and
   rollback, the Venus add-ons section reading the Sunset catalogs, SkyDisc
   install and remove. Done when SkyDisc installs and shows from inside
   NetShell.
8. **Profiles and saves.** Shared registry, startup picker and Settings
   section (`electron/profiles.js`, `src/profiles/`). Linux save links in
   `platform/linux/saves-linux.js`: RetroArch append config, symlinks for the
   standalone emulators' save and memory card folders, `/userdata/saves` on
   Venus. Done when two profiles on one PC keep separate tiles, settings,
   memory cards and RetroArch saves, and the first link moves old saves into
   the profile.
9. **Parity sign-off.** Walk the checklist on the Venus image. Every box is
   ticked or sits under Accepted differences. Done when no box is open.

## Checklist (1:1 with Windows)

- [ ] Shell: overlay, tabs, chips, search, Recent, add/edit/remove, icon cache,
      fonts, theme, sound, toasts
- [ ] Bar: window buttons, counts, icons, focus, maximize, minimize, close
      with confirm, step aside on fullscreen
- [ ] Pointer: moves, clicks, scroll with coast, L1/R1, L2/R2, touchpad,
      deadzone and curve, held-button release
- [ ] On-screen keyboard: grid, L3 and Ctrl+Alt+K, modifiers, PIN keypad,
      types into the focused window
- [ ] Pads: SDL3, hot-plug, cable before Bluetooth, last pad wins, Joy-Cons
      merged, wired Switch pads, GameControllerDB, pad feed, pad guard
- [ ] DualSense lights and triggers, saved per pad
- [ ] Emulation: platform folders, emulator registry, launch, save and load
      panel, RetroAchievements, Play start menu, Exit to NetShell
- [ ] Games tab: launchers, browser games, genre strips
- [ ] Applications: `.desktop`, AppImage, Flatpak, icons, edit and remove
- [ ] Web: built-in sites, one window per address, favicon cache
- [ ] Hubs, Media and Shopping: FMHY and Index lists, cost tabs, media player
- [ ] Parental controls: PIN, Adult lock, lock when put away, wait after wrong
      tries, kiosk
- [ ] Quick controls: audio, Wi-Fi, Bluetooth, battery
- [ ] Settings: every section and value saved in the profile
- [ ] Profiles: startup picker, Settings add/edit/switch/delete, ask-at-start
      switch, 8-profile limit, first-run migration into Main
- [ ] Profile isolation: tiles, settings, theme, parental lock, history and logs
      per profile; games, BIOS, API keys and Connect shared
- [ ] Per-profile saves: RetroArch save and state folders,
      PCSX2/DuckStation/Dolphin/PPSSPP memory cards and states, first link
      moves old saves, melonDS beside-ROM saves shared
- [ ] Guide panel over a game: leave game, stop music, pointer back
- [ ] Power: lock, sleep, sign out, restart, shut down, Exit rules
- [ ] NetShell Connect: port 8787, pairing, clipboard, keyboard, trackpad,
      notifications
- [ ] Sibling programs: Play, Store, Downloads, RGSX, Escapes
- [ ] Update path with rollback
- [ ] Tests pass and the console log has no errors

## Open items

- **Boot loader.** The `nightly` branch has no code named boot loader. Start-up
  is modeled as the Sway session entry plus a systemd user unit. Point to the
  branch or repository if that work lives elsewhere.
- **Browser.** Brave on Linux as the one browser, or Chromium from the image
  as fallback.
- **Gamescope.** Nested per game, or Sway fullscreen only. Measure VRR and
  latency on the test PC.
- **Store and Downloads.** Flatpak, portable folders, or both for Linux
  installs.
- **Flatpak sandbox.** Rules so Flatpak apps can reach `/userdata`, the pad
  feed and the virtual pad.
