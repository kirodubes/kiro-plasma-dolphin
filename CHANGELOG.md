# Changelog

## 2026.06.20

### What Changed
- Initial repo created in the Kiro ecosystem: default Dolphin configuration for the
  Plasma edition.
- Standard markdown scaffold added (`README.md`, `CHANGELOG.md`, `CLAUDE.md`).
- Canonical bash scaffold copied in (`up.sh`, `setup.sh`) plus `LICENSE`, `kiro.jpg`,
  `.gitignore`.
- `etc/xdg/dolphinrc` — minimal default captured from a configured Plasma box:
  `[General] ShowFullPathInTitlebar=true`, `[MainWindow] MenuBar=Disabled`, and
  `[KFileDialog Settings]` places-icon sizing. Dropped `Version`/`ViewPropsTimestamp`
  (noise) and `[PreviewSettings]` (environment-specific thumbnailer list).
- Git initialised with the kirodubes SSH remote; repo created on GitHub.

### Technical Details
- Delivery via `/etc/xdg/` (XDG cascade), verified honored on a Plasma 6 box with a
  `kreadconfig6` sentinel read-through test. Applies to all users, never overwritten,
  cleanly revertable. Modelled on `kiro-plasma-system-settings`.

### Files Modified
- README.md, CHANGELOG.md, CLAUDE.md (created)
- up.sh, setup.sh, LICENSE, kiro.jpg, .gitignore (copied)
- etc/xdg/dolphinrc (new)
