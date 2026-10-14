# 🔄 Player Sync

Player Sync keeps your members' names, furnace levels, states, power and pictures up to date from a player-data API. It works with any API that answers a player ID with JSON. JSON is the text format most APIs use for their data. You connect the API with your own API key, tell the bot where each value sits in the API's answer, and turn on Auto Sync.

Once the connection and at least one field are set, other parts of the bot use the API too. New members are looked up as they're added, the state scan asks the API first, and gift code redemption checks transfers with it. See **Where else the bot uses the API** below.

⚠️ Player Sync is **Global Admin only**. It stays off until a Global Admin sets it up. The scheduled sync stays off until you turn on **Auto Sync**.

---

## 🧭 Where to find it

Run `/settings` and open **Alliances**, then **Player Sync**. The setup buttons work right away. **Auto Sync**, **Sync Now**, **Sync Alliance** and **Test** stay grayed out until the connection and at least one field are set.

* **Auto Sync: On/Off** - sync on a schedule.
* **Sync Now** - sync every alliance once.
* **Sync Alliance** - pick one alliance and sync it once.
* **Interval** - set how often Auto Sync runs.
* **Connection** - set the API's base URL and player path.
* **API Key** - set your API key and the header it's sent in.
* **Fields** - map each value to its path in the API's answer.
* **Limits** - set the request limits of your API key.
* **Channels** - choose each alliance's Sync Log channel and how long results stay.
* **Test** - fetch one player to check the setup.
* **Import** / **Export** - load or save the setup as a file. The file never contains your API key.
* **Back** - return to Alliances.

---

## 🛠️ Setting it up

1. **🌐 Connection _(required)_** Click **Connection**. Enter the **Base URL** (for example `https://api.example.com`) and the **Player path**. The path must contain `{id}` where the player ID goes, for example `/v1/players/{id}` or `/v1/players/{id}?include=base`. If you change the Base URL to a different API, the bot removes the stored API key. The hub then asks you to add the key for the new API.

2. **🔑 API Key _(required)_** Click **API Key**. Enter the **Header name** the API expects (default `Authorization`) and the key. If the API needs the word `Bearer` in front of the key, include it. To keep the current key, leave the key empty. For a key longer than 8 characters, the hub shows only the last 4 characters. For a shorter key, it shows `set`.

3. **📝 Fields _(required)_** Click **Fields** and pick a field: **Name**, **Furnace level**, **State**, **Power** or **Avatar picture**. Enter its path (see **How field paths work** below). A field with an empty path isn't synced. You need at least one field with a path. After each save, the **Field Paths** screen stays open and shows what was saved. That way you can set the next field right away. Click **Back** to return to the hub.

4. **🔍 Test _(recommended)_** Click **Test** and enter a member's player ID. The hub shows each field's raw value from the API next to how the bot reads it. For example, the furnace level shows as `45` → `FC 3`. Check the Furnace level and State lines in particular. A test counts toward the daily request limit.

5. **⏱️ Limits _(recommended)_** Click **Limits** and enter what your key allows. The defaults are 30 requests per minute and 1000 per day.

6. **📢 Channels _(recommended)_** Click **Channels**, pick an alliance and click **Set Channel** to choose its Sync Log channel. See **The Sync Log channel** below.

7. **🔁 Auto Sync _(optional)_** Click **Interval** to set the hours between runs. Then click **Auto Sync** to turn it on. The first run starts within 5 minutes. If a sync was queued less than one interval ago, the hub shows when the next run is due instead. That includes a sync from **Sync Now** or **Sync Alliance**.

To reuse a setup on another bot, click **Export** and send the file. On the other bot, click **Import** and paste the whole file. The API key is never in the file. Add it under **API Key** after importing. Importing a setup for a different API removes the stored key.

⚠️ Bot backups include the API key. Keep your backups private.

---

## 🧩 How field paths work

A path tells the bot where a value sits in the API's answer. You write it with dots between the steps. Take this answer:

```json
{"player": {"nick_name": "Ann", "heroes": [{"name": "Hero One"}]}}
```

The Name path for it is `player.nick_name`. A number picks an item from a list. For example, `player.heroes.0.name` reads `Hero One`. If the path points at nothing, **Test** says `nothing found at this path`. The bot then leaves that field alone.

| Field | Reads as |
|---|---|
| **Name** | Text. |
| **Furnace level** | The game's level code or a level in text, like `FC 3`. |
| **State** | A state number. |
| **Power** | A whole number. Formats like `134,512,345` or `134.5M` work too. |
| **Avatar picture** | A link starting with `http://` or `https://`. |

---

## ⚙️ How it works

1. **Oldest first.** A run goes through the members of every alliance (or one, for **Sync Alliance**). It starts with the members synced longest ago. Members who aren't in an alliance are skipped.
2. **Only real changes are written.** The bot writes a value only when the API returns one that differs from what the bot has. A missing or unreadable value never overwrites anything. Name, furnace level and power changes are recorded in **[Alliance History](Alliance-History)** like any other edit. A new picture is stored without history.
3. **A new state catches the member up.** When a member's state changes, the bot updates it. It also queues the gift codes the member is owed for the new state.
4. **Transfers.** Sometimes the API places a member in a state outside a single-state alliance's state. The Sync Log message notes it, for example `` `123456789` Ann moved to State 245 ``. If **Auto-remove Transfers** is on for that alliance, the member is removed. The line then ends with "and was removed from the alliance". Without Auto-remove Transfers, the new state is saved and the line is only a note. Multistate alliances never remove anyone. Removal has the same safety cap as gift code redemption. If 3 or more members of one alliance would go, and that's more than 20% of its roster, nobody is removed. Those members keep their old state and are flagged under **Members to Fix**. The alliance's Activity Log also gets an **Auto-removal Held Back** notice.
5. **Members the API doesn't know.** If the API says it has no such player, the bot leaves the member as they are and moves on. It tries them again on a later run.
6. **Gift codes come first.** A gift code redemption can pause a run. When the run continues, it skips the members it already synced and carries on with the rest.
7. **Stopping a run.** While a run is active, it shows under **Maintenance → Bot Health → Running Now**. You can stop it there, even while the bot is waiting on a rate limit. See [Bot Health](Bot-Health).

After each run, the hub shows when it finished, which alliances it covered, how many members it checked and how many changes it found. If the run stopped early, the hub shows the reason too.

### ⚖️ Limits and the daily budget

The bot keeps to the **Requests per minute** you set and spaces its requests out evenly. **Requests per day** is a daily budget that resets at midnight UTC. The hub shows how many requests were used today.

Every lookup counts against both limits, whether it comes from a sync, a new member, the state scan, a gift code redemption, **Test** or `/w`. They all share one budget and one pace.

When the budget is used up, the run ends and the hub tells you. The next run starts with the members synced longest ago. That way a large roster gets through over several days.

If the API says it's rate limited, the bot waits as long as the API asks. When the API gives no time, the bot waits 60 seconds. If the API asks for more than 5 minutes, the run ends with "The API asked the bot to wait too long." The next sync picks up where this one left off. After 5 rate-limit waits in a row for the same member, the bot skips that member. It tries them first on the next run.

---

## 📢 The Sync Log channel

Each alliance can have its own **Sync Log** channel for Player Sync results. You can set it in either of two places. Both change the same setting:

* **Player Sync → Channels** - lists every alliance with its Sync Log channel. Pick an alliance, then click **Set Channel** to choose a channel or **Clear** to remove it.
* **Alliances → _your alliance_ → Channel Setup** - the **Set Sync Log** and **Clear** row.

An alliance without a Sync Log channel gets no message.

When a run starts, the bot posts one message per alliance in that alliance's Sync Log channel. For example: "Syncing Wolves… `12` of 80 members checked so far." While the run works through that alliance, the bot updates the message about every 15 seconds. When the run ends, the same message turns into the results:

* How many members were checked, for example "Checked `80` of 80 members."
* Transfer notes first, then one line per change. For example: `` `123456789` Ann: Furnace FC 2 → FC 3 ``. The labels are Name, Furnace, State and Power. The message shows up to 20 lines, then "and N more". Every change is still recorded in **Alliance History**.
* "Everyone checked is already up to date." when nothing changed.
* The reason the run stopped early, if it did. For example, the daily request limit or an admin stopping it.

When a gift code redemption pauses the run, the message says the sync is paused and will continue on its own. The continued run posts a fresh message.

If the channel was deleted or the bot can't post there, the bot skips that alliance's message. It writes a warning to `log/alliance.txt` instead. The sync itself carries on.

---

## ⚙️ Settings reference

| Setting | Description |
|---|---|
| ⏱️ **Interval** | Hours between automatic runs, 1 to 720. Default 24. |
| 📊 **Requests per minute** | 1 to 600. Default 30. |
| 📊 **Requests per day** | 1 to 1,000,000. Default 1000. |
| 🗑️ **Auto-Delete** | Under **Channels**. Removes each results message after the **Keep Results** time. On by default, for every alliance. If the bot restarts within that time, the message stays. |
| ⏳ **Keep Results** | Under **Channels**. Minutes a results message stays while Auto-Delete is on, 1 to 1440. Default 5. |

---

## 🔗 Where else the bot uses the API

Once the **Connection** and at least one **Field** are set, the bot asks the API in the places below. This happens whether Auto Sync is on or off. Sometimes the API doesn't know a player, doesn't answer, or the daily request limit is used up. The bot then falls back to its own state check and the values you or the player typed.

* **New members.** The bot looks a new member up right away and fills in name, furnace level, state, power and picture. This covers members added through the ID channel, `/register`, **Add Members** or an import. It also covers an unknown ID confirmed in an attendance or bear review. A name you type yourself wins over the API's. The API's furnace level wins over a typed one. In the ID channel, the post gets an hourglass reaction while the lookup runs.
* **The state of a new member.** The API's state replaces the bot's own state check. It also wins over a state the player typed. When **State Lock** refuses a player whose typed state differs from the API's, the refusal names the state the API found. In a multistate alliance, players only need to post their ID when the API knows their state. The ID channel's info message then only asks for the ID. See [Member Registration](Member-Registration).
* **The state scan.** **Scan These Now** and Auto-scan ask the API first. The slow scan only runs for members the API couldn't place. When the daily request limit is reached, the scan stops. It continues the next day with the members it hasn't looked up yet. Auto-scan still needs **State Scan** switched on. Player Sync's Auto Sync also fills in missing states while it's on. See [Member States](Member-States).
* **Gift code redemption.** When the game rejects a member's state, the bot asks the API after the run. A member is only removed as a transfer when three things are true: the API confirms a state outside the alliance's state, **Auto-remove Transfers** is on, and the safety cap allows it. Anyone else is flagged under **Members to Fix**. A member the API finds in a new state that still fits the alliance is updated and gets the code. See [Gift Codes](Gift-Codes).
* **`/w`.** Shows furnace level, power, the player's picture and when the data was last synced. Admins also get a live lookup for a player who isn't in any alliance. See [Commands](Commands).
* **Minister logs.** The log messages show the player's picture. Members without a synced picture get the default image. See [Minister Scheduling](Minister-Scheduling).

---

## ❓ Tips & troubleshooting

**"Test says the key was rejected."**
* The API answered with error 401 or 403. Both mean access was denied. Open **API Key** and check that the header name matches what the API expects. If the API needs `Bearer` in front of the key, check that you included it. A key that's correct but expired or on the wrong plan is rejected the same way.
* A run that gets this answer stops at once. The hub shows "The API didn't accept your key. Check it under API Key." The same error is written to `log/alliance.txt`. Error 402 has its own message: "Your API plan doesn't cover this request."

**"Some members never update."**
* Run **Test** with one of their IDs. If the API says it doesn't know the player, the member is skipped on every run. Only the API can fill that gap. If Test works but one field never changes, that field's path is empty or points at nothing for this player.
* The bot waits up to 100 seconds for each answer. Some APIs take up to 90 seconds to refresh a player's data. If a member's request fails with a server error or takes longer than that wait, the bot skips the member. They come first on the next run.

**"The sync stopped halfway."**
* Check the last run on the hub. "Today's request limit was reached" means the daily budget ran out. The next run carries on from where this one stopped. Only raise **Requests per day** if your key allows it.
* "The API asked the bot to wait too long" means the API stopped the run with a long rate limit. That's different from running out of the daily budget. To tell them apart, compare **Requests today** on the hub with your daily limit.
* "The API answered, but not with player data" usually means the Base URL or Player path is wrong. Check both with **Test**.
* "Stopped by an admin." means someone stopped it in Running Now. Single members that fail are logged and skipped. The run itself continues.

**"No message shows up in the Sync Log channel."**
* Check that the alliance has a Sync Log channel under **Channels**. Also check that the bot can view and send messages in it. If Auto-Delete is on, results are removed after the minutes set under **Keep Results**.

**"The state scan says the daily request limit is reached."**
* New members, `/w`, redemption checks and syncs all draw from the same **Requests per day**. On a busy day with many additions, they can use it up before the scan gets to everyone. The scan carries on after midnight UTC. Only raise the limit if your key allows it.

**"A member changed state but wasn't removed."**
* Removal needs a single-state alliance with **Auto-remove Transfers** on. The API also has to place the member outside the alliance's state. If the API doesn't know the member or didn't answer, the member is flagged under **Members to Fix** instead. The same happens when the safety cap holds back a larger group.

**"Automatic sync never starts."**
* The bot checks every 5 minutes whether a run is due. A run begins within 5 minutes of the interval passing. The interval counts from the last time a sync was queued. That includes a sync from **Sync Now** or **Sync Alliance**. A manual sync pushes the next automatic run back. A run also won't start while another sync is queued or running. If Player Sync still never starts, ask in the community [Discord](https://discord.gg/apYByj6K2m).

---

_See also: **[Alliances](Alliances)** for the menu this lives in, **[Alliance History](Alliance-History)** for the recorded changes, **[Member States](Member-States)** for how states are filled in, **[Power Change Tracking](Power-Change-Tracking)** for how power moves are shown, and **[Backups](Backups)** for what backups contain._
