# CLAUDE.md — kiro-plasma-dolphin

## Project overview

See [README.md](./README.md). Ships the default **Dolphin** (KDE file manager)
configuration for Kiro's Plasma edition.

## Current state

Created 2026-06-20. Standard Kiro bash scaffold (`up.sh`, `setup.sh`) plus the
three required markdown files. `etc/xdg/dolphinrc` ships a **minimal** default —
captured from a configured Plasma box, trimmed to the intentional keys:
`[MainWindow] MenuBar=Disabled` and the `[KFileDialog Settings]` places-icon sizing.
Deliberately dropped: `[General] Version`/`ViewPropsTimestamp` (cache noise) and
`[PreviewSettings] Plugins` (environment-specific — Dolphin enables installed
thumbnailers by default, so freezing the list is a footgun).

## Patterns & decisions

- **Mixed delivery, by file type:**
  - `dolphinrc` (KConfig) → `/etc/xdg/` (XDG cascade): all users, never overwritten,
    cleanly revertable. Verified on a Plasma 6 box via `kreadconfig6` sentinel test.
  - `dolphinui.rc` (KXMLGUI toolbar/menu, per-user *data*) → `/etc/skel/.local/share/
    kxmlgui5/dolphin/`. The cascade doesn't serve KXMLGUI ui.rc files, so the toolbar
    customisation seeds new accounts via skel. Note: Dolphin (KF6) on the box writes
    this to the `kxmlgui5` dir, so we ship to that exact path. See
    [[kde-config-delivery-and-servicemenus]].
- Bash scripts follow the canonical Kiro template — see
  [up.sh](/home/erik/Insync/Kiro/Kiro-HQ/up.sh) / [setup.sh](/home/erik/Insync/Kiro/Kiro-HQ/setup.sh).

## Next steps

- Add the build recipe under `~/KIRO-PKG-BUILD-APPS/` so it ships a
  `kiro-plasma-dolphin` package (copies `etc/` into the package).

Open work for the ecosystem lives in
[HQ/MASTER_TODO.md](/home/erik/Insync/Kiro/Kiro-HQ/MASTER_TODO.md) — no per-repo TODO.md.
