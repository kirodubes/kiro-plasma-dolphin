<p align="center">
  <img src="kiro.jpg" alt="Kiro" width="220" />
</p>

# kiro-plasma-dolphin

Default **Dolphin** (KDE file manager) configuration for Kiro — the out-of-the-box
behaviour on the Plasma edition (menubar hidden, places-panel icon sizing). Sibling
to [kiro-plasma-system-settings](https://github.com/kirodubes/kiro-plasma-system-settings),
[kiro-plasma-konsole](https://github.com/kirodubes/kiro-plasma-konsole),
[kiro-plasma-keybindings](https://github.com/kirodubes/kiro-plasma-keybindings) and
[kiro-plasma-servicemenus](https://github.com/kirodubes/kiro-plasma-servicemenus).

## What's in this repo

- `etc/xdg/dolphinrc` — a **minimal** Dolphin config shipped as a system-wide XDG
  default. KDE reads `/etc/xdg/dolphinrc` *beneath* each user's `~/.config/dolphinrc`,
  so the defaults apply to **every** user, are **never** overwritten (a user's own
  change is saved to their home and always wins), and uninstall cleanly. Only the
  intentional keys are set (menubar hidden, full path in titlebar, places-panel icon
  size); everything else falls back to Dolphin's own defaults.
- `etc/skel/.local/share/kxmlgui5/dolphin/dolphinui.rc` — the customised Dolphin
  **toolbar** (adds an **Up** button and **Open Terminal Here**). This is per-user
  KXMLGUI data, so it ships via `/etc/skel` (seeds new accounts) rather than `/etc/xdg`.
- `setup.sh`, `up.sh` — standard Kiro bash scaffold (git identity + sync).

## Installation

### From `nemesis_repo` (recommended)

```ini
[nemesis_repo]
SigLevel = Never
Server = https://erikdubois.github.io/$repo/$arch
```

```bash
sudo pacman -Syu
sudo pacman -S kiro-plasma-dolphin
```

### Manual

```bash
git clone https://github.com/kirodubes/kiro-plasma-dolphin.git
cd kiro-plasma-dolphin
sudo cp -rT etc /etc
```

The file lands in `/etc/xdg/`; the defaults apply to every user automatically. Log
out and back in for them to take effect. To remove, delete `/etc/xdg/dolphinrc` (or
uninstall the package) — each user's own settings in `~/.config/` are untouched.

## Websites

Information : https://kiroproject.be

## Social Media

Youtube : https://www.youtube.com/erikdubois

<!-- KIRO-FUNDING-FOOTER:START — managed by Kiro-HQ/cascade-readme-footer.sh -->
## Help fund Kiro

Everything I build here stays free and open — always. If Kiro or any of these
tools have ever saved you time or taught you something, a small monthly
contribution helps keep the work going. Donations target break-even, nothing
more — the core always stays free for everyone.

- GitHub Sponsors: https://github.com/sponsors/erikdubois
- Patreon: https://www.patreon.com/c/kiroproject
- YouTube memberships: https://www.youtube.com/@ErikDubois/join
- Ko-fi: https://ko-fi.com/erikdubois
- PayPal: https://www.paypal.me/erikdubois
<!-- KIRO-FUNDING-FOOTER:END -->

## License

See [LICENSE](./LICENSE).
