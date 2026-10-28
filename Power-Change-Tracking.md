# 📈 Power Change Tracking

Every time the bot learns a fresh Power number for one of your members, it writes down the old number, the new one, and how much it moved. That record turns your screenshots into a simple "who grew and who is slipping" picture of your alliance. It follows two numbers for each member: **Power** (a player's overall strength score, the big total on their profile) and **Combat Power** (the fighting-strength portion of that total, shown in-game during Foundry registration).

There is nothing to switch on or configure. As soon as your admins upload attendance screenshots, enter power by hand, or run [Player Sync](Player-Sync) with its Power field set, the tracking fills itself in.

---

## 🧭 Where to find it

Power Change Tracking has no menu of its own. Its numbers show up in three places:

* **Alliance History** - the **Power Changes** and **Combat Power Changes** buttons give each member's full change history, newest first. Open `/settings`, pick the alliance, click **📜 History**, then choose one. See **[Alliance History](Alliance-History)**.
* **Power Rankings** - each member's line carries a badge with their most recent move. It sits next to **📜 History** in the alliance menu.
* **The upload review screen** - right after a power screenshot is processed, each updated player is listed with their up or down badge. See **[Attendance OCR](Attendance-OCR)**.

---

## ⚙️ How it works

1. **A fresh reading arrives.** From uploaded screenshots, the bot reads each member's Power (from Power Rankings, or from Foundry and Canyon registration mails) and their Combat Power (from Foundry registration). See **[Attendance OCR](Attendance-OCR)** for which screenshots carry which number. An admin can also type a member's Power or Combat Power with **Edit**, **Bulk Edit**, or a spreadsheet import on the member list. See **[Alliances](Alliances)**. If you use [Player Sync](Player-Sync) with its Power field set, each sync brings in a fresh Power reading too.
2. **The bot compares it to the last one.** If the new reading differs from the number on file, it records the old value, the new value, the date and the percentage change.
3. **Nothing is recorded when nothing moved.** A member's history only lists real changes. Combat Power only refreshes during Foundry registration (roughly once every two weeks). Expect it to update far less often than Power.
4. **The change shows everywhere at once.** The move appears as a badge in Power Rankings, on the upload review screen, and in that member's Power Changes or Combat Power Changes history.

---

## 🙋 Using it day to day

### Reading the badges

The same badges appear everywhere a change is shown:

| Badge | Meaning |
|---|---|
| ⬆️ **+X%** | The number went **up** by X percent since the last recorded reading |
| ⬇️ **-X%** | The number went **down** by X percent |
| ➡️ **0%** | No change from the previous reading |
| 🆕 | The first reading on file for this member. There is nothing to compare it to yet |

The percentage is rounded to a whole number (for example `+11%`), and big Power totals are shortened, like `134.0M` or `1.2B`.

### Right after an upload

When the bot finishes reading a power screenshot, it posts a **Power Recorded** result that lists the updated players under **Updated Players**, each with their badge next to their new number. Rows the bot could not match to a member are listed separately and skipped. Re-upload to pick them up.

### Looking back over time

Open **📜 History** for the alliance, choose **Power Changes** or **Combat Power Changes**, then pick the member. Each entry reads as the old number, an arrow, the new number, and the badge, newest at the top. **[Alliance History](Alliance-History)** covers the search, time-window, and post-to-channel options on those screens.

---

## ❓ Tips & troubleshooting

**"A member shows 🆕 instead of a percentage."**
* It's the first Power (or Combat Power) reading the bot has stored for them. The next update gives a real percentage.

**"Combat Power badges hardly ever change."**
* That is expected. Combat Power is only visible in-game during Foundry registration. If you know a member's Combat Power from another source, enter it with **Edit** on the member list.

**"I did not set this up. Is it actually working?"**
* There is nothing to set up. If you see no changes at all, the likeliest cause is that no power screenshots have been uploaded yet. Check that a Screenshot Upload channel exists under **[Attendance OCR](Attendance-OCR)**. If screenshots are uploading and you still see no changes, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"The percentage looks huge."**
* Each change is measured against the *previous recorded* reading, not against yesterday. After a long gap between uploads, a single jump can be several weeks of growth landing at once.

**"A change I expected is not in the history."**
* If a member's number did not move, or the screenshot with their number has not been uploaded, no entry is written. Upload the matching screenshot (Power Rankings for Power, Foundry registration for Combat Power), or enter the number with **Edit** on the member list.

---

_See also: **[Alliance History](Alliance-History)** for the full Power Changes and Combat Power Changes history screens, and **[Attendance OCR](Attendance-OCR)** for the screenshot uploads that feed the numbers in._
