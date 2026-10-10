# Admin Dashboard

A web page where the bot's **owner** sees how the bot is doing and changes
most settings for **every server** it's in, without typing slash commands.
It runs on the machine that runs the bot, and you sign in with Discord.

It's **off by default.**

---

## What you can do in it

**Status:**
- the bot's account, how long it's been up, and its Discord latency
- memory, Node version and the deployed git commit
- how many servers it's in
- which integrations are set up (Twitch, YouTube, Instagram, command log channel)
- any RSS feeds that are failing
- pending temporary bans

**For each server:**

| Tab | Shows | Lets you change |
| --- | --- | --- |
| **General** | Missing bot permissions, alert channel and DM recipients, member/streamer/mod roles | All of those |
| **Banned words** | On/off, lists, custom words | Turn on/off, pick lists, add/remove words. AutoMod updates straight away |
| **Stream, Instagram & RSS** | Each feature's channel, ping role, custom message and list | All of those, and add/remove streamers, accounts and feeds |
| **Auto-delete** | Every channel it's on in | Set or turn off |
| **Moderation** | Automatic timeouts, appeal note, temporary bans, the latest 25 cases | Automatic timeouts, appeal note, remove a case |
| **Voice** | Live temp channels (owner, members, limit, locked), owner controls, every hub and its settings, hubs whose channel was deleted | Close or transfer a live channel, switch owner controls, edit/remove/restore hubs, add an existing channel as a hub, create a new hub |
| **Giveaways & more** | Active giveaways, verification and honeypot, level leaderboard | End a giveaway, disable verification or the honeypot |

**Stays in Discord:** setup messages (`/security … setup`, role menus) and
actions against members (`/mod`). Those need a moderator's judgement, and
Discord's own permission checks. Voice is the one area the dashboard
creates and deletes channels in: hubs, and closing temp channels.

Every change made in the dashboard is written to the command audit log, as
`dashboard <action>` by you. See [[Admin-Alerts]].

---

## Turn it on

### With the setup script (recommended)

Run (or re-run) the setup script on the bot's host:

```bash
sudo ./deploy/setup.sh
```

After the bot token and IDs, it asks:

```
Set up the admin dashboard (a web page for the bot owner)? [y/N]: y
Dashboard port [8080]:
Discord client secret:
```

- **Port:** any free port from 1024 to 65535. 8080 is fine.
- **Client secret:** from the [Discord Developer Portal](https://discord.com/developers/applications) → your application → **OAuth2** → **Client Secret**. If none is shown, choose **Reset Secret**. Treat it like the bot token. It's typed hidden, and pressing Enter on a re-run keeps the current one.

At the end it prints the exact redirect URL to register (next step), and
the SSH tunnel command for your host.

Running it again later lets you **keep**, **change** or **turn off** the
dashboard. Other settings are left alone.

### By hand

Add to `/opt/PariahBot/hom.env`:

```dotenv
DASHBOARD_PORT=8080
DISCORD_CLIENT_SECRET=your-client-secret
```

Then `sudo systemctl restart pariahbot.service`. See [[Configuration]] for
the two optional overrides.

### Register the redirect URL (once)

In the Developer Portal → your application → **OAuth2** → **Redirects**,
add exactly:

```
http://localhost:8080/auth/callback
```

Use your own port if it isn't 8080. Click **Save Changes**. Without this,
Discord refuses the sign-in with *"Invalid OAuth2 redirect_uri"*.

### Check it started

```bash
sudo journalctl -u pariahbot.service -n 30
```

Look for `Dashboard: listening on http://127.0.0.1:8080`. If it says
`Dashboard: … — the dashboard is off`, the line says what's missing.

---

## Open it

The dashboard listens on **127.0.0.1 only**, so it can't be reached from
the network directly.

**On the bot's host itself:** open `http://localhost:8080`.

**From another computer:** open an SSH tunnel to the host, then use your
own browser:

```bash
ssh -L 8080:localhost:8080 you@your-bot-host
```

Leave that running, and open **http://localhost:8080** on your computer.
The tunnel carries it to the bot's host, encrypted. This works the same in
Windows PowerShell, macOS and Linux terminals. Close the SSH session to
close the tunnel.

Then choose **Sign in with Discord**, and approve the sign-in. It only asks
for your username, nothing else.

### Who can sign in

Only the **bot's owner**:
- **A personal application:** the account that owns it in the Developer Portal.
- **An application owned by a team:** every member of that team.

Anyone else is turned away. It's checked again on every page load and
change, so removing someone from the team locks them out within five
minutes. A session lasts 12 hours, then you sign in again.

---

## Settings

| Variable | Default | What it does |
| --- | --- | --- |
| `DASHBOARD_PORT` | (off) | Turns the dashboard on, on this port |
| `DISCORD_CLIENT_SECRET` | — | Needed for Discord sign-in |
| `DASHBOARD_HOST` | `127.0.0.1` | The address it listens on. Leave it alone unless you know you need it |
| `DASHBOARD_PUBLIC_URL` | `http://localhost:<port>` | The address you open it at, if it isn't that. The redirect URL is this plus `/auth/callback` |

### Opening it by name on your network instead

To open it straight from your network as e.g. `http://bothost.lan:8080`,
with no tunnel, set both of these in `hom.env` and restart:

```dotenv
DASHBOARD_HOST=0.0.0.0
DASHBOARD_PUBLIC_URL=http://bothost.lan:8080
```

Then register `http://bothost.lan:8080/auth/callback` as the redirect URL.
Discord accepts a plain-`http` local name like this.

- **Use exactly that address.** The dashboard only answers to the name in
  `DASHBOARD_PUBLIC_URL`. Opening it by IP address is refused
  (`Unknown host`), which stops other websites from reaching it by DNS
  tricks.
- **The trade-off:** anyone on your network can reach the sign-in page, and
  traffic to it isn't encrypted. Only the bot's owner can get in, but the
  SSH tunnel is the safer choice.

---

## Security

- **Local only by default:** it listens on 127.0.0.1, and remote use goes through your SSH login.
- **Sign-in through Discord.** The dashboard never sees your password, and only asks for your username. It doesn't keep Discord's access token.
- **Sessions are a signed, HttpOnly cookie**, valid for 12 hours. Changing the client secret signs everyone out.
- **Forged requests are refused:**
  - changes need the dashboard's own header, from its own page
  - requests for any other host name are refused, which stops a malicious website from talking to it
- **Strict browser security headers:** the page can't load outside scripts or be framed by another site.
- **IDs are checked:** every channel, role and user the page sends is checked against that server before it's used.
- **Every change is in the audit log.**

---

## Troubleshooting

| What happens | Fix |
| --- | --- |
| The page doesn't load | Is the SSH tunnel open, on the right port? Does the log show `Dashboard: listening`? |
| *"Invalid OAuth2 redirect_uri"* on Discord | Register the redirect URL exactly, port included, and save |
| *"Discord refused the sign-in"* | The client secret is wrong or was reset. Put the current one in `hom.env` and restart |
| *"Only the bot's owner can use this dashboard"* | Sign in with the account that owns the application, or add yourself to its team |
| *"That sign-in link expired"* | You took more than 10 minutes, or opened it twice. Start again from the page |
| `Unknown host` | You opened it at an address it doesn't know, such as its IP address. Use exactly `http://localhost:<port>` or your `DASHBOARD_PUBLIC_URL` |
| A change fails with a permission message | The bot is missing a permission in that server. The **General** tab lists what's missing |
| `couldn't listen on 127.0.0.1:8080` in the log | Something else uses that port. Pick another `DASHBOARD_PORT` and update the redirect URL |
