# 📸 Attendance OCR

Screenshot Upload lets you record **event participation** without typing names. Someone posts the in-game event mail/result screenshots in a channel, the bot reads them, matches the players to your roster, and saves the attendance for you to review and confirm.

It currently supports screenshots from these sources:

| Event | Where to find the screenshot in-game |
|---|---|
| **Foundry Battle** | Mail → Alliance → *[Foundry Battle] Registration Ends* **and** *Results* |
| **Canyon Clash** | Mail → Alliance → *[Canyon Clash] Solo Participation* **and** *Legion X Battle Result* |
| **Power Rankings** | Alliance → Power Rankings |
| **Alliance Showdown** | Mail → Alliance → *Alliance Showdown Ranking* |

For **Foundry Battle** and **Canyon Clash**, it's recommended to upload **both** the registration mail *and* the result mail together - the bot matches who signed up against who scored in order to determine who attended, records their scores, and takes a snapshot of their power/combat power (Foundry/Canyon Registration) all in one go.

You don't need to be technical to set this up. This page will walk you through it.

---

## 🛠️ Setting up a channel (one time)

You'll need a channel to upload the screenshots - creating a dedicated one is recommended.

Once the channel is created, follow these steps:
1. Run `/settings`, open **Attendance**, pick your alliance, and choose **📥 Screenshot Upload**.
2. On the Screenshot Upload menu, click **➕ Add Channel**.
3. Pick the channel where people will post them (e.g. `#attendance`).

That's it - the channel starts accepting **all supported event types** right away. The bot figures out which event each screenshot is on its own, so you rarely need to touch anything else. From the channel's edit screen you can fine-tune:

| Option | What it does |
|---|---|
| 🗂️ **Accepted event types** | Turn individual events on/off for this channel (all on by default). |
| 📄 **Info message / Pin** | Posts (and optionally pins) a helper message that explains what to upload. |
| 🔒 **Uploaders** | Who may upload - *anyone with channel access* or *admins only*.  |
| 🗑️ **Auto-delete screenshots** | Removes the uploader's screenshots after the bot finishes reading them, keeping the channel clean. |
| 📝 **Edit Keywords** | **Usually not needed.** They act as a *filter*: if you set any, the bot only processes uploads whose message text includes one of them. Handy when non-event images also get posted in the channel. |
| 🗑️ **Remove Channel** | Stops processing screenshots here and removes the helper message if present. |

⚠️ One channel belongs to one alliance. The bot warns you if a channel is already claimed by another alliance or by Bear Tracking.

---

## ⚙️ How it works behind the scenes

When screenshots land in the channel, the bot does all of this automatically:

1. **Capture.** Someone posts the in-game event screenshots. The bot reads every image attached. If the channel has keywords set, the message text must include one of them or the upload is ignored.

2. **Identify the event.** The bot reads the uploaded screenshots in whatever order you sent them until it recognizes one, then works out which event it is (Foundry, Canyon, Power Rankings, Showdown) and whether it's a *registration* mail or a *results* mail, and routes the batch to the right reader.

3. **Read the text (OCR).** It scans each image and pulls out player names and their numbers (points, power, etc.). Misread letters and digits are cleaned up automatically.

4. **Match names to your roster.** Each name is compared against your alliance's member list to find who it belongs to. Stylized "fancy" letters are converted back to normal ones first, so decorated names still match. For Foundry and Canyon, registered players are matched up with their results.

5. **Use what it has learned.** Names it can't read cleanly are checked against its memory of ones you've identified before - so a name only needs your help **once**.

6. **Review and confirm.** You see the rows and fix anything that needs it (see below).

7. **Save.** Confirmed rows are recorded as attendance for that event, ready for reports.

### 🌐 External OCR service (optional)

Reading the screenshots is the heavy part, and by default the bot does it **locally**, using memory and processing power on whatever machine hosts it. A Global Admin can instead hand that work off to an **External OCR service** under **Maintenance → External OCR Service**. The button shows **On** or **Off**, and opens a box for the service address - it comes pre-filled with the free shared service, and leaving it blank switches back to reading locally.

This is worth turning on if your bot runs somewhere small, since it keeps the heavy reading off your own machine. If the service is ever unreachable, the bot quietly reads that screenshot locally instead, so nothing breaks. The same setting covers **Bear Tracking** too.

---

## 🙋 Using it day to day

### Uploading

1. Take the in-game screenshots for **one event** (see the table at the top for where each one lives).
2. Post them **together** in the upload channel. Include the screenshot **header with its timestamp** - that's how the bot tells events apart and tells registration from results.
3. The bot reads them and posts a **review** message.

💡 **A few rules for clean reads:**
* One event per upload - don't mix screenshots from different events.
* Upload the registration **and** result mail together for Foundry / Canyon.
* Set your in-game interface language to **English** before screenshotting - other languages aren't supported yet.
* Finish (save) your current event before starting the next upload.

### The review screen

The review lists every player the bot found, with a mark showing how confident the match is. Fix anything that isn't right, then submit:

* **Edit a row** (dropdown) - correct a misread name or number, delete the row (submit empty ID) or choose the right player for an uncertain match (by **name or ID**).
* **Add Row** - add a player the OCR missed.
* **Edit Event Info** - fix the event's date (for Canyon/Foundry, also the legion and alliance rank). Shows as **Set Date** for a Power Rankings snapshot.
* **Time** - set the event's UTC time slot (only appears for Canyon/Foundry events that have one).
* **Unmatched: On/Off** - filter the list down to just the rows that still need a match, so you can clear them quickly. Appears whenever something is still unmatched.
* **Submit** - save the attendance for the event.
* **Cancel** - discard this without saving.

When you edit a row with no/uncertain match, you can **replace the name with the player's ID** and submit. This will:
1. If the ID is already in this channel's alliance, match the row to them directly.
2. If the bot doesn't know the ID yet, it looks the player up (like the `/w` command) and adds them to the alliance, then matches the row to them.
3. If the ID belongs to a *different* alliance, it still matches the row to that player but leaves them where they are - it won't move anyone between alliances.

OCR isn't perfect - always give the rows a quick check before submitting. Every correction you make is remembered for next time, so you don't have to keep fixing the same issues.

### Reports

Once an event is saved, its participation shows up in the normal **Attendance** reports and player history - the same as attendance you'd mark by hand.

---

## ❓ Tips & troubleshooting

**"The bot isn't reacting to my screenshots."**
* Confirm the channel is registered under **Attendance → Screenshot Upload**, that the event type is enabled for it, and that you posted an *image* (not a link). If **Uploaders** is set to *admins only*, regular members can't upload.

**"It picked the wrong event."**
* Make sure the screenshot's **header and timestamp** are visible and the in-game language is **English**. If a specific event is consistently mis-detected, an admin can add a **Keyword** for it on the channel's edit screen.

**"A player didn't match."**
* Fix it on the review screen by typing their name or ID - the bot remembers the correction so the same screenshot text matches automatically next time. Make sure the player is actually in the alliance roster.

**"Foundry/Canyon results are missing who registered."**
* Upload the registration mail **and** the result mail in the same batch so the bot can pair them.

**"Reading screenshots is slow, or the bot runs out of memory."**
* Ask a Global Admin to turn on the **External OCR service** (Maintenance → External OCR Service). That moves the heavy reading off your bot's machine, and it falls back to local reading automatically if the service is down.

---

_See also: **[Bear Tracking](https://github.com/whiteout-project/bot/wiki/Bear-Tracking)** for recording bear hunt damage from screenshots._