# 🐻 Bear Tracking

Bear Tracking turns your in-game **bear hunt result screenshots** into stored damage records, leaderboards, and charts automatically. An admin (or anyone you allow) drops the screenshots into a channel, the bot reads them, you give the results a quick check, and the bot saves everything and draws the charts.

You don't need to track damage numbers by hand anymore.

---

## 🧭 Where to find it

Run `/settings` in your Discord server and open **Bear Tracking**. You'll see four buttons:

* **🐻 Bear Damage** - view charts, leaderboards, and past hunts.
* **📋 Bear Channel Setup** - the one-time setup (which channel, which language, etc.).
* **👥 Farm Alliance** - optionally link a farm or academy alliance so its accounts match too.
* **⚙️ Settings** - configuration options (timeouts, who's allowed, auto-cleanup).

---

## 🛠️ Setting it up

Open **Bear Channel Setup** and pick the alliance you're configuring from the dropdown. Then work through the buttons:

1. **📢 Change Channel _(required)_** Pick the channel where people will post bear result screenshots, for example `#bear-scores`. This is the only setting you *must* do. One channel belongs to one alliance; the bot will warn you if a channel is already used by another alliance or feature.

2. **🌐 Character Recognition _(optional)_** Tells the bot which **alphabet** your members' names mostly use so it can read them. The default is **Latin** (English, French, German, Spanish, etc.), which is fastest. If your alliance uses Cyrillic (Russian), Arabic, Japanese, Korean, Chinese, or other scripts, pick the matching option. The bot also retries unreadable names with other alphabets on its own, so you usually only need to set your *main* one.

3. **📝 Keywords _(optional)_** Words that must appear in the message for the bot to process its screenshots. Leave this **blank** (the default) and the bot processes every image posted in the channel. Only set keywords if people also post unrelated images in the same channel and you want to avoid false reads. Once someone's upload has started, their next screenshots join it even without the keyword.

4. **📊 Damage Range _(optional)_** How many days of history the summary chart shows after each hunt. `0` means **all history** (the default). Set it to e.g. `30` if you only want the last month on the auto-posted chart.

### ⚙️ Optional Settings

Back on the Bear Tracking menu, **Settings** holds the configuration knobs (all optional, per-alliance). Pick the alliance first. Each button then shows its current value, like **Auto-Delete: On** or **Uploaders: Everyone**. Press a button to move it to the next value.

| Setting | Description |
|---|---|
| ⏳ **Session Timeout** | How long the bot waits for more screenshots before it finalizes a hunt (1-60 minutes). |
| 🗑️ **Auto-Delete** | Deletes the uploaded screenshots after the hunt is saved, keeping the channel tidy. |
| 📜 **Name History** | Also match players by their *past* names, not just their current one. (Current and event-day names are always matched.) |
| 🔒 **Uploaders** | Who may upload hunts: **Everyone** in the channel or **Admins only**. |
| 👁️ **Viewers** | Who may view the saved charts and leaderboards: **Everyone** or **Admins only**. |
| 📝 **Editors** | Who may fix an uploaded hunt on the review screen before it's saved, and finish or cancel its upload: **Uploader only** (default), **Uploader + admins** (that alliance's admins), or **Anyone** in the channel. |
| 📄 **Info Message / Pin Info** | Posts (and optionally pins) a helper message in the channel explaining what to upload. |

Uploaders and Viewers also gate the bear slash commands: `/bear_damage_add` follows Uploaders, `/bear_damage_view` and `/bear_player_history` follow Viewers. See [Commands](Commands).

### 👥 Farm Alliance

Back on the Bear Tracking menu, **Farm Alliance** links a farm or academy alliance to a main one. Pick the main alliance, then the farm alliance to link (or **Clear link** to remove it). After that, names the main roster can't place are checked against the farm roster as well, so farm-time trap accounts still match. The main roster always wins, and matched farm players are tagged `farm` on the review screen but roll up into the main alliance's hunt. This is optional; leave it unlinked and nothing changes.

---

## ⚙️ How it works

When screenshots land in the channel, the bot runs through these steps. You don't have to do anything for steps 1-6.

1. **Capture.** Someone posts the in-game bear result screenshots in the bear score channel. The bot reads every image attached.

2. **Read the text (OCR).** The bot scans each image and pulls out the rows of text: player names, damage numbers, and ranks. It starts with the alphabet you chose and retries unreadable rows with the others. The reading engines load only when needed, to keep memory use low.

3. **Clean up the numbers.** OCR often confuses letters and digits (O↔0, l↔1) and drops the thousands separators. The bot repairs damage figures so the totals come out correct.

4. **Match names to your roster.** Each name the bot read is compared against your alliance's member list (and, optionally, members' past names) to find who it belongs to. Before comparing, the bot "de-decorates" fancy names (converting stylized Greek/Cyrillic lookalike letters back to their normal Latin equivalents) so a name like `ĎƐΔΗ` is recognized as `DEAH`. If you linked a farm alliance, names the main roster misses are then tried against the farm roster.

5. **Grade each match.** Every row is tagged so you can see how sure the bot is:

   | Mark | Meaning |
   |---|---|
   | ✅ **auto** | Confident - filled in automatically. |
   | 🟡 **likely** | Probably right - shown for a quick confirm. |
   | ⚠️ **ambiguous** | Two close candidates - needs your pick. |
   | ❌ **none** | No match found - needs you to identify the player. |
   | ✏️ **manual** | You filled this one in yourself. |

6. **Use what it has learned.** If a name still can't be matched confidently, the bot checks its memory of names you've resolved before. A decorated name that OCR can never read cleanly only needs to be identified by you **once**. After that, the bot recognizes the same garbled text next time and fills it in automatically. (A confident direct match always wins over this memory, so it can't mismatch a clearly-read name.)

7. **Review and confirm.** You see the rows with their match marks and fix any that need it (see below).

8. **Save and chart.** Confirmed rows are stored against that bear hunt, and the bot generates the damage charts and leaderboards.

### 🌐 External OCR service (optional)

Reading the screenshots is the heavy part, and by default the bot does it **locally**, using memory and processing power on whatever machine hosts it. A Global Admin can instead hand that work off to an **External OCR service** under **Maintenance → External OCR Service**. The button shows **On** or **Off**, and opens a box for the service address. It comes pre-filled with the free shared service, and leaving it blank switches back to reading locally.

This is worth turning on if your bot runs somewhere small, since it keeps the heavy reading engines off your own machine. If the service is ever unreachable, the bot quietly reads that screenshot locally instead, so nothing breaks. The same setting covers **Attendance OCR** too.

---

## 🙋 Using it day to day

### Uploading a hunt

Post the screenshots for **one hunt** in the bear channel, together. The bot waits a short while (your Session Timeout) to collect everything before it finalizes, then reads them and posts a **review** message. There are two kinds of screenshot it understands, and posting both gives the most complete result:

* **The Bear Hunt result mail** - the one headed **"Battle Overview"**, showing **Rallies** and **Total Alliance Damage**, followed by the **Damage Ranking** list. This is where the bot reads the hunt's totals, so include it whenever you can.
* **The Damage Ranking reward pages** - the full participant ranking, which is handy for adding everyone below the mail's top ranks. In game, open **Bear Trap → Rewards → Damage Ranking**, or **Events → Bear Hunt → Damage Rewards → Damage Ranking** (both lead to the same list). Post as many pages as you need - you do not have to include them all.

💡 Post the mail **and** a few ranking pages together to capture every participant. The live in-trap damage list and personal rewards-only mail cannot be read.

The bot files each hunt under a **trap slot**. Slots **1** and **2** are the two traps the screenshots themselves show, and slots **3** and **4** are yours to assign for extra or farm-time traps. The bot picks the slot from the screenshot; change it with **📝 Edit Hunt** on the review screen if it belongs somewhere else.

### The review screen

The review shows every row with its match mark. Use the controls to fix anything that isn't right:

* **Edit a row…** (dropdown) - correct a misread name or damage by typing the player's **name or ID**, or pick between the bot's suggestions for an ⚠️ ambiguous row.
* **➕ Add Player** - add a row the OCR missed, or look up a brand-new player by **ID** and add them to the alliance on the spot.
* **📝 Edit Hunt** - fix the hunt's details (date, trap slot, rallies, total damage).
* **🌐 Retry OCR** - re-read the screenshots with a different alphabet if a batch of names came out garbled.
* **✅ Submit** - save the hunt. The bot stores the rows and posts the charts.
* **❌ Cancel** - discard this read without saving.

When you enter an ID that isn't in the alliance yet, the bot confirms the player is in the alliance's state and asks before adding them with **Confirm & Add**. If you use [Player Sync](Player-Sync), it takes the state, name and furnace level from the API. It refuses the add when the API places the player in another state. Fill in **Name, if adding a new player** in the same form so they join under their real name. On a row the screenshot read, that field is pre-filled with the name it showed, so check it and fix any misread letters. Leave it blank and they're added as `Player 12345678`.

### Viewing results

From **Bear Damage** you can:

* See the **damage chart** for an alliance over your chosen time range, for one trap slot or for **All Traps**.
* Open the **Top Players** leaderboard, ranked by total damage, number of hunts, or average damage.
* Browse individual **Hunts** to review or fix a past hunt and its players.

---

## ❓ Tips & troubleshooting

**"The uploader is offline and someone else needs to fix the hunt before it's saved."**
* By default only the person who uploaded the screenshots can use the review screen. Under **Settings**, pick the alliance and press **Editors** to let that alliance's admins, or anyone in the channel, fix and submit it too.

**"The bot isn't reacting to my screenshots."**
* Check that **Bear Channel Setup → Change Channel** points at the channel you're posting in, and that you're posting an *image* (not a link). If you set **Keywords**, your message must contain one of them. If it still does nothing, ask us on [Discord](https://discord.gg/apYByj6K2m).

**"Lots of names came out wrong."**
* Make sure **Character Recognition** matches the alphabet your members use, then hit **🌐 Retry OCR** on the review screen. Clearer, full-size screenshots (with the in-game header visible) read best.

**"Only the top players show up, not everyone."**
* The result mail only lists the top ranks. Add a few **Damage Ranking** reward pages in the same upload to capture everyone else, using the in-game path listed under **Uploading a hunt** above. You can post just the pages with the members the mail left out.
* If those accounts live in a separate farm or academy alliance, link it with **Farm Alliance** on the Bear Tracking menu. Their names are then matched from the farm roster and their damage rolls up into the main alliance's hunt.

**"I only have the ranking pages, not the mail."**
* You can still submit. The ranking pages fill in the players. On the review screen, use **📝 Edit Hunt** to set the **trap slot** (and rallies/total if you have them), then **✅ Submit**.

---

_See also: **[Attendance OCR](Attendance-OCR)** for recording event participation from screenshots._
