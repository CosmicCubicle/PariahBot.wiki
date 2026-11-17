# Patreon Alerts

PariahBot shares every **new Patreon post** from the creators a server follows,
in a **dedicated channel** of its own, optionally pinging a role. Each alert is
the post's **public preview** with a link to it on Patreon.

**Nothing behind a paywall is ever shared.** For a patrons-only post, the
alert shows exactly what Patreon shows someone who isn't logged in: the title,
the teaser text if the creator wrote one, and the locked preview image. The
post itself stays on Patreon.

There's nothing to set up on the host: no API key, no Patreon account.

---

## How it works, and what that means for you

Patreon has no public feed for a creator's posts, and its official API only
lets a creator read *their own* posts. So the bot reads the same public data
that a creator's patreon.com page shows to a visitor who isn't logged in:

- **It never logs in.** It sends no account, cookie or token, so Patreon only
  ever gives it the logged-out view.
- **It never asks for a post's text,** even for public posts. Only the title,
  the teaser, the preview image and the link.
- It checks each followed creator **every 10 minutes**, with one request per
  creator, shared across every server that follows them.
- Followed creators don't need to do anything or know about the bot.

Because this isn't an official API, **Patreon could change it without
warning.** If that happens, the bot logs an error on each check and nothing
posts until PariahBot is updated. See [[Troubleshooting]].

---

## Set up a server

All of these are for staff (mods and admins).

1. **Pick the channel**, and optionally a role to ping:
   `/patreon channel channel:#patreon ping_role:@Patrons`.
   The bot checks that it can post embeds there. It needs View Channel, Send
   Messages and Embed Links.
2. **Follow creators:** `/patreon add creator:https://www.patreon.com/SomeCreator`.
   Pasting the address of the creator's Patreon page is easiest. Their name
   from it (`SomeCreator`) works too, with or without Patreon's `/c/` or `/cw/`
   prefix. A post link won't work, because it names a post rather than a
   creator.
3. Optionally, **custom text:** `/patreon message text:New from {name}: {title}`.
   The placeholders are `{name}` `{title}` `{url}` `{platform}` `{role}`.

The same settings are in the [[Admin-Dashboard]], on the **Stream, social & RSS** tab.

Only posts published **after** a creator is added are shared. Their older
posts aren't.

---

## What gets announced

| | Public post | Patrons-only post |
| --- | --- | --- |
| Title | ✔ | ✔ |
| Teaser text | ✔ (if the creator wrote one) | ✔ (if the creator wrote one) |
| Image | The post's image | The preview Patreon shows logged-out visitors: blurred, or a video still |
| Post text, files, video | ✘ | ✘ |
| Link | ✔ to the post on patreon.com | ✔ to the post on patreon.com, where non-patrons see the same preview |
| Label | "Public" | "🔒 Patrons only" |

---

## Managing the list

- `/patreon list` shows the settings and every followed creator.
- `/patreon remove creator:` stops following one. Pick from the suggestions.
- `/patreon disable` stops posting but keeps the list. `/patreon channel` turns it back on.
- The whole feature can be switched off per server. See [[Feature-Switches]].

---

## Limits

- **Creators Patreon marks as 18+** are only shared into an
  **age-restricted channel** (channel settings → *Age-Restricted Channel*).
  Elsewhere, their posts are skipped and the host's log says why.
- **Images in old alerts can stop loading.** Patreon's image addresses expire
  after a while. The title, teaser and link keep working.
- **Tier names aren't shown** for patrons-only posts, because Patreon doesn't
  show them to logged-out visitors.
- A creator is looked up by their patreon.com address. One with no custom
  address (only `patreon.com/user?u=…`) can't be added yet.

---

## Testing it

Follow a creator who posts often, then wait for their next post. It should
appear within about 10 minutes. If nothing appears:

- Run `/patreon list` and check the channel is set.
- Check the bot can see and post in that channel.
- Check the host's log for lines starting with `PatreonAlerts:`.
