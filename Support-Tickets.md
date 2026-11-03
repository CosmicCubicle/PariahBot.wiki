# Support Tickets

Private conversations between a member and the staff. Each ticket is a
numbered private thread (`#0001`, `#0002`, …) that only the member who opened
it and the staff can see.

---

## Set it up (admins)

1. Make sure the staff are set: tickets add everyone with a mod or admin role (`/setup mod-role add`, `/setup admin-role add`). See [[Server-Roles]].
2. Pick an existing text channel for tickets, and run:

```
/ticket setup channel:#support log-channel:#ticket-log
```

`log-channel` is optional. When set, it records who opened, claimed, closed
and reopened each ticket. The bot doesn't create either channel: tickets are
threads inside `#support`, so your channel list doesn't grow with every ticket.

The bot posts an **Open a ticket** panel in that channel. Running setup again
refreshes the panel, or moves it if you name a different channel, and keeps
the log channel unless you name a new one. `/ticket clear-log` stops logging;
`/ticket disable` removes the panel.

---

## How it works

- **Opening:** a member presses **Open a ticket**, or runs `/ticket open`, and fills in a subject and optional details. They must be able to see the ticket channel.
- **The thread** is named after the number and subject, for example `#0007 · Can't verify`. The member is added, and so is every member of the mod and admin roles. The member can't invite anyone else.
- **Claim** (staff) marks a ticket as yours, so other staff know it's handled. `/ticket unclaim` releases it.
- **Close** works for the member who opened it and for any staff member. The thread is locked and archived, so posting in it can't reopen it. Staff can reopen it with `/ticket reopen number:7`.
- **`/ticket add`** and **`/ticket remove`** (staff) change who's in a ticket. The opener can't be removed; close the ticket instead.
- **`/ticket list`** (staff) shows open tickets, or closed or all, newest first, with who opened and who claimed each.
- **Numbers count up per server.** Once a ticket has a number, it is never reused.
- **Tickets are kept** after they close, as your server's record.

Commands that act on a ticket work inside its thread, or anywhere with
`number:`.

**Switching tickets off** (`/setup feature disable feature:Support tickets`) stops new
tickets. Open ones keep working, and can still be closed, claimed and
reopened. See [[Feature-Switches]].

---

## Troubleshooting

| What happens | Fix |
| --- | --- |
| *"I'm missing … in #support"* from setup | Grant the bot's role **Create Private Threads**, **Send Messages in Threads** and **Manage Threads** in that channel, plus **View Channel**, **Send Messages** and **Embed Links** |
| A staff member isn't added to new tickets | They need to be able to see the ticket channel, and to hold a mod or admin role. The log channel lists anyone who couldn't be added |
| *"No mod or admin roles are set"* | Only Administrators can see tickets until you set one with `/setup mod-role add` |
| A closed ticket can still be posted in | The bot needs **Manage Threads** to lock it |
| The ticket channel was deleted | Its tickets are closed and tickets are switched off. Run `/ticket setup` with another channel |

Permissions needed: **Create Private Threads**, **Send Messages in Threads**,
**Manage Threads**, **Send Messages** and **Embed Links**. See [[Permissions]].
