# dotfiles

Cross-platform [`chezmoi`](https://www.chezmoi.io/) configuration for macOS,
Windows, and the k3s `devpod`.

## What This Manages

- **Antigravity discovery manifests** (`~/.gemini/config/{rules,skills,agents,plugins}.json`)
  pointing to the live [`dtavana/haki`](https://github.com/dtavana/haki) checkout:
  - macOS / Windows: `~/Projects/haki`
  - k3s `devpod` (Linux with `~/src` or user `dev`): `~/src/haki`
- **Antigravity `sync-haki` schedule sidecar** (macOS & Windows only):
  0-token `schedule` sidecar that runs `haki/scripts/sync.py` every 30 minutes
  to fast-forward `haki` and `external-plugins.json` repositories safely.
- **Bootstrap hooks** (`run_onchange_after_sync-haki.{sh,ps1}`):
  Clones `haki` if missing (non-fatal if private GitHub auth isn't configured
  yet) and runs `sync.py`.

On the k3s `devpod`, `supervisord` runs `chezmoi update` and
`python3 ~/src/haki/scripts/sync.py` periodically via `haki-sync`.

## Setup

### macOS

```bash
brew install chezmoi
chezmoi init --apply dtavana/dotfiles
```

Enable **Sync Haki & Plugins** once in the Antigravity App under **Automations**.

### Windows (PowerShell)

```powershell
winget install twpayne.chezmoi
gh auth login; gh auth setup-git
chezmoi init --apply dtavana/dotfiles
```

Enable **Sync Haki & Plugins** once in the Antigravity App under **Automations**.

### k3s `devpod`

The `devpod` image bakes in `chezmoi` and runs `haki-sync` automatically.
To enable cloning the private `haki` repo on first setup:

```bash
gh auth login && gh auth setup-git
jj git clone https://github.com/dtavana/haki.git ~/src/haki
```
