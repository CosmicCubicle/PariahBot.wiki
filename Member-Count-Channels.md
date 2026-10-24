# Member Count Channels

Voice channels whose **name** is a live count — `Members: 1,204`, `Humans: 1,180`,
`Patrons: 85`. Members see the name in the channel list but can't open the
channel, so it reads as a label.

```
/membercount add type:Members (people and bots) category:📊 Stats
/membercount add type:Members in a role role:@Patrons template:Patrons: {count}
/membercount list
```

Admin only. The bot needs **View Channel**, **Manage Channels**, **Manage
Roles** and **Connect** — and it needs them **on the counter channel itself**,
not just server-wide. See [Permissions, below](#permissions).

---

## They update every 20 minutes, not instantly

This is the thing to know before setting them up. **Discord rate-limits channel
renames to roughly two per ten minutes per channel.** A counter that updated on
every join would be throttled within seconds and then stop updating silently.

So the bot rewrites every counter on a 20-minute timer, and **there is no
command to refresh one by hand** — one would just spend the budget the timer
needs. Every bot that does this works the same way; the one PariahBot's version
is modelled on was forced off instant updates for exactly this reason.

A counter is also rewritten once at startup, so a restart brings them current
without waiting.

## What can be counted

| Type | Counts | Needs |
| --- | --- | --- |
| Members (people and bots) | Everyone, bots included | — |
| Humans | Members who aren't bots | — |
| Bots | Bots only | — |
| Roles | Roles in the server, not counting `@everyone` | — |
| Channels | Channels, not counting categories | — |
| Members in a role | Members holding one role, one counter per role | — |
| Online members | Members who aren't offline | **Presence intent** |
| Offline members | Members who are offline | **Presence intent** |

**Online and offline need a setting on the host.** They're the only counters
that can't be worked out from what the bot already receives, so they need
Discord's privileged **Presence intent**: the host sets
`MEMBER_COUNT_PRESENCE=true` in `hom.env` and switches **Presence Intent** on in
the Developer Portal (see [[Configuration]] and [[Bot-Setup]]). Without it
`/membercount add` refuses those two and says so. Everything else works with no
extra setup.

Up to **20 counters per server** — each one is a channel in everyone's list and
a rename on every sweep.

## Naming them

`template:` is the channel's name with `{count}` where the number goes. The
number is formatted with thousands separators.

| Template | Shows |
| --- | --- |
| `Members: {count}` | `Members: 1,204` |
| `{count} humans` | `1,180 humans` |
| `👥 \| {count}` | `👥 \| 1,204` |
| `Patrons: {count}/250` | `Patrons: 85/250` |

A template without `{count}` is refused — the channel name would never change.
Change one later with `/membercount rename`.

**For a goal,** put it in the template: `Members: {count}/2000`.

## Using a channel you already have

`/membercount add` makes the channel for you, in the `category:` you pick, and
the reply names what it made. To use a voice channel that already exists, pass
`channel:` instead and nothing is created.

The bot never makes the category — pick one that exists, or leave it out and the
channel lands at the top of the list where you can move it. See
[[Feature-Switches]] for the rule behind that.

## Removing one

`/membercount remove channel:#Members: 1,204` stops it being a counter. **The
channel is left in place**, with whatever name it last had — delete or rename it
yourself. If you delete the channel in Discord instead, the bot notices on its
next sweep and forgets it.

## Permissions

On the **counter channel** (inherited from its category is fine):

| Permission | Why |
| --- | --- |
| **View Channel** | Without it the bot can’t see the channel at all, and the rename fails before any other permission matters |
| **Manage Channels** | Creating the channel, and renaming it on every sweep — the rename *is* the feature |
| **Manage Roles** | Setting the channel's permissions: denying `Connect` to `@everyone` for the lock, and granting the bot its own access |
| **Connect** | To *deny* `Connect` to `@everyone`, the bot has to hold it — Discord only lets you set a permission you already have. Same reason `/vc lock` needs it |

> **Server-wide is not enough.** These have to be *effective on the counter
> channel*. In a server where `@everyone` has no server-wide **View Channel**,
> a channel with no explicit grant is invisible to the bot however many
> permissions its role has. Granting the **PariahBot** role **View Channel**
> server-wide, or on the categories you want it working in, fixes this for
> every feature at once.

No extra gateway intent is needed, except for the online and offline counters
(see above).

## Troubleshooting

| Problem | Why |
| --- | --- |
| The name never changes | Give it 20 minutes — it is never instant. If it still doesn't, see the next two rows |
| The name never changes, and the host log says `Missing Access` | The bot can't see the channel. Open it → *Edit Channel* → *Permissions*, add **PariahBot**, and allow **View Channel**, **Connect** and **Manage Channels**. Most likely in a server where `@everyone` has no server-wide **View Channel** |
| The counter was created but still shows the first number | Its permissions were only half set: `@everyone` was denied `Connect` but the bot never got its own access, so it can't rename what it made. Same fix as the row above |
| Members can join the counter | The bot couldn't set permissions — it needs **Manage Roles** and **Connect**. `/membercount add` warns when this happens |
| Online/offline were refused | The host hasn't set `MEMBER_COUNT_PRESENCE` and switched on Presence Intent |
| The number is far too low | Fixed in #105. The bot now loads the full member list before counting; before that it counted only the members it happened to have seen. If you still see this, the member fetch is failing — the host log says so |
| A role counter shows nothing | The role was deleted. The bot leaves the name alone rather than writing `0` |
| All counters stopped | The feature may be switched off — check `/setup feature list` |
