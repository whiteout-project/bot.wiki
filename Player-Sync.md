# 🔄 Player Sync

Player Sync keeps your members' names, furnace levels, states, power, pictures and troop tiers up to date from a player-data API. It works with any API that answers a player ID with JSON, the text format most APIs use for their data. You connect the API with your own key, tell the bot where each value sits in the API's answer, and turn on Auto Sync.

Once it's set up, the rest of the bot uses the API too, for example to fill in new members as they're added. See **Where else the bot uses the API** below.

⚠️ Player Sync is **Global Admin only**. It stays off until a Global Admin sets it up, and the scheduled sync stays off until you turn on **Auto Sync**.

---

## 🧭 Where to find it

Run `/settings` and open **Alliances**, then **Player Sync**. **Auto Sync**, **Sync Now**, **Sync Alliance** and **Test** stay grayed out until the connection and at least one field are set.

* **Auto Sync: On/Off** - sync on a schedule.
* **Sync Now** - sync every alliance once.
* **Sync Alliance** - pick one alliance and sync it once.
* **Interval** - set how often Auto Sync runs, like `24h` or `2d5h`.
* **Channels** - choose each alliance's Sync Log channel and how long results stay.
* **Connection** - set the API's base URL and player path.
* **API Key** - set your API key and the header it's sent in.
* **Fields** - map each value to its path in the API's answer.
* **Roster** - read a whole alliance in one request, if your API offers it.
* **Troop Tiers** - choose when and for which alliances troop tiers are checked.
* **Limits** - set the request limits of your API key.
* **Test** - fetch one player to check the setup.
* **Import** / **Export** - load or save the setup as a file. The file never contains your API key.
* **Back** - return to Alliances.

---

## 🛠️ Setting it up

1. **🌐 Connection _(required)_** Click **Connection** and enter the **Base URL** (for example `https://api.example.com`) and the **Player path**. The path must contain `{id}` where the player ID goes, for example `/v1/players/{id}`. Changing the Base URL to a different API removes the stored key.

2. **🔑 API Key _(required)_** Click **API Key**. Enter the **Header name** the API expects (default `Authorization`) and the key. If the API needs `Bearer` in front of the key, include it. Leave the key empty to keep the current one.

3. **📝 Fields _(required)_** Click **Fields**, pick a field (**Name**, **Furnace level**, **State**, **Power**, **Avatar picture**, **Infantry tier**, **Lancer tier** or **Marksman tier**) and enter its path. See **How field paths work** below. A field without a path isn't synced.

4. **🔍 Test _(recommended)_** Click **Test** and enter a member's player ID. You see each field's raw value next to how the bot reads it, for example `45` → `FC 3`. Check Furnace level and State in particular.

5. **⏱️ Limits _(recommended)_** Click **Limits** and enter what your key allows. The defaults are 30 requests per minute and 1000 per day.

6. **📢 Channels _(recommended)_** Click **Channels**, pick an alliance and click **Set Channel** to choose its Sync Log channel.

7. **👥 Roster _(optional)_** If your API returns a whole alliance in one request, set it up under **Roster**. See **Rosters** below.

8. **🔁 Auto Sync _(optional)_** Type the time between runs under **Interval**, like `24h`, `3d` or `2d5h`, then turn on **Auto Sync**. The first run starts within 5 minutes.

To reuse a setup on another bot, **Export** it there and **Import** it on the other bot, then add the API key.

⚠️ Bot backups include the API key. Keep your backups private.

---

## 🧩 How field paths work

A path tells the bot where a value sits in the API's answer, with dots between the steps. Take this answer:

```json
{"player": {"nick_name": "Ann", "heroes": [{"name": "Hero One"}]}}
```

The Name path is `player.nick_name`. A number picks an item from a list: `player.heroes.0.name` reads `Hero One`. If a path points at nothing, **Test** says `nothing found at this path` and the bot leaves that field alone.

| Field | Reads as |
|---|---|
| **Name** | Text. |
| **Furnace level** | The game's level code or a level in text, like `FC 3`. |
| **State** | A state number. |
| **Power** | A whole number. `134,512,345` and `134.5M` work too. |
| **Avatar picture** | A link starting with `http://` or `https://`. |
| **Troop tiers** | A tier number, like `10` or `T10`. |

To pick an entry from a list by what it contains, use `key=value`. If the troops sit in a list like `[{"type": "infantry", "tier": 10}]`, the path `troops.type=infantry.tier` reads `10`.

---

## ⚙️ How it works

1. **Oldest first.** A run goes through the members of every alliance (or one, for **Sync Alliance**), starting with the members synced longest ago.
2. **Only real changes are written.** A value is only written when it differs from what the bot has, and a missing value never overwrites anything. Name, furnace level and power changes are recorded in **[Alliance History](Alliance-History)**.
3. **A new state catches the member up.** The member also gets the gift codes they're owed for the new state.
4. **Transfers.** When the API places a member outside a single-state alliance's state, the Sync Log notes it. With **Auto-remove Transfers** on, the member is removed. The usual safety cap applies: if 3 or more members and more than 20% of the roster would go, nobody is removed and they're flagged under **Members to Fix** instead. Multistate alliances never remove anyone.
5. **Unknown players are left alone.** If the API doesn't know a player, the member stays as they are and is tried again next run.
6. **Gift codes come first.** A redemption can pause a run. The run then carries on with the members it hasn't synced yet.
7. **Stopping a run.** A running sync shows under **Maintenance → Bot Health → Running Now**, where you can stop it. See [Bot Health](Bot-Health).

**A schedule that costs too much asks first.** When you save an interval or troop check schedule, the bot works out how many requests it takes. If that's more than your daily limit, more than half of it, or a run would take more than half the time between runs, a private message shows the numbers. **Save Anyway** keeps it, and **Change It** lets you type a different time.

The hub shows the result of the last run: when it finished, how many members it checked, how many changes it found, and why it stopped early if it did.

### ⚖️ Limits and the daily budget

The bot keeps to your **Requests per minute** and spreads its requests out evenly. **Requests per day** resets at midnight UTC, and the hub shows how many were used today.

Every lookup counts against these limits: syncs, new members, the state scan, gift code checks, **Test** and `/w`. When the daily budget runs out, the run ends. The next run starts with the members synced longest ago. A large roster gets through over several days.

When the API asks the bot to slow down, the bot waits as long as it's told. If the API asks for more than 5 minutes, the run ends and the next one picks up where it left off.

---

## 👥 Rosters

Some APIs return a whole alliance in one request. With a roster set up, each sync reads the alliance's roster first and only looks up the members missing from it one by one. That saves most of your daily requests.

Under **Roster**:

* **Roster Paths** - the roster's path, with `{kingdom}` and `{tag}` where the alliance's state and tag go (for example `/v1/alliances/{kingdom}/{tag}`), the path to the member list inside the answer, and the path to the player ID inside each member.
* **Member fields** - pick a field from the dropdown and enter where it sits inside one member, like `nick_name`.
* **Alliance tags** - pick an alliance and type its tag as shown in the game. An alliance without a tag is looked up member by member. A tag only works once the alliance's state is set under **Member States → Alliance States**.

### ⚔️ Troop tiers

A normal sync looks each member up on their own, which includes their troop tiers. A roster doesn't include troop tiers, so alliances with a roster tag get their troop tiers from separate troop checks, on their own schedule. If none of your alliances has a tag, every sync already updates troop tiers and you don't need troop checks.

Under **Troop Tiers**:

* **Schedule** - how often troop checks run: Off, every day, every 3 days, every week (the default), every 2 weeks or every 30 days. Pick **Custom** to type your own, like `2d5h`.
* **Alliances** - which alliances with a roster tag to check. With all of them picked, alliances that get a tag later are checked too.
* **Check Now** - check the chosen alliances once.
* **Check Alliance** - pick one alliance and check it once.

The screen shows how many requests each check takes, about how long it runs, and how many requests a day troop checks and Auto Sync use together. New members get their troop tiers when they're added, without waiting for a troop check.

---

## 📢 The Sync Log channel

Each alliance can have a **Sync Log** channel for its Player Sync results. Set it under **Player Sync → Channels**, or under **Channel Setup** for that alliance. Both change the same setting. An alliance without one gets no message.

During a run, the bot posts a progress message per alliance and keeps it updated. When the run ends, the message turns into the results: how many members were checked, like `Checked 12/12 members`, then the transfers, furnace, name and state changes, and troop tier changes, each under its own heading with one line per member. A line shows the name, the change, then the player ID, for example `Ann · FC 2 ➡️ FC 3 · 123456789`, and a rename reads `Ann renamed to Anna · 123456789`. Power changes are only counted, for example `Power updated for 94 members`. When the **Transfers** heading says `removed from the alliance`, Auto-remove Transfers removed them. Members the API had no data for are listed under **No Data from the API**. A long list continues in a second message.

---

## ⚙️ Settings reference

| Setting | Description |
|---|---|
| ⏱️ **Interval** | Time between automatic runs, typed like `12h`, `3d` or `2d5h`. 1 hour to 30 days. Default 24 hours. |
| ⚔️ **Troop check schedule** | Under **Troop Tiers**. Time between troop checks, from the list or typed the same way. Default every week. |
| 📊 **Requests per minute** | 1 to 600. Default 30. |
| 📊 **Requests per day** | 1 to 1,000,000. Default 1000. |
| 🗑️ **Keep** | Under **Channels**. Which results messages stay. **All** keeps every one. **Changes** deletes results after the **Delete After** time unless they list a name, furnace level, state or transfer change. **None** deletes every result after that time. Default Changes. |
| ⏳ **Delete After** | Under **Channels**. Minutes before a results message is deleted, 1 to 1440. Default 5. Not used with Keep set to All. |

---

## 🔗 Where else the bot uses the API

Once the **Connection** and at least one **Field** are set, the bot also asks the API in these places, whether Auto Sync is on or not. When the API can't help, the bot falls back to its own checks and what was typed in.

* **New members.** Members added through the ID channel, `/register`, **Add Members**, an import, or a bear or attendance review are looked up as they're added. A name you type wins over the API's. The API's furnace level and state win over typed ones. In a multistate alliance, players then only need to post their ID. See [Member Registration](Member-Registration).
* **The state scan.** **Scan These Now** and Auto-scan ask the API first, and only scan the members it couldn't place. See [Member States](Member-States).
* **Gift code redemption.** When the game rejects a member's state, the bot checks with the API. A member is only removed as a transfer when the API confirms a state outside the alliance's state. Anyone else is flagged under **Members to Fix**. See [Gift Codes](Gift-Codes).
* **`/w`.** Shows furnace level, power, the player's picture and when they were last synced. Admins can also look up a player who isn't in any alliance. See [Commands](Commands).
* **Minister logs.** Log messages show the player's picture. See [Minister Scheduling](Minister-Scheduling).

---

## ❓ Tips & troubleshooting

**"Test says the key was rejected."**
* The API refused access (error 401 or 403). Check the header name and whether the API needs `Bearer` in front of the key. An expired key, or one on the wrong plan, is rejected the same way. Error 402 means your API plan doesn't cover the request.

**"Some members never update."**
* Run **Test** with one of their IDs. If the API doesn't know the player, the Sync Log lists them under **No Data from the API**, and only the API can fill that gap. If one field never changes, its path is empty or points at nothing for this player.
* Some APIs are slow to answer for a player whose data they're refreshing. The bot skips a member whose request times out and tries them first next run.

**"The sync runs, but nothing changes."**
* If the Sync Log lists every member under **No Data from the API**, the API answered "not found" (error 404) for every ID. The Base URL and Player path together usually don't match the address your API uses for one player. Run **Test** with your own ID and compare the address with your API's documentation.
* If the Player Sync menu shows **Fields:** None yet, the bot has nothing to read. Add at least one path under **Fields**, then run **Test**.

**"The sync stopped halfway."**
* "Today's request limit was reached" means the daily budget ran out. The next run carries on. Only raise **Requests per day** if your key allows it.
* "The API asked the bot to wait too long" means the API stopped the run with a long rate limit. The next run carries on.
* "The API answered, but not with player data" usually means the Base URL or Player path is wrong. Check both with **Test**.

**"No message shows up in the Sync Log channel."**
* Check that the bot can view and send messages in that channel. With **Keep** set to Changes, results with only power changes or nothing new disappear after the **Delete After** time. With None, every result does. If the bot can't post, it writes a warning to `log/alliance.txt` and the sync carries on.

**"The state scan says the daily request limit is reached."**
* Syncs, new members, `/w` and gift code checks share the same daily budget. On a busy day they can use it up first. The scan carries on after midnight UTC.

**"Automatic sync never starts."**
* The interval counts from the last sync, including **Sync Now** and **Sync Alliance**. A manual sync pushes the next automatic one back. A run also waits while another sync is queued or running. If it still never starts, ask in the community [Discord](https://discord.gg/apYByj6K2m).

---

_See also: **[Alliances](Alliances)** for the menu this lives in, **[Alliance History](Alliance-History)** for the recorded changes, **[Member States](Member-States)** for how states are filled in, **[Power Change Tracking](Power-Change-Tracking)** for how power moves are shown, and **[Backups](Backups)** for what backups contain._
