# 📈 Power Change Tracking

Every time the bot learns a fresh Power number for one of your members, it quietly writes down what the number used to be, what it is now, and by how much it moved. That running record is Power Change Tracking, and it is what turns a pile of screenshots into a simple "who grew and who is slipping" picture of your alliance. It follows two numbers for each member: **Power** (a player's overall strength score, the big total you see on their profile) and **Combat Power** (the fighting-strength portion of that total, shown in-game during Foundry registration).

There is nothing to switch on and nothing to configure. As soon as your admins are uploading attendance screenshots, entering power by hand, or running [Player Sync](Player-Sync) with its Power field set, the tracking fills itself in, and the increases and decreases start showing up as small badges and history lists in the places you already look.

---

## 🧭 Where to find it

Power Change Tracking is not a menu of its own. The numbers it collects surface in three places you already use:

* **Alliance History** - the **Power Changes** and **Combat Power Changes** buttons give each member's full change history, newest first. Open `/settings`, pick the alliance, click **📜 History**, then choose one. See **[Alliance History](Alliance-History)** for the full walkthrough.
* **Power Rankings** - each member's line in the rankings carries a small badge showing their most recent move, so the leaderboard doubles as a "who's climbing" board. It sits next to **📜 History** in the alliance menu.
* **The upload review screen** - right after a power screenshot is processed, the confirmation lists each updated player with their up or down badge, so you see the shift the moment the new numbers land. See **[Attendance OCR](Attendance-OCR)**.

---

## ⚙️ How it works

The whole thing runs off your screenshot uploads, the numbers you enter by hand, and Player Sync if you use it. There is no separate step to run and no setting to turn on.

1. **A fresh reading arrives.** When an admin uploads the right screenshots, the bot reads each member's Power (from Power Rankings, or from Foundry and Canyon registration mails) and their Combat Power (from Foundry registration). See **[Attendance OCR](Attendance-OCR)** for which screenshots carry which number. An admin can also type a member's Power or Combat Power with **Edit**, **Bulk Edit**, or a spreadsheet import on the member list. See **[Alliances](Alliances)**. If you use [Player Sync](Player-Sync) with its Power field set, each sync brings in a fresh Power reading too.
2. **The bot compares it to the last one.** It looks at the number it had on file for that member and, if the new reading is genuinely different, records the old value, the new value, the date, and works out the percentage change.
3. **Nothing is recorded when nothing moved.** If the new number matches the last one, no entry is written, so a member's history only ever lists real changes. Combat Power in particular only refreshes during Foundry registration (roughly once every two weeks), so expect it to update far less often than Power. That is normal, not a fault.
4. **The change is shown everywhere at once.** From that point the move appears as a badge in Power Rankings, on the upload review screen, and as a line in that member's Power Changes or Combat Power Changes history.

---

## 🙋 Using it day to day

### Reading the badges

The same small badges appear everywhere a change is shown, so you only have to learn them once:

| Badge | Meaning |
|---|---|
| ⬆️ **+X%** | The number went **up** by X percent since the last recorded reading |
| ⬇️ **-X%** | The number went **down** by X percent |
| ➡️ **0%** | No change from the previous reading |
| 🆕 | The first reading on file for this member, so there is nothing to compare it to yet |

The percentage is rounded to a whole number (for example `+11%`), and the big Power totals are shortened for easy reading, so you will see `134.0M` or `1.2B` rather than a long string of digits.

### Right after an upload

When the bot finishes reading a power screenshot it posts a **Power Recorded** result that says how many players were updated and lists them under **Updated Players**, each with their up or down badge next to their new number. This is your at-a-glance "who moved since last time" summary for that batch. Any rows the bot could not match to a member are listed separately and simply skipped, so a couple of unmatched rows on a busy screenshot is nothing to worry about. Re-upload to pick them up.

### Looking back over time

To see one member's full run of changes, open **📜 History** for the alliance and choose **Power Changes** or **Combat Power Changes**, then pick the member. Each entry reads as the old number, an arrow, the new number, and the badge, newest at the top. **[Alliance History](Alliance-History)** covers the search, time-window, and post-to-channel options on those screens.

---

## ❓ Tips & troubleshooting

**"A member shows 🆕 instead of a percentage."**
* That means it is the first Power (or Combat Power) reading the bot has stored for them, so there is nothing earlier to measure against. The next time their number updates, you will get a real percentage.

**"Combat Power badges hardly ever change."**
* That is expected. Combat Power is only visible in-game during Foundry registration, about once every two weeks, so screenshots can only bring in a new reading then. Power itself updates far more often because it rides along on more screenshot types. If you know a member's Combat Power from another source, enter it with **Edit** on the member list.

**"I did not set this up. Is it actually working?"**
* There is nothing to set up. The moment your admins start uploading attendance screenshots, the tracking runs on its own. If you are seeing no changes at all, the likeliest cause is that no power screenshots have been uploaded yet. Check that a Screenshot Upload channel exists under **[Attendance OCR](Attendance-OCR)**. If screenshots are uploading and you still see no changes, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"The percentage looks huge."**
* Each change is measured against the *previous recorded* reading, not against yesterday. If there was a long gap between two uploads, a single jump can look large because it is really several weeks of growth landing at once. That is normal.

**"A change I expected is not in the history."**
* The bot only records a reading when the number actually differs from the one on file, and it can only read what a screenshot shows. If a member's number did not move, or the screenshot with their number has not been uploaded, no entry is written. Upload the matching screenshot (Power Rankings for Power, Foundry registration for Combat Power), or enter the number with **Edit** on the member list, and the change appears.

---

_See also: **[Alliance History](Alliance-History)** for the full Power Changes and Combat Power Changes history screens, and **[Attendance OCR](Attendance-OCR)** for the screenshot uploads that feed the numbers in._
