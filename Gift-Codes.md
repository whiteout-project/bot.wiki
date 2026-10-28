# 🎁 Gift Codes

The bot redeems gift codes for your members **automatically**. It finds new codes, checks if they're valid, then redeems each code for every member of your alliance. Nobody has to redeem them manually.

It receives and shares codes through our Gift Code Distribution API. When any bot running this codebase finds a working code, every other bot picks it up.

⚠️ Redemption needs each member's **state** on file. Most of your roster is sorted automatically. If the summary reports members with a missing or wrong state, fix them under **Alliances → Member States**. See **[Member States](Member-States)**.

---

## 🧭 Where to find it

Run `/settings` and open **🎁 Gift Codes**. The main menu is **Gift Code Operations**, with these buttons:

* **Add Gift Code** - manually type in a new code; the bot validates it and adds it.
* **List Gift Codes** - show all active codes, when they were added, and how many players have used each.
* **Redeem Gift Code** - manually redeem a code (or all codes) for one alliance or all of them.
* **Settings** - channels, automatic redemption, priority, the validation Test ID, and more.
* **Redemption History** - review the results of past redemption runs.
* **Delete Gift Code** - remove a code from the database (Global Admin only; rarely needed).
* **Main Menu** - back to the bot's main menu.

---

## 🛠️ Setting it up

Gift Codes works out of the box. The steps below are optional extras, all under **Settings**.

1. **🔁 Automatic Redemption _(already on)_** Each alliance is created with automatic redemption **enabled**. Open Settings → **Automatic Redemption** to turn it off or back on for an alliance, or use **Enable All Alliances** / **Disable All Alliances**.

2. **📢 Set up a gift code channel.** Settings → **Channel Management** → **Configure Channel** → pick the alliance, then pick a text channel (e.g. `#giftcodes`). The bot **watches that channel** and validates any code posted there. Tip: follow the official WOS `#giftcodes` channel into your channel so new codes land there for you.

3. **📊 Set the order _(optional)_** Global Admin only. Settings → **Redemption Priority** → reorder your alliances with **Move Up** / **Move Down**. This decides which alliance redeems first when a new code arrives, if you run several.

Each alliance gets one gift code channel, and several alliances can point at the same one. The channel only decides where the bot spots new codes. A validated code is redeemed for every alliance that has automatic redemption on, whichever channel it came from.

---

## ⚙️ How it works

1. **Find codes.** Codes come from three places: the **Gift Code Distribution API** (the shared pool, checked every 5 to 10 minutes), the **channel you set up**, and codes you **add by hand**.

2. **Validate.** Before rolling a code out to everyone, the bot tries it on **a random one of your own alliance members whose state is known** (they simply get the code a little early). The result is **valid**, **invalid**, or still **validating** (couldn't tell yet, re-checked shortly). To always test with one specific account, set a **Test ID** (see below).

3. **Share.** Valid codes are pushed up to the **Gift Code Distribution API** for everyone else's bot. Expired or invalid codes are cleaned out of it automatically.

4. **Redeem for members.** With Automatic Redemption on for an alliance, the bot lines the code up for **every member** of that alliance, in your chosen priority order.

5. **Go through the roster.** Each redemption carries the member's ID, the code, and **their state**. Members who already have the code are skipped. Redemptions respect the API's rate limits, and temporary snags are retried automatically.

6. **Notice who moved.** If the API says a member isn't in the state on file, they've transferred. They're flagged on the **Members to Fix** screen for you to correct. As soon as their state is fixed, the bot redeems the still-valid codes they missed. Alliances with **Auto-remove Transfers** on drop those members instead. Multistate alliances never auto-remove anyone. If you use [Player Sync](Player-Sync), the bot asks your API about these members after the run. A member the API finds in a new state that still fits the alliance is updated and gets the code. A member is only removed when the API confirms a state outside the alliance's. Anyone the API doesn't confirm is flagged instead.

7. **Keep tidy.** Expired codes are detected and removed.

---

## 🙋 Using it day to day

Most days you don't have to do anything.

### Adding a code yourself

Click **Add Gift Code** and type it in. The bot validates it on the spot. A code it couldn't check yet is added as validating and re-checked within a few minutes, then again on its regular 2-hour sweep.

### Posting a code in the channel

Paste the code into your gift channel. Bold or code formatting around it is fine. In a longer message, the bot picks up a code written after `Code:`. The bot reacts to your message and replies with the result.

### Redeeming manually

Click **Redeem Gift Code**, pick an alliance (or **All Alliances**), pick a code (or **All Codes**), and confirm. The redemptions join a shared queue that runs one batch at a time. Use this when an alliance doesn't have Automatic Redemption on, or to push a backlog of codes to a newly added member.

### Watching progress

While a batch runs, the bot posts a progress message with running totals and a breakdown of any failures. A few failed rows are normal, and the breakdown names each reason:

* **Furnace too low / not enough spent** - a code only redeems if a player qualifies for that reward, and some VIP codes require Chief Concierge unlocked (~10k USD spent).
* **No state on file** - the member's state isn't known yet. Fill it in from **Member States**.
* **No longer in the state on file** - they transferred. Fix them under **Members to Fix**.
* **Couldn't reach the WOS API** - the bot lost its connection to the Gift Redemption API. Those members are retried automatically and only reported as failed after repeated attempts.
* **No longer exists in the game** - a deleted or banned account. Remove them from the alliance.
* **Rate-limit hiccups** get retried on their own, but may error out if it happens too often.

---

## ⚙️ Settings reference

| Setting | Who | Description |
|---|---|---|
| 📢 **Channel Management** | Admin | Set or remove the gift channel each alliance watches for new codes. |
| 🔁 **Automatic Redemption** | Admin | Turn auto-redemption of new valid codes on/off per alliance (or all at once). |
| 📊 **Redemption Priority** | Global Admin | Reorder which alliances redeem first. |
| 🔎 **Channel History Scan** | Admin | Scan the recent messages in a gift channel (up to 75) for codes you may have missed. |
| 🧾 **Redemption Summary** | Admin | Per-alliance: post a results summary in the gift channel after each code finishes redeeming. |
| 🆔 **Set Test ID** | Global Admin | The player ID used to validate new codes, plus **its state**. Leave the ID blank to rotate through random alliance members instead (the default). |
| 🗑️ **Clear Redemption Cache** | Global Admin | Wipe the cache of who redeemed what, so every code can be redeemed again. Mainly used for testing. |
| ◀️ **Back** | - | Return to the main gift menu. |

---

## ❓ Tips & troubleshooting

**"New codes aren't redeeming on their own."**
* First confirm Automatic Redemption hasn't been switched off for that alliance (Settings → **Automatic Redemption**). If codes redeem for most members but not some, check **Member States**: a member with no state on file is skipped until it's filled in. If nothing has arrived from the shared pool for days, let us know on [Discord](https://discord.gg/apYByj6K2m) so we can check the API side.

**"The bot ignores codes posted in my channel."**
* One channel is watched per alliance. Confirm the channel is set under **Settings → Channel Management** for that alliance, and post the code as text (not inside a link or an image). Ensure the bot isn't rate-limited by Discord at the moment.
* If the channel setting has emptied itself, the bot cleared it. Each time it starts, the bot drops a watched channel that Discord reports as deleted, or one that isn't a text channel. A channel that's only out of reach at that moment, during a Discord outage for example, is kept. This happens quietly and per alliance. That's why one alliance can stop picking up posted codes while the rest carry on. Set the channel again under **Channel Management**. Automatic redemption keeps running.
* If the channel is still set but codes are ignored, check that the bot can still read and post in it.

**"Some members show as Failed."**
* **VIP level too low** and **Furnace level too low** are the game's own rules about who qualifies for a reward, not something the bot decides. The only fix is for that player to level up or spend more. The breakdown wording for the VIP one reads "failed to spend enough to reach VIP12".
* **Usage limit reached**, **Code has expired** and **Code not found or incorrect** are verdicts on the code itself rather than on any one player. The bot marks the code invalid, stops that run, and has it dropped from the shared pool.
* ⚠️ **Usage limit reached** is the game's own cap on how many times a code can be redeemed in total, across everyone playing. It is not a limit on how many alliances you run or how many members you have, and nothing in the bot can raise it.

**"Lots of members are 'no longer in the state on file'."**
* That's what a state transfer event looks like. Open **Alliances → Member States → Members to Fix**. You can set one member's state, fix a whole transferred group at once, or let the bot scan for them.

**"Validation keeps failing on my Test ID."**
* A Test ID only works with the right **state** set alongside it. Validation is a real redemption attempt, and a wrong state is rejected before the code is even looked at. Clear the Test ID to fall back to rotating through alliance members, the more reliable default. If the Test ID has no state on file, the regular 2-hour check validates with an alliance member who has a state instead. It also writes a warning to `log/gift.txt`.

---

_See also: **[Member States](Member-States)** for filling in and fixing the states redemption depends on, and **[Player Sync](Player-Sync)** for how an API confirms transfers._
