# 🩺 Bot Health

Bot Health is a dashboard that shows you whether the outside services the bot relies on are reachable, how hard your host is working (memory, disk, how long it's been running), and how big your databases and logs have grown. Alongside the readout it gives you the safe housekeeping tools to fix some common problems: reclaim space, reload updated code, see and stop long-running jobs, or restart the bot.

It is where you look when redemptions seem stuck, when the host complains it's low on space, or when you are just wondering if your bot is healthy.

⚠️ Bot Health is **Global Admin only**, from the dashboard itself down to every button on it. Regular alliance admins won't see it.

---

## 🧭 Where to find it

Run `/settings`, open **Maintenance**, then press **Bot Health**. You will land on the **Bot Health** dashboard with a row of action buttons:

* **Run Cleanup** - reclaim database space, archive old logs, and sweep away leftover files from past updates.
* **Reload Cogs** - reload the bot's feature code from disk without restarting the whole bot.
* **Restart Bot** - stop the bot and relaunch it, after a confirmation step.
* **Running Now** - see what the bot is working on in the background (gift code redemptions, member adds, state scans, Player Sync runs) and stop a job, or clear the whole queue.
* **Settings** - set when the automatic nightly cleanup runs, which day of the month the deep cleanup falls on, who gets a direct message once that deep cleanup finishes, and how long menus and confirmation dialogs stay open.
* **Back** - return to the Maintenance menu.

A green screen means everything is healthy. A yellow tint and a warning icon next to a line mean "Attention Needed"; a red tint means "Issues Detected". Healthy lines are left unmarked on purpose, so only the items that actually need you stand out.

---

## 📋 Reading the dashboard

Each panel covers one area. Here is what every line means, and when a color is worth acting on.

### Health

| Line | Description |
|---|---|
| **Overall** | The summary: **Healthy**, **Attention Needed**, or **Issues Detected**. If this is green, your bot is probably healthy. |
| **Redemption API** | Whether the game company's gift-code service (the one that actually hands rewards to your members) is reachable. "Online" is good. "Reachable, rate-limited" means it answered but asked the bot to slow down, which is normal and clears itself. "Timeout", "Connection failed", or an error means the bot currently can't reach it. |
| **Distribution API** | Whether the shared community code pool (where bots swap working gift codes with each other) is reachable. Same wording as above. If this is down, you simply stop receiving new codes from other bots until it's back; your own redemptions are unaffected. |
| **OCR Engines** | The screenshot-reading engines the bot uses for attendance and bear-damage scans. It shows how many are configured and how many are in use right now, or "Not configured" if this bot doesn't use them. |

💡 A rate-limited or briefly unreachable Redemption API is the single most common yellow you'll see, and it almost always fixes itself within minutes. Only worry (and contact support)  if it stays red for a long stretch while codes are failing to redeem.

### System

| Line | Description |
|---|---|
| **Uptime** | How long the bot has been running since it last started, like "2d 5h 13m". A very small number here means it restarted recently. |
| **Latency** | The round-trip messaging delay between the bot and Discord, in milliseconds (ms). Low is good. A high number that stays high can make the bot feel sluggish and is usually Discord's side or a slow host. |
| **Cogs** | How many feature modules ("cogs") are loaded. Just a count; useful mainly to confirm nothing failed to load after an update. |
| **Python** | The Python version the bot runs on and the kind of host it's on (for example "Container" or "Windows"). Handy to quote when asking for help. |
| **Memory** | Shown only when the bot runs in a container: how much RAM it's using against its limit. A high percentage that keeps climbing is worth watching. |
| **Queue** | The bot's background work queue: how many jobs are **queued** (waiting), **active** (running now), and **failed**. **Running Now** shows what each job is and lets you stop it. |

### Storage

| Line | Description |
|---|---|
| **Disk** | How much storage space is used and free on the host (or, in a container, the bot's own space against its quota). This turns yellow, then red, as free space runs low. |
| **Databases** | The combined size of the bot's databases. Large is not automatically bad, but a big yellow here is a hint to run cleanup. |
| **Logs** | The size of the bot's log files, and a count of any old leftover log files. Cleanup archives those away. |

### Errors and Dependencies

| Line | Description |
|---|---|
| **Logged Errors** | How many errors the bot's logs recorded in the last 24 hours, and which log file had the most. For example: "12 in the last 24 hours, mostly in gift.txt". It turns yellow at 20. To see what went wrong, open that file in the `log` folder. |
| **Dependencies** | The software packages the bot needs, checked against its own required list. "All OK" is what you want. "Missing" or "outdated" usually means an update didn't finish installing cleanly. |

---

## ⚙️ How it works

Most of what the dashboard shows is kept fresh for you automatically, so opening it is instant and never hangs.

1. **The service checks run on a schedule.** The bot checks the Redemption API and the Distribution API once an hour in the background and remembers the answer. Opening the dashboard shows that remembered result straight away and quietly kicks off a fresh check at the same time, so the screen never waits on a live network call. If the remembered reading was more than a few minutes old, reopen Bot Health a moment later to see the refreshed status.
2. **Space and size are measured on the spot.** Database sizes, log sizes, uptime, latency, and memory are read the moment you open the dashboard, so those numbers are always current.
3. **A nightly cleanup runs on its own.** Once a day, by default at 03:00 UTC (change it under Settings), the bot tidies itself: it compacts its databases, archives old log files, and sweeps away leftover files from past updates. You don't have to press anything, but **Run Cleanup** will do the same thing on demand.
4. **A monthly deep cleanup is optional.** If you switch it on, once a month the bot does a heavier database compaction (a "deep cleanup") that can reclaim more space. It's off by default because the everyday cleanup is enough for most alliances and only needed if your database grows very large.
5. **Color is decided by thresholds.** Each line has built-in thresholds. Cross the first and the line turns yellow (Attention Needed); cross the second and it turns red (Issues Detected). The **Overall** line simply reflects the worst line on the board.

---

## 🙋 Using it day to day

### Run Cleanup

Press **Run Cleanup** to tidy the bot immediately instead of waiting for the nightly run. It compacts databases to reclaim space, zips up old log files into an archive, uninstalls a few obsolete software packages left over from very old bot versions, and removes leftover folders from past updates. When it finishes it shows you a short summary of what it recovered.

Cleanup also looks for feature-code files in the bot's `cogs` folder that appear to be unused (not loaded and not referenced anywhere it could find). If it finds any, it does **not** touch them on its own. It shows you the list and asks you to confirm, with three choices: **Archive Files** moves them into a recoverable archive folder (they are never deleted), **Manage Exceptions** lets you mark a file as "keep this, it really is in use" so it stops being flagged, and **Cancel** leaves everything as-is.

⚠️ Only archive unused files you actually recognize as leftovers. The detector can occasionally flag a file that is genuinely in use; if you're not certain, use **Manage Exceptions** to protect it, or just **Cancel**. Archived files are recoverable from the archive folder, but the safe habit is to leave this alone unless you added those files yourself and know they're obsolete.

### Reload Cogs

**Reload Cogs** re-reads the bot's feature code (cog) from disk without restarting the whole bot, which is a quick way to apply a code change or try 'rebooting' a single feature without the downtime of a full restart. Pick the features to reload from the dropdown (or use **Reload All**), then **Reload Selected**. Reloading resets a feature's in-memory state such as cached data and running tasks, but your saved database data is untouched. The bot can't reload the Bot Health feature itself, and it will block a reload while important work (like a redemption run) is in flight, so wait for that to finish and try again. A running state scan does not block a reload, because it continues where it stopped.

### Restart Bot

**Restart Bot** is a full stop-and-relaunch. It asks you to confirm first and spells out what happens: open menus stop working, running tasks are canceled, the bot goes offline briefly, and no saved data is lost. On most hosts the bot reconnects on its own and the confirmation message updates to "Restart Complete" once it's back. If work is running when you press it, the dialog warns you and the confirm button changes to "Restart Anyway"; interrupted queue work is re-queued and resumes on the next start.

⚠️ On a Windows host the bot does **not** restart itself. It will stop and stay stopped until someone with access to the bot command-line starts it again. Only use Restart Bot on Windows if you can access that.

### Running Now

The bot runs slow jobs (like redeeming a code for every member, adding a list of members, a state scan, or a [Player Sync](Player-Sync) run) through a background work queue, one at a time. **Running Now** lists the job that is running, how long it has been running, and the jobs waiting behind it, in plain words such as "Redeeming gift code `ABC` for Wolves". It also shows when screenshots are being read (OCR) and when the Gift Redemption API has asked the bot to pause.

To stop a job, pick it from **Pick a job to stop** and confirm in the small private dialog. A waiting job is removed and never runs. A running gift code redemption, member add, state scan or Player Sync run finishes up at its next safe point: it keeps the work already done and posts its usual summary. Checking a new gift code and catching one member up on missed codes can't be stopped mid-run, and the screen says so; they finish on their own within a short while.

Stopping the state auto-scan also switches Auto-scan off, so it does not start again a few minutes later. Turn it back on under **Member States -> State Scan** (see [Member States](Member-States)).

**Clear Queue** removes every **queued** (waiting) and **failed** job at once and leaves the running one alone. It also asks you to confirm first.

⚠️ Removed jobs are gone, not paused. Stop a job when it is genuinely stuck or not wanted, not because a long member list is still being worked through.

---

## ⚙️ Settings reference

Press **Settings** to open a small form.

| Setting | Description |
|---|---|
| **Daily Cleanup Time (HH:MM UTC)** | The time each day the automatic tidy-up runs, entered as `HH:MM` in UTC. Defaults to `03:00`. Pick a quiet hour. |
| **Monthly Deep Cleanup Day (1-28, 0=off)** | The day of the month for the optional heavier database compaction. Enter `0` to leave it off, which is the default and fine for most alliances. |
| **Notify User ID (for issue alerts)** | The Discord user ID to send a direct message to after the monthly deep cleanup finishes. Leave it blank for no notifications. |
| **Menu timeout (minutes, 0 = never)** | How long a menu stays open before the bot forgets it. Defaults to `120`. `0` means menus never time out, which keeps every opened menu in memory until the bot restarts. A change applies to menus opened afterwards. |
| **Confirm dialog timeout (seconds, 0 = never)** | How long a confirmation dialog ("Are you sure?") waits for an answer before it expires. Defaults to `60`. `0` means they never expire. |

A menu that timed out, or that was open when the bot restarted, stays in the channel as it was. If the admin who opened it with `/settings` clicks it again, the main menu opens in its place. Anyone else, or a click on a menu opened some other way, gets a short private note to open the menu again.

---

## ❓ Tips & troubleshooting

**"The Redemption API line is yellow or red. Are gift codes broken?"**
* Usually not. "Reachable, rate-limited" is the game company's service asking the bot to slow down, and it clears itself. A brief "Timeout" or "Connection failed" is often a passing network blip. The reading is cached and refreshed hourly (and again whenever you open the dashboard), so it can lag the live service by a few minutes. Only treat it as a real problem if it stays red for a long time while your redemptions are actually failing.

* In that case, if you are running the bot on a VPS, your host's IP might be rate-limited from other bots going out from the same IP. Try asking the provider to move your bot to another host or IP.

* The `Could not reach Gift Code Redemption API` line in the bot's console is printed while the bot starts and is never updated afterwards. It records how that one check went at that one moment, and redemptions made later do not consult it, so a bot that printed it can still be redeeming codes perfectly well. Judge redemption by whether codes are actually redeeming, not by that line.

* Some hosts start the bot with a `--proxy` option, which routes the bot's traffic to the game through another server. If that proxy isn't working, redemptions fail while this line can still read "Online", because the status check doesn't go through the proxy. On a hosting panel, open the bot's startup page, remove the `--proxy` option and any address after it, then start the bot again.

**"The Distribution API is down. Will my members miss codes?"**
* No. That's only the shared pool where bots share codes with each other, so while it's unreachable you just won't pick up new gift codes automatically. Codes you add yourself and codes posted in your gift channel still work, and redemptions to your members are unaffected.

**"The Disk or Databases line turned yellow."**
* Press **Run Cleanup**. It compacts the databases and archives old logs, which reclaims space immediately. If Disk stays low afterwards, the host itself is genuinely short on space and that's a hosting-side fix, not something the bot can clear. You can try manually cleaning up `__pycache__` folders on the host to free some space.

**"There's a stack of failed or queued jobs in the Queue line."**
* Open **Running Now** to see what they are. If they're genuinely stuck (not moving over several minutes), stop the stuck one or use **Clear Queue**. A big number that's steadily shrinking is just a long run in progress, so leave that alone.

**"I clicked a menu and got a note that the button stopped working."**
* The menu timed out or the bot restarted since it was opened. Run `/settings` again. If you want menus to stay usable longer, raise **Menu timeout** under Settings.

**"I updated the bot and a feature isn't behaving."**
* Try **Reload Cogs** on that feature first, it's quick and needs no downtime. If that doesn't help, or the **Dependencies** line shows missing or outdated packages (a sign the update didn't finish installing), do a full **Restart Bot** so startup can finish the job. If you still have issues, ask for help on our [Discord](https://discord.gg/apYByj6K2m).

**"Cleanup wants to archive some cog files. Is that safe?"**
* It's cautious by design: it only ever moves files into a recoverable archive folder, never deletes them, and it always asks first. Still, only confirm files you recognize as old leftovers. If you're unsure about any of them, use **Manage Exceptions** to protect a file, or **Cancel** and leave things be.

**"I pressed Restart Bot and it never came back."**
* Check whether the **Python** line said "Windows". On a Windows host the bot does not relaunch itself and must be started again on that machine. On other hosts it should reconnect on its own within a minute or so.

---

_See also: **[Support Tickets](Support-Tickets)** for the support request that carries a health snapshot automatically._
