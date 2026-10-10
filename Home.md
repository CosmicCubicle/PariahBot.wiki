# PariahBot Wiki

PariahBot is a self-hosted Discord bot that replaces a stack of single-purpose
bots with one: temporary voice channels, self-service role menus, message
auto-deletion, anti-spam (captcha + honeypot), banned words, giveaways, activity levels,
Twitch and YouTube stream and upload alerts, Instagram post alerts, and admin
alerting.

All per-server state lives in a local SQLite database and is scoped by guild, so
one server's configuration never affects another's.

## Getting started

| Page | What it covers |
| --- | --- |
| **[[Bot-Setup]]** | Creating the Discord application, permissions, and inviting the bot. **Start here.** |
| **[[Host-Installation]]** | Running the bot on a Linux host with `systemd`, plus the optional auto-update job. |
| **[[Permissions]]** | Every permission and intent the bot needs, which feature uses it, and who can run each command. |
| **[[Configuration]]** | The `hom.env` file — every environment variable and what it does. |
| **[[Server-Configuration]]** | Setting the bot up inside a Discord server, in the order that actually works. |
| **[[Banned-Words]]** | Blocking banned words with Discord AutoMod: the lists, custom words, exemptions and reporting. |
| **[[Streamer-Alerts]]** | Twitch and YouTube alerts: API credentials, server setup, what gets announced, and quota limits. |
| **[[Instagram-Alerts]]** | Instagram post alerts: the Meta app and System User token, server setup, and what gets posted. |
| **[[Commands]]** | Every command and subcommand. |
| **[[Troubleshooting]]** | Why a command is missing, a role won't apply, or a feature silently does nothing. |

## The short version

1. Create a Discord application, copy its token and application ID — [[Bot-Setup]]
2. Install it on a host — [[Host-Installation]]
3. Invite the bot, then **drag its role above** any role it needs to hand out
4. In Discord, run `/setup mod-role add` and `/setup member-role` **first** — several features depend on them — [[Server-Configuration]]

> **The single most common setup failure** is role hierarchy. Discord will not
> let a bot grant, remove, or moderate anyone whose highest role sits above the
> bot's own, no matter which permissions you ticked. If role-related features
> fail, check this before anything else.
