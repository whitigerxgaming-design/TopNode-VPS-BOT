# Trade Host VPS Bot — LXC Edition

Fully automated Discord bot for managing LXC/LXD-based VPS containers — creation, resizing, suspension, port forwarding, multi-node support, and admin controls, all from Discord.

## Requirements

- A fresh Ubuntu or Debian server (root access)
- A Discord Bot Token ([Discord Developer Portal](https://discord.com/developers/applications))
- Your Discord User ID (main admin)
- `git` installed (`sudo apt install git -y` if missing)

## Installation

Upload `bot.py` and `install.sh` to the same folder on your server, then run as root:

```bash
chmod +x install.sh
sudo ./install.sh
```

Then follow the prompts:
1. Choose your OS (Ubuntu / Debian).
2. Enter your **Discord Bot Token**.
3. Enter your **Admin Discord ID(s)** (comma-separated for several, or press Enter to skip).

The owner admin **`1471458720520208548`** is always added automatically as a main admin, whatever you enter, and cannot be removed with `!rm-admin`.

The script will:
- Install and initialize LXD/LXC
- Install Python 3, pip, and required packages (`discord.py`, `requests`)
- Copy `bot.py` to `/root/bot.py`
- Create and enable a `bot.service` systemd unit so the bot runs 24/7 and restarts on failure or reboot

## Managing the Bot

| Action | Command |
|---|---|
| Check status | `systemctl status bot` |
| View live logs | `journalctl -u bot -f` |
| Restart | `sudo systemctl restart bot` |
| Stop | `sudo systemctl stop bot` |
| Disable autostart | `sudo systemctl disable bot` |

## Configuration

Environment variables are set directly in `/etc/systemd/system/bot.service`. After editing that file, apply changes with:

```bash
sudo systemctl daemon-reload
sudo systemctl restart bot
```

Key variables:

| Variable | Description | Default |
|---|---|---|
| `DISCORD_TOKEN` | Your bot's token | — (required) |
| `MAIN_ADMIN_ID` | Extra main admin ID(s), comma-separated. The owner `1471458720520208548` is always included | owner only |
| `BOT_NAME` | Display name used in embeds | `Trade Host` |
| `PREFIX` | Command prefix | `!` |
| `VPS_USER_ROLE_ID` | Role ID granted to VPS owners | — |
| `DEFAULT_STORAGE_POOL` | LXD storage pool name | `default` |

## Admin Management

- `!admin-add @user` / `!admin-remove @user` — manage regular admins by mention (main admin only). Requires the user to be in the server.
- `!add-admin <user_id>` / `!rm-admin <user_id>` — manage **main admins** by raw Discord ID (main admin only). Works even if the user isn't in the server yet. At least one main admin is always kept.
- `!admin-list` — shows all main admins and regular admins.

Multiple main admins are stored in the database (seeded from `MAIN_ADMIN_ID`), so changes made with `!add-admin`/`!rm-admin` persist across restarts.

## Notes

- The bot runs as **root** because it directly manages LXC containers via `lxc`/`lxd` — keep the bot token and server access secured.
- `vps.db` (SQLite) is created automatically in `/root` on first run and stores nodes, VPS records, admins, and settings.
- Run `!help` in Discord after the bot is online to see the full command list.
