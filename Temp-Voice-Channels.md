# Temporary Voice Channels

Join-to-create voice channels. A member joins a **hub** channel, and the bot
creates a voice channel just for them, moves them into it, and makes them its
**owner**. When the last person leaves, the channel is deleted.

---

## How it works

- **The new channel** is named **🔊 *their name*'s channel**. It's created in the hub's category, or the one set with `category`, and copies that category's permissions.
- **The owner can manage their own channel** with `/vc`, and nobody else's.
- **Empty channels are deleted** as soon as the last person leaves.
  - Channels that emptied while the bot was offline are cleaned up when it starts, or the next time someone uses the hub.
  - Channels deleted by hand are simply forgotten.

---

## Set up a hub (admins)

**Create a new hub channel:**

```
/voice create name:➕ Join to Create category:Voice
```

Both options are optional. The name defaults to **➕ Join to Create**.
`category` is a category **name**, created if it doesn't exist.

**Or use an existing voice channel as a hub:**

```
/voice add hub:#Lobby category:Voice
```

Without `category`, temp channels go in the hub's own category.

**Manage hubs:**

| Command | Effect |
| --- | --- |
| `/voice list` | Every hub in this server |
| `/voice remove hub:<pick>` | Stop using a hub **and delete its channel** |
| `/voice audit` | Find hubs whose channel was deleted, with **Prune** and **Restore** buttons |
| `/voice disable-owner-kick` | Stop owners using `/vc kick` |
| `/voice enable-owner-kick` | Let them use it again |

You can have as many hubs as you like.

---

## Owner controls: `/vc`

Run these **in your temp channel's own chat**, while you're connected to it. A
voice channel's chat is the text box inside it.

| Command | Effect |
| --- | --- |
| `/vc name name:<new name>` | Rename your channel |
| `/vc limit limit:<0–99>` | Set how many people can join. `0` means no limit |
| `/vc lock` | Stop anyone new joining. People already inside can stay |
| `/vc unlock` | Let anyone join again |
| `/vc kick member:@Someone` | Disconnect someone from your channel. Admins can turn this off |
| `/vc transfer member:@Someone` | Make someone else in the channel the owner |
| `/vc claim` | Take over the channel. See below |

**Claiming a channel:**

| The owner is… | Who can claim |
| --- | --- |
| Gone from the channel | Anyone in it |
| Still in the channel | Only a **mod** |
| A mod | Nobody. Only that owner's own `/vc transfer` hands it on |

For `/vc claim`, a **mod** means anyone with **Manage Channels**, or a mod role
from `/setup mod-role`. This is the one place Manage Channels counts as mod.

---

## When a hub's channel is deleted

If someone deletes a hub's voice channel in Discord, the bot notices when it
starts and sends an **admin alert** (see [[Admin-Alerts]]) for each one, with
two buttons:

- **Prune:** stop tracking the hub.
- **Restore:** create a new **➕ Join to Create** channel and make it the hub.

The buttons work in the alert channel or from a DM alert. They need **Manage
Channels** in that server. `/voice audit` shows the same options at any time.

---

## Troubleshooting

| What happens | Fix |
| --- | --- |
| *"Run this in #channel's own chat"* | Open the voice channel's chat and run `/vc` there |
| *"You need to be connected to a temporary voice channel"* | Join your temp channel first |
| *"Only the channel owner can do that"* | Ask the owner, or `/vc claim` if they've left |
| *"This channel's hub only allows a limit between…"* | Pick a limit inside that range |
| Joining a hub does nothing | The bot needs **Manage Channels** and **Move Members**, and to be able to see the hub's category |
| An empty channel wasn't deleted | It's retried at the next restart, or the next time someone uses that hub |

Permissions needed: **Manage Channels**, **Move Members**, **Connect** (for
`/vc lock` and `/vc unlock`) and **Manage Roles** (channel permissions). See
[[Permissions]].
