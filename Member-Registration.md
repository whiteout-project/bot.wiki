# 🆔 Member Registration

Adding every member by hand (see **[Alliances](Alliances)**) means collecting everyone's in-game ID yourself. Member Registration lets your **players add themselves** instead - they give their in-game ID and land on the roster ready to receive gift codes.

How much they need to type depends on the alliance. For a **single-state** alliance the bot confirms their state against the alliance's home state on its own, so the ID alone is enough. A **Multistate** alliance has no single state to check against, so players give their state along with their ID.

There are two ways to do it, and you can use either or both. This page walks you through them.

💡 Names and furnace levels can't be looked up any more, so a bare ID arrives as `Player 12345678` with no level. Both methods let players type their own name and level in as well - worth encouraging, since it saves you renaming them later.

---

## 🔀 The two ways

* **The `/register` command** - a player runs `/register` and gives their in-game ID and alliance. This also **links their in-game character to their Discord account**, and works anywhere the bot is, with no channel needed.
* **An ID Channel** - you set aside a text channel; any player who posts their in-game ID there is added automatically. This just adds the player to the alliance - it does **not** link a Discord account.

| | `/register` command | ID Channel |
|---|---|---|
| How a player uses it | Runs `/register <id> <alliance>` | Posts their ID in the channel |
| Links their Discord account? | Yes | No |
| Needs a channel? | No | Yes (one per alliance) |
| Turned on by | The **Self-Registration** toggle (off by default) | Just setting the channel |

---

## 🧭 Where to find it

There are two separate places, because the two methods are configured differently:

* **The `/register` switch and ID-channel behavior** live at `/settings` → **Alliances** → **Self-Registration** (Global Admin only).
* **The ID Channel itself** is set per alliance at `/settings` → **Alliances** → pick the alliance → **Channel Setup** → **Set ID Channel**.

---

## 🛠️ Setting it up

1. **🔀 Turn on `/register` _(needed for the command)_** Open **Alliances → Self-Registration** and switch **Self-Registration: On** (Global Admin). It's off by default, and while off the command just replies "Registration is currently disabled." This toggle only affects the `/register` command - an ID Channel works without it.

2. **🆔 Set an ID Channel _(needed for the channel method)_** Open the alliance, go to **Channel Setup**, click **Set ID Channel**, and pick a text channel (e.g. `#id-here`). Players can post their IDs there straight away. One channel belongs to one alliance; the bot warns you if a channel is already used by another alliance. Use **Clear** to stop it.

3. **🌐 Give the alliance a home state _(recommended)_** Set it on the alliance with **Set State**. With a home state, the bot can confirm a new player's state on its own and they're added in one step. Without one - or for a **Multistate** alliance - players have to supply their state themselves (see below).

4. **⚙️ Adjust ID-channel behavior _(optional)_** Back on the **Self-Registration** menu, the toggles below tune how every ID channel on your server behaves (scanning, replies to bad posts, cleanup).

---

## 🙋 Using it day to day

### The `/register` command

A player runs **`/register <id> <alliance>`**, giving their in-game ID and choosing their alliance from the list. The bot adds them to that alliance, links the character to their Discord account, and confirms privately. One person can link **several characters**, and **`/unregister <id>`** unlinks one again (that only removes the Discord link, it doesn't delete the player from the alliance).

Three optional options follow: **state**, **name**, and **level**. The state is only needed when the alliance spans several states - if the bot can't work it out on its own, it stops and asks the player to run the command again with that option filled in, rather than adding them without one. Name and level are never required, but filling them in saves an admin renaming the player later. Levels accept either the number or the in-game label, so `80` and `FC 10` both work.

A few things it handles for you: if the ID is already linked to a *different* Discord user it's refused (contact an admin), if it's already yours but registered on another server it offers to **move it here**, and if the player is in a different alliance it won't quietly move them.

### The ID Channel

A player posts their in-game ID as a message in the channel. Three formats are accepted, so they can share as much or as little as they like:

| What they post | What the bot does |
|---|---|
| `12345678` | Adds them, confirming their state against the alliance's home state. Name shows as `Player 12345678`. |
| `12345678 245` | Adds them in state 245 - use this when the alliance spans several states. |
| `12345678, Kaitlyn, FC 10, 245` | Adds them with their name, furnace level, and state all filled in. |

The comma form is the useful one for a fresh roster: because the parts are separated by commas, a numeric name won't be mistaken for a state, and levels accept either the number or the in-game label (`80` and `FC 10` both work). Anything the player leaves out is simply skipped.

The bot reacts with a check and replies with a **Member Successfully Added** card showing their ID, name, level (if given), and state. If someone posts something it can't read, it's ignored - unless you've turned on **Reply to Invalid**, in which case the bot replies with the accepted formats.

For a **Multistate** alliance there's no single home state to check against, so posting a bare ID gets a short nudge asking for the state too, rather than adding someone with no state. In a normal single-state alliance the plain ID is all that's needed.

If the bot was offline when someone posted, it catches up: on startup it scans each ID channel's recent posts (the last 24 hours, up to your scan limit), and it re-checks every 5 minutes while running - so IDs posted during a brief outage still get picked up.

---

## ⚙️ Settings reference

These are the toggles on the **Self-Registration** menu (Global Admin). The first controls the `/register` command bot-wide; the rest apply to all ID channels on your Discord server.

| Setting | What it does |
|---|---|
| 👤 **Self-Registration** | Turns the `/register` and `/unregister` commands on or off. Off by default. |
| 🔄 **Startup Scan** | Whether the bot scans ID channels for IDs it missed while offline (on startup and every 5 minutes). |
| ❌ **Reply to Invalid** | Whether the bot replies to unreadable posts in an ID channel showing the accepted formats. Off by default (bad posts are silently ignored). |
| 📋 **Edit Scan Limit** | How many recent messages the bot scans per channel each time (1-200, default 50). |
| 🗑️ **Edit Auto-Delete** | How long the bot's error/warning replies stay before being cleared (0-300 seconds, default 10; `0` keeps them forever). Successful "added" cards are always kept. |

---

## ❓ Tips & troubleshooting

**"`/register` says registration is disabled."**
* It's off by default. A Global Admin needs to switch **Self-Registration: On** under Alliances → Self-Registration.

**"Players post in the ID channel but nothing happens."**
* Make sure that channel is actually set as the alliance's **ID Channel** (Channel Setup → Set ID Channel), and that players post one of the three accepted formats above - extra words like "my id is 12345" don't count. Unreadable posts are ignored unless **Reply to Invalid** is on.

**"The bot keeps asking players for their state."**
* That alliance is flagged **Multistate**, so there's no home state to check against. Players need to post `12345678 245` in the channel, or pass the **state** option to `/register`. If the alliance really is single-state, clear the Multistate flag under **Member States → Multistate Alliances** and give it a home state with **Set State**.

**"A new member's state says pending resolution."**
* The bot couldn't confirm it at the time - usually because the alliance has no home state yet, or the player isn't in it. They're still on the roster; fill the state in from **Member States**, or let **Detect Missing States** find it.

**"Everyone who registers is called Player 12345678."**
* They posted a bare ID. Point them at the comma form (`12345678, Name, FC 10, 245`) so they name themselves, or use the **Unnamed (n)** filter on the member list and rename them with **Edit** or **Bulk Edit**.

**"A player can't be added - they're in another alliance."**
* Neither method moves someone between alliances. Remove them from the other alliance first, or use **Manage Members → Transfer** (see [Alliances](Alliances)).

**"The alliance rejected a player as out of state."**
* That alliance has **State Lock** turned on, so only players in its home state can be added. Turn the lock off on the alliance's hub if you want to accept anyone.

**"The bot's replies are cluttering the ID channel."**
* Lower or keep the **Auto-Delete** timer (default 10 seconds) so error and warning replies clear themselves. Note `0` means keep them forever, and successful "Member Added" cards are never auto-deleted.

**"Someone registered while the bot was down and it never added them."**
* Make sure **Startup Scan** is on - it catches up on recent posts (last 24 hours, up to the scan limit) when the bot restarts. A very busy channel or a long outage can still exceed those limits.

---

_See also: **[Alliances](Alliances)** for managing members directly, **[Member States](Member-States)** for filling in states, and **[Permissions](Permissions)** for who can turn these on._
