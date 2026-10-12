# Host Installation

Running PariahBot on a Linux host under `systemd`. Complete
[[Bot Setup|Bot-Setup]] first — you'll need the token and application ID during
this.

Prefer Docker? [[Container Installation|Container-Installation]] runs the same
bot from the published image, and compares the two. On AWS or Azure, start with
[[AWS Hosting|AWS-Hosting]] or [[Azure Hosting|Azure-Hosting]], which set up the
machine and then come back here.

## Requirements

- A Linux host with `systemd`. The script uses `apt-get`, so Debian or Ubuntu; anywhere else it stops before changing anything
- Node.js 24+ — the script installs it via `nvm`, you don't need it beforehand
- `sudo` access from a normal (non-root) user account

> **On `better-sqlite3`:** it is pinned to `12.11.1` in `package.json`
> deliberately — the last release shipping a prebuilt binary. 13.0.0+ compiles
> from source on every install, which needs a C/C++ toolchain this deployment
> doesn't provision. If the Node floor is ever raised, check that package's
> releases for a version whose prebuilds cover the new minimum **before** bumping
> it.

## Install

Run with `sudo` **from your normal user account** — that account becomes the one
the bot runs under, so don't `su` to root first:

```bash
git clone https://github.com/CosmicCubicle/PariahBot.git
cd PariahBot
sudo ./deploy/setup.sh
```

The script:

1. Installs system packages (`ca-certificates`, `curl`, `git`). No compiler is needed: see the `better-sqlite3` note above
2. Copies the repo to `/opt/PariahBot` (when run from elsewhere) and gives it to the invoking user
3. Installs Node.js 24 via `nvm` and production dependencies (`npm ci --omit=dev`)
4. Creates `/opt/PariahBot/hom.env` from `.env.example` on first run (mode `600`), then prompts for the bot token (hidden) and application ID, and optionally a test server ID. **Leave the server ID empty in production** so commands register in every server; set it only for a test server, where commands appear instantly (see [[Configuration]]). Rerunning keeps existing values unless you enter new ones, and typing `none` clears the server ID
5. Offers to set up the [[Admin-Dashboard]]: a port, the Discord client secret (hidden), and an optional public address for a Cloudflare Tunnel. Rerunning lets you keep, change or turn it off, and the end of the run prints the redirect URL to register and the SSH tunnel command
6. Registers and enables `pariahbot.service`
7. Offers to install the auto-update job below
8. Registers the slash commands and starts the service

**Rerunning it is safe** — existing configuration is preserved and every step is
idempotent.

It refuses to run while the same bot (the same token) is running in a container
from [[Container Installation|Container-Installation]], because two copies would
both answer every command and both run moderation, alerts and pollers. Moving
from `systemd` to the container is covered on that page.

## Auto-update job (optional)

Answering yes to the cron prompt installs:

- `/usr/local/sbin/pariahbot-sync` — the update script
- `/etc/sudoers.d/pariahbot-sync` — a narrowly scoped rule allowing **only** `systemctl restart pariahbot.service`
- a crontab entry running it every 15 minutes

Each run fetches the tracked branch and, **only if the remote actually moved**:

1. hard-resets to it
2. reinstalls dependencies if `package-lock.json` changed
3. re-registers commands if anything under `commands/` changed
4. restarts the service

Output is appended to `/opt/PariahBot/sync.log`. Answering no removes both files
if they already exist.

To sync immediately rather than waiting, run it as the bot user (not root — it
relies on that user's `nvm`):

```bash
/usr/local/sbin/pariahbot-sync
```

### Changing the tracked branch

The branch is baked into the sync script and the crontab entry. To point it at a
different branch, edit both:

```bash
crontab -l                      # see the current entry
crontab -e                      # change the branch name
sudo nano /usr/local/sbin/pariahbot-sync   # BRANCH=... near the top
```

## Operations

```bash
sudo systemctl status pariahbot.service     # is it running?
sudo systemctl restart pariahbot.service
sudo journalctl -u pariahbot.service -f     # live logs
tail -f /opt/PariahBot/logs/commands.log    # command audit log
tail -f /opt/PariahBot/sync.log             # auto-update log
```

## Data and backups

Everything the bot remembers lives in one file:

```
/opt/PariahBot/data/pariahbot.sqlite
```

Every server's settings are in there, keyed by server. That covers:
- roles, alerts, voice hubs and role menus
- auto-delete and `/security`
- banned words, the streamer list, Instagram accounts and RSS feeds
- moderation cases, warnings and temporary bans
- giveaways and levels

Back up that file, plus `hom.env` for the credentials, and you can rebuild
the host from scratch.

The database is in WAL mode, so a plain copy while the bot is running can
miss recent writes. Stop it for the moment it takes to copy:

```bash
mkdir -p ~/pariahbot-backup
sudo systemctl stop pariahbot.service
cp /opt/PariahBot/data/pariahbot.sqlite* ~/pariahbot-backup/
sudo systemctl start pariahbot.service
```

The `*` copies the `-wal` and `-shm` files that sit beside it, when present.

The schema migrates itself on startup — the bot adds any missing tables and
columns when it boots, so pulling a newer version never needs a manual migration
step.

## Next

- Configuring the bot inside Discord → [[Server Configuration|Server-Configuration]]
- Something not working → [[Troubleshooting]]
