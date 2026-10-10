# Server Roles

Three roles that PariahBot's features depend on, set with `/setup`. **Set these
first.** Several features won't work without them.

| Role | How many | What it's for |
| --- | --- | --- |
| **Mod roles** | Any number | Who can use the bot's admin commands, besides Administrators |
| **Member role** | One | What [[Verification]] grants, and who can see [[Role-Menus]] channels |
| **Streamer role** | One | Who can link their own channel for [[Streamer-Alerts]] |

All `/setup` commands are admin-only.

---

## Mod roles

```
/setup mod-role add role:@Moderators
/setup mod-role add name:Helpers color:Green
/setup mod-role remove role:@Helpers
/setup mod-role list
/setup mod-role clear
```

Members holding any mod role:

- **can use every admin command**, the ones marked *(Admin)*
- **are never removed by the [[Honeypot]]**
- **can force-claim a temp voice channel** with `/vc claim`, and can't have theirs claimed (see [[Temp-Voice-Channels]])
- **can still see the screening channel** when [[Verification]] hides it

Discord's **Administrator** permission always counts as admin, with or without
a mod role. **Manage Channels alone does not.**

---

## Member role

```
/setup member-role role:@Members
```

- **[[Verification]] grants it** when someone passes, and refuses to run until it's set.
- **`/roles apply-channel-defaults` uses it** to decide who can see a role-menu channel. Without one, everyone can.

---

## Streamer role

```
/setup streamer-role role:@Streamer
```

Members with it can link their own Twitch or YouTube channel with `/streamers
link`. Their alerts stop if they lose the role. Admins can add channels without
it. See [[Streamer-Alerts]].

---

## Options

`member-role`, `streamer-role` and `mod-role add` all work the same way. Give
**exactly one** of:

| Option | Effect |
| --- | --- |
| `role` | Use an existing role |
| `name`, plus optional `color` | Create a new role with that name. `color` is a hex code (`#3498db`) or a Discord colour name (`Red`, `DarkBlue`, `Blurple`) |
| `clear: true` | Unset it (`member-role` and `streamer-role` only) |

Creating a role needs the bot to have **Manage Roles**. Choosing an existing
one doesn't. See [[Permissions]].
