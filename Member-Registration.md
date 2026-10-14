# 🆔 Member Registration

Adding every member by hand (see **[Alliances](Alliances)**) means collecting everyone's in-game ID yourself. Member Registration lets your **players add themselves** instead: they give their in-game ID and land on the roster ready to receive gift codes.

How much they need to type depends on the alliance. For a **single-state** alliance the bot confirms their state against the alliance's home state on its own, so the ID alone is enough. A **Multistate** alliance has no single state to check against, so players give their state along with their ID. The exception is when [Player Sync](Player-Sync) is set up and the API knows their state.

There are two ways to do it, and you can use either or both.

💡 If you use Player Sync, the bot looks each new player up through the API. It fills in their name, furnace level, state, power and picture. A name the player types wins over the API's. The API's level and state win over typed ones. Without Player Sync, a bare ID arrives as `Player 12345678` with no level. Both methods let players type their own name and level in as well, which is worth encouraging since it saves you renaming them later.

---

## 🔀 The two ways

| | `/register` command | ID Channel |
|---|---|---|
| How a player uses it | Runs `/register <id> <alliance>` | Posts their ID in the channel |
| Links their Discord account? | Yes | No |
| Needs a channel? | No | Yes (one per alliance) |
| Turned on by | The **Self-Registration** toggle (off by default) | Just setting the channel |

---

## 🧭 Where to find it

The two methods are configured in separate places:

* **The `/register` switch and ID-channel behavior** live at `/settings` → **Alliances** → **Self-Registration** (Global Admin only).
* **The ID Channel itself** is set per alliance at `/settings` → **Alliances** → pick the alliance → **Channel Setup** → **Set ID Channel**.

---

## 🛠️ Setting it up

1. **🔀 Turn on `/register` _(optional)_** Only needed if you want the command method. Nobody can use it until this is on. Open **Alliances → Self-Registration** and switch **Self-Registration: On** (Global Admin). It's off by default, and while off the command just replies "Registration is currently disabled." The toggle only affects `/register`; an ID Channel works without it.

2. **🆔 Set an ID Channel _(optional)_** Only needed if you want the channel method. Open the alliance, go to **Channel Setup**, click **Set ID Channel**, and pick a text channel (e.g. `#id-here`). Players can post their IDs there straight away. One channel belongs to one alliance; the bot warns you if a channel is already used by another alliance. Use **Clear** to stop it.

3. **🌐 Give the alliance a home state _(recommended)_** Set it on the alliance with **Set State**. The bot can then confirm a new player's state on its own and add them in one step.

4. **⚙️ Adjust ID-channel behavior _(optional)_** Back on the **Self-Registration** menu, the toggles below tune how every ID channel on your server behaves (scanning, replies to bad posts, cleanup).

---

## 🙋 Using it day to day

### The `/register` command

A player runs **`/register <id> <alliance>`**, giving their in-game ID and choosing their alliance from the list. The bot adds them to that alliance, links the character to their Discord account, and confirms privately. One person can link **several characters**, and **`/unregister <id>`** unlinks one again (that only removes the Discord link, it doesn't delete the player from the alliance).

Three optional options follow: **state**, **name**, and **level**. The state is only needed when the alliance spans several states. If the bot can't work it out on its own, it stops and asks the player to run the command again with that option filled in, rather than adding them without one. If you use [Player Sync](Player-Sync), the state comes from the API. When **State Lock** refuses a player whose typed state differs from the API's, the reply names the state the API found. Name and level are never required, but filling them in saves an admin renaming the player later. Levels accept either the number or the in-game label, so `80` and `FC 10` both work.

A few things it handles for you: if the ID is already linked to a *different* Discord user it's refused (contact an admin), if it's already yours but registered on another server it offers to **move it here**, and if the player is in a different alliance it won't quietly move them.

Running `/register` again for a character that's already yours is safe: nothing is duplicated, and if you fill in **name** or **level** this time, those get updated. That's the easiest way for a player to fix their own name without an admin doing it for them.

### The ID Channel

A player posts their in-game ID as a message in the channel. Three formats are accepted, so they can share as much or as little as they like:

| What they post | What the bot does |
|---|---|
| `12345678` | Adds them, confirming their state against the alliance's home state. Name shows as `Player 12345678`. |
| `12345678 245` | Adds them in state 245 - use this when the alliance spans several states. |
| `12345678, Kaitlyn, FC 10, 245` | Adds them with their name, furnace level, and state all filled in. |

The comma form is the useful one for a fresh roster: a numeric name won't be mistaken for a state. Anything the player leaves out is simply skipped.

If you use [Player Sync](Player-Sync), the bot looks the ID up through the API and fills in name, furnace level and state. A name the player typed is kept. The API's level and state win over typed ones. While the lookup runs, the post gets an hourglass reaction.

With Player Sync, a plain ID is enough in a multistate alliance too, as long as the API knows the player's state. The info message posted in the channel then only asks for the ID.

The bot reacts with a check and replies with a **Member Successfully Added** card showing their ID, name, level (if given), and state. If someone posts something it can't read, it's ignored, unless you've turned on **Reply to Invalid**, in which case the bot replies with the accepted formats.

If the bot was offline when someone posted, it catches up: on startup it scans each ID channel's recent posts (the last 24 hours, up to your scan limit), and it re-checks every 5 minutes while running, so IDs posted during a brief outage still get picked up.

---

## ⚙️ Settings reference

These are the toggles on the **Self-Registration** menu (Global Admin). The first controls the `/register` command bot-wide; the rest apply to all ID channels on your Discord server.

| Setting | Description |
|---|---|
| 👤 **Self-Registration** | Turns the `/register` command on or off. `/unregister` keeps working either way, so a player can always unlink a character. |
| 🔄 **Startup Scan** | Whether the bot scans ID channels for IDs it missed while offline (on startup and every 5 minutes). |
| ❌ **Reply to Invalid** | Whether the bot replies to unreadable posts in an ID channel showing the accepted formats. Off by default (bad posts are silently ignored). |
| 📋 **Edit Scan Limit** | How many recent messages the bot scans per channel each time (1-200, default 50). |
| 🗑️ **Edit Auto-Delete** | How long the bot's error/warning replies stay before being cleared (0-300 seconds, default 10; `0` keeps them forever). Successful "added" cards are always kept. |

---

## ❓ Tips & troubleshooting

**"Players post in the ID channel but nothing happens."**
* Make sure that channel is actually set as the alliance's **ID Channel** (Channel Setup → Set ID Channel), and that players post one of the three accepted formats above; extra words like "my id is 12345" don't count. Unreadable posts are ignored unless **Reply to Invalid** is on. If the channel is set correctly and clean IDs are still ignored, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"The bot keeps asking players for their state."**
* That alliance is flagged **Multistate**, so there's no home state to check against. Players need to post `12345678 245` in the channel, or pass the **state** option to `/register`. If you use [Player Sync](Player-Sync), the bot only asks when the API doesn't know the player's state. If the alliance really is single-state, unmark it as Multistate under **Member States → Alliance States** and give it a home state with **Set State**.

**"A new member's state says pending resolution."**
* The bot couldn't confirm it at the time, usually because the alliance has no home state yet, or the player isn't in it. They're still on the roster; fill the state in from **Member States**, or let a scan find it (**Members to Fix → Scan These Now**, or **State Scan → Auto-scan**).

**"Everyone who registers is called Player 12345678."**
* Use the **Unnamed (n)** filter on the member list to find them all, then rename them with **Edit** or **Bulk Edit**. Point players at the comma form (`12345678, Name, FC 10, 245`) so the next batch names itself. You can also set up [Player Sync](Player-Sync) to look new players up as they're added.

**"A player can't be added because they're in another alliance."**
* Neither method moves someone between alliances. Remove them from the other alliance first, or use **Manage Members → Transfer** (see [Alliances](Alliances)).

**"The alliance rejected a player as out of state."**
* That alliance has **State Lock** turned on, so only players in its home state can be added. Turn the lock off on the alliance's hub if you want to accept anyone (see [Member States](Member-States) for how the lock differs from the home state).

**"The bot's replies are cluttering the ID channel."**
* Lower or keep the **Auto-Delete** timer (default 10 seconds) so error and warning replies clear themselves. Note `0` means keep them forever, and successful "Member Added" cards are never auto-deleted.

**"Someone registered while the bot was down and it never added them."**
* Make sure **Startup Scan** is on: it catches up on recent posts (last 24 hours, up to the scan limit) when the bot restarts. A very busy channel or a long outage can still exceed those limits, in which case add the missing players from the member list by hand.

---

_See also: **[Alliances](Alliances)** for managing members directly, **[Member States](Member-States)** for filling in states, **[Player Sync](Player-Sync)** for looking new players up through an API, and **[Permissions](Permissions)** for who can turn these on._
