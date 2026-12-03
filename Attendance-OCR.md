# 📸 Attendance OCR

Screenshot Upload records **event participation** without typing names. Someone posts the in-game event screenshots in a channel, the bot reads them, matches the players to your roster, and saves the attendance for you to review and confirm.

It supports screenshots from these sources:

| Event | Where to find the screenshot in-game |
|---|---|
| **Foundry Battle** | Mail → Alliance → *[Foundry Battle] Registration Ends* **and** *Results* |
| **Canyon Clash** | Mail → Alliance → *[Canyon Clash] Solo Participation* **and** *Legion X Battle Result* |
| **Power Rankings** | Alliance → Power Rankings |
| **Alliance Showdown** | Mail → Alliance → *Alliance Showdown Ranking* |

For **Foundry Battle** and **Canyon Clash**, upload **both** the registration mail *and* the result mail together. The bot matches who signed up against who scored to work out who attended, records their scores, and takes a snapshot from the registration mail: combat power for **Foundry Battle**, power for **Canyon Clash**.

---

## 🧭 Where to find it

Run `/settings`, open **Attendance**, pick your alliance, and choose **📥 Screenshot Upload**. There you register the channels the bot watches for event screenshots and edit the ones you have.

---

## 🛠️ Setting it up

A dedicated channel for the screenshots is recommended.

1. On the Screenshot Upload menu, click **➕ Add Channel**.
2. Pick the channel where people will post them (e.g. `#attendance`).

The channel accepts **all supported event types** right away. The bot works out which event each screenshot is on its own. From the channel's edit screen you can fine-tune:

| Option | Description |
|---|---|
| 🗂️ **Accepted event types** | Turn individual events on/off for this channel (all on by default). |
| 📄 **Info message / Pin** | Posts (and optionally pins) a helper message that explains what to upload. |
| 🔒 **Uploaders** | Who may upload - *anyone with channel access* or *admins only*.  |
| 📝 **Editors** | Who may fix a review before it's submitted, and press **Done Uploading** or **Cancel** on an upload: *the uploader only* (default), *the uploader and that alliance's admins*, or *anyone*. Like Uploaders, it applies to every Screenshot Upload channel of the alliance. |
| 🗑️ **Auto-delete screenshots** | Removes the uploader's screenshots after the bot finishes reading them. |
| 📝 **Edit Keywords** | **Usually not needed.** If you set any, the bot only processes uploads whose message text includes one of them. Handy when non-event images also get posted in the channel. Once someone's upload has started, their next screenshots join it even without the keyword. |
| 🗑️ **Remove Channel** | Stops processing screenshots here and removes the helper message if present. |

⚠️ One channel belongs to one alliance. The bot warns you if a channel is already claimed by another alliance or by Bear Tracking.

---

## ⚙️ How it works

1. **Identify the event.** The bot reads the uploaded screenshots in whatever order you sent them until it recognizes one. It works out which event it is (Foundry, Canyon, Power Rankings, Showdown) and whether it's a *registration* or a *results* mail.

2. **Read the text (OCR).** It pulls out player names and their numbers (points, power, etc.) and cleans up misread letters and digits.

3. **Match names to your roster.** Each name is compared against your alliance's member list. Decorated names still match: stylized "fancy" letters are converted back to normal ones first. For Foundry and Canyon, registered players are matched up with their results.

4. **Use what it has learned.** Names it can't read cleanly are checked against ones you've identified before. A name only needs your help **once**.

5. **Review and save.** You check the rows and fix anything that needs it (see below). Confirmed rows are recorded as attendance for that event.

### 🌐 External OCR service (optional)

By default the bot reads screenshots **locally**, using memory and processing power on the machine that hosts it. A Global Admin can hand that work off to an **External OCR service** under **Maintenance → External OCR Service**. The button shows **On** or **Off** and opens a box for the service address. It comes pre-filled with the free shared [OCR Service](https://github.com/whiteout-project/ocr-service). Leaving it blank switches back to reading locally.

This is worth turning on if your bot runs somewhere small. If the service is unreachable, the bot reads that screenshot locally instead. The same setting covers **Bear Tracking** too.

To run your own OCR service, follow its [installation guide](https://github.com/whiteout-project/ocr-service/wiki/Installation).

---

## 🙋 Using it day to day

### Uploading

1. Take the in-game screenshots for **one event** (see the table at the top).
2. Post them **together** in the upload channel. Include the screenshot **header with its timestamp**. That's how the bot tells events apart and tells registration from results.
3. The bot reads them and posts a **review** message.

💡 **A few rules for clean reads:**
* One event per upload. Don't mix screenshots from different events.
* Set your in-game interface language to **English**. Other languages aren't supported yet.
* Finish (save) your current event before starting the next upload.

### The review screen

The review lists every player the bot found, with a mark showing how confident the match is. Fix anything that isn't right, then submit:

* **Edit a row** (dropdown) - correct a misread name or number, delete the row (submit empty ID) or choose the right player for an uncertain match (by **name or ID**).
* **Add Row** - add a player the OCR missed.
* **Edit Event Info** - fix the event's date (for Canyon/Foundry, also the legion and alliance rank). Shows as **Set Date** for a Power Rankings snapshot.
* **Time** - set the event's UTC time slot (only appears for Canyon/Foundry events that have one).
* **Unmatched: On/Off** - show only the rows that still need a match. Appears whenever something is still unmatched.
* **Edit Scoreboard** - fix the state number on a scoreboard card that the screenshot reader missed or misread. Appears when the result has a scoreboard. **Submit** waits until every card has its own number.
* **Submit** - save the attendance for the event.
* **Cancel** - discard this without saving.

When you edit a row with no or an uncertain match, you can **replace the name with the player's ID** and submit:
1. If the ID is already in this channel's alliance, the row is matched to them.
2. If the bot doesn't know the ID yet, it confirms the player is in the alliance's state, adds them to the alliance under the name in **Name, if adding a new player**, then matches the row to them. That field is pre-filled with the name the screenshot showed. Check it and fix any misread letters. Leave it blank and they're added as `Player 12345678`. If you use [Player Sync](Player-Sync), the state, name and furnace level come from the API, and the bot refuses the add when the API places the player in another state.
3. If the ID belongs to a *different* alliance, the row is matched to that player but they stay where they are. It won't move anyone between alliances.

OCR isn't perfect. Always give the rows a quick check before submitting.

### Reports

Saved events show up in the normal **Attendance** reports and player history, the same as attendance you mark by hand.

---

## ❓ Tips & troubleshooting

**"The bot isn't reacting to my screenshots."**
* Confirm the channel is registered under **Attendance → Screenshot Upload**, that the event type is enabled for it, and that you posted an *image* (not a link). If **Uploaders** is set to *admins only*, regular members can't upload. If it still does nothing, ask us on [Discord](https://discord.gg/apYByj6K2m).

**"It picked the wrong event."**
* Make sure the screenshot's **header and timestamp** are visible and the in-game language is **English**.

**"Reading screenshots is slow, or the bot runs out of memory."**
* Ask a Global Admin to turn on the **External OCR service** (Maintenance → External OCR Service).
* If the service is already on, its [common issues](https://github.com/whiteout-project/ocr-service/wiki/Common-Issues) page can help.

---

_See also: **[Bear Tracking](Bear-Tracking)** for recording bear hunt damage from screenshots._
