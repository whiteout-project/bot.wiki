# 🩺 Bot Health

Bot Health shows whether the outside services the bot relies on are reachable, how hard your host is working (memory, disk, uptime), and how big your databases and logs have grown. It also gives you the safe housekeeping tools: reclaim space, reload updated code, see and stop long-running jobs, or restart the bot. Look here when redemptions seem stuck, when the host is low on space, or when you want to know if your bot is healthy.

⚠️ Bot Health is **Global Admin only**, from the dashboard down to every button on it.

---

## 🧭 Where to find it

Run `/settings`, open **Maintenance**, then press **Bot Health**.

* **Run Cleanup** - reclaim database space, archive old logs, and sweep away leftover files from past updates.
* **Reload Cogs** - reload the bot's feature code from disk without restarting the whole bot.
* **Restart Bot** - stop the bot and relaunch it, after a confirmation step.
* **Running Now** - see what the bot is working on in the background (gift code redemptions, member adds, state scans, Player Sync runs) and stop a job, or clear the whole queue.
* **Settings** - set when the automatic nightly cleanup runs, which day of the month the deep cleanup falls on, who gets a direct message once that deep cleanup finishes, and how long menus and confirmation dialogs stay open.
* **Back** - return to the Maintenance menu.

Green means everything is healthy. A yellow tint and a warning icon next to a line mean "Attention Needed". A red tint means "Issues Detected". Healthy lines stay unmarked. Only the items that need you stand out.

---

## 📋 Reading the dashboard

### Health

| Line | Description |
|---|---|
| **Overall** | The summary: **Healthy**, **Attention Needed**, or **Issues Detected**. It reflects the worst line on the board. |
| **Redemption API** | Whether the game company's gift code service (the one that hands rewards to your members) is reachable. "Online" is good. "Reachable, rate-limited" means it answered but asked the bot to slow down. That's normal and clears itself. "Timeout", "Connection failed", or an error means the bot currently can't reach it. |
| **Distribution API** | Whether the shared community code pool (where bots swap working gift codes) is reachable. Same wording as above. |
| **OCR Engines** | The screenshot-reading engines for attendance and bear-damage scans: how many are configured and how many are in use right now, or "Not configured" if this bot doesn't use them. |

### System

| Line | Description |
|---|---|
| **Uptime** | How long the bot has been running since it last started, like "2d 5h 13m". A very small number means it restarted recently. |
| **Latency** | The round-trip delay between the bot and Discord, in milliseconds (ms). Low is good. A number that stays high can make the bot feel sluggish and is usually Discord's side or a slow host. |
| **Cogs** | How many feature modules ("cogs") are loaded. Useful to confirm nothing failed to load after an update. |
| **Python** | The Python version and the kind of host (for example "Container" or "Windows"). Handy to quote when asking for help. |
| **Memory** | Shown only in a container: how much RAM the bot uses against its limit. A high percentage that keeps climbing is worth watching. |
| **Queue** | The background work queue: how many jobs are **queued** (waiting), **active** (running now), and **failed**. **Running Now** shows what each job is and lets you stop it. |

### Storage

| Line | Description |
|---|---|
| **Disk** | How much storage is used and free on the host (or, in a container, the bot's own space against its quota). It turns yellow, then red, as free space runs low. |
| **Databases** | The combined size of the bot's databases. Large isn't automatically bad, but a big yellow here is a hint to run cleanup. |
| **Logs** | The size of the log files, and a count of old leftover log files. Cleanup archives those away. |

### Errors and Dependencies

| Line | Description |
|---|---|
| **Logged Errors** | How many errors the logs recorded in the last 24 hours, and which log file had the most. For example: "12 in the last 24 hours, mostly in gift.txt". It turns yellow at 20. To see what went wrong, open that file in the `log` folder. |
| **Dependencies** | The software packages the bot needs, checked against its required list. "All OK" is what you want. "Missing" or "outdated" usually means an update didn't finish installing. |

---

## ⚙️ How it works

1. **The service checks run on a schedule.** The bot checks the Redemption API and the Distribution API once an hour and remembers the answer. Opening the dashboard shows that result straight away and starts a fresh check. If the reading was more than a few minutes old, reopen Bot Health a moment later to see the refreshed status.
2. **Space and size are measured on the spot.** Database sizes, log sizes, uptime, latency and memory are always current.
3. **A nightly cleanup runs on its own.** Once a day the bot compacts its databases, archives old log files, and sweeps away leftover files from past updates. **Run Cleanup** does the same on demand.
4. **A monthly deep cleanup is optional.** Once a month, the bot does a heavier database compaction that can reclaim more space. The everyday cleanup is enough for most alliances. You only need it if your database grows very large.
5. **Color is decided by thresholds.** Cross a line's first threshold and it turns yellow (Attention Needed). Cross the second and it turns red (Issues Detected).

---

## 🙋 Using it day to day

### Run Cleanup

**Run Cleanup** tidies the bot right away instead of waiting for the nightly run. It compacts databases, zips old log files into an archive, uninstalls a few obsolete packages from very old bot versions, and removes leftover folders from past updates. When it finishes, it shows what it recovered.

Cleanup also looks for feature-code files in the `cogs` folder that appear to be unused (not loaded and not referenced anywhere it could find). It never touches them on its own. It shows you the list with three choices: **Archive Files** moves them into a recoverable archive folder (they are never deleted), **Manage Exceptions** marks a file as in use so it stops being flagged, and **Cancel** leaves everything as is.

⚠️ Only archive files you recognize as leftovers. The detector can occasionally flag a file that is in use. If you're not certain, protect it with **Manage Exceptions**, or **Cancel**.

### Reload Cogs

**Reload Cogs** re-reads the bot's feature code (cog) from disk without a full restart. It's a quick way to apply a code change or reboot a single feature without downtime. Pick the features from the dropdown (or use **Reload All**), then **Reload Selected**. Reloading resets a feature's in-memory state such as cached data and running tasks. Your saved data is untouched. The bot can't reload the Bot Health feature itself, and it blocks a reload while important work (like a redemption run) is in flight. Wait for that to finish and try again. A running state scan does not block a reload, because it continues where it stopped.

### Restart Bot

**Restart Bot** is a full stop and relaunch. The confirmation explains what happens: open menus stop working, running tasks are canceled, the bot goes offline briefly, and no saved data is lost. On most hosts the bot reconnects on its own. If work is running, the dialog warns you and the confirm button changes to "Restart Anyway". Interrupted queue work is re-queued and resumes on the next start.

⚠️ On a Windows host the bot does **not** restart itself. It stops and stays stopped until someone starts it again from the bot's command line. Only use Restart Bot on Windows if you can reach that machine.

### Running Now

The bot runs slow jobs (like redeeming a code for every member, adding a list of members, a state scan, or a [Player Sync](Player-Sync) run) through a background work queue, one at a time. **Running Now** lists the running job, how long it has been running, and the jobs waiting behind it. It also shows when screenshots are being read (OCR) and when the Gift Redemption API has asked the bot to pause.

To stop a job, pick it from **Pick a job to stop** and confirm. A waiting job is removed and never runs. A running gift code redemption, member add, state scan or Player Sync run stops at its next safe point, keeps the work already done and posts its usual summary. Checking a new gift code and catching one member up on missed codes can't be stopped mid-run. They finish on their own within a short while.

Stopping the state auto-scan also switches Auto-scan off. That keeps it from starting again a few minutes later. Turn it back on under **Member States -> State Scan** (see [Member States](Member-States)).

**Clear Queue** removes every **queued** and **failed** job at once and leaves the running one alone. It asks you to confirm first.

⚠️ Removed jobs are gone, not paused. Stop a job when it's stuck or not wanted, not because a long member list is still being worked through.

---

## ⚙️ Settings reference

Press **Settings** to open a small form.

| Setting | Description |
|---|---|
| **Daily Cleanup Time (HH:MM UTC)** | The time each day the automatic tidy-up runs, entered as `HH:MM` in UTC. Defaults to `03:00`. Pick a quiet hour. |
| **Monthly Deep Cleanup Day (1-28, 0=off)** | The day of the month for the optional heavier database compaction. Enter `0` to leave it off (the default). |
| **Notify User ID (for issue alerts)** | The Discord user ID to send a direct message to after the monthly deep cleanup finishes. Leave it blank for no notifications. |
| **Menu timeout (minutes, 0 = never)** | How long a menu stays open before the bot forgets it. Defaults to `120`. `0` means menus never time out. Every opened menu then stays in memory until the bot restarts. A change applies to menus opened afterwards. |
| **Confirm dialog timeout (seconds, 0 = never)** | How long a confirmation dialog ("Are you sure?") waits for an answer before it expires. Defaults to `60`. `0` means they never expire. |

A menu that timed out, or was open when the bot restarted, stays in the channel as it was. If the admin who opened it with `/settings` clicks it again, the main menu opens in its place. Anyone else, or a click on a menu opened some other way, gets a short private note to open the menu again.

---

## ❓ Tips & troubleshooting

**"The Redemption API line is yellow or red. Are gift codes broken?"**
* Usually not. Rate limits clear themselves, and a brief "Timeout" or "Connection failed" is often a passing network blip. The reading can lag the live service by a few minutes. Only treat it as a real problem if it stays red for a long time while your redemptions are failing.
* In that case, if you run the bot on a VPS, your host's IP might be rate-limited by other bots using the same IP. Ask the provider to move your bot to another host or IP.
* The `Could not reach Gift Code Redemption API` line in the console is printed once at startup and never updated. Later redemptions don't consult it. Judge redemption by whether codes are redeeming, not by that line.
* Some hosts start the bot with a `--proxy` option. It routes the bot's traffic to the game through another server. If that proxy isn't working, redemptions fail while this line can still read "Online", because the status check doesn't go through the proxy. On a hosting panel, open the bot's startup page, remove the `--proxy` option and any address after it, then start the bot again.

**"The Distribution API is down. Will my members miss codes?"**
* No. While the shared pool is unreachable, you just won't pick up new gift codes from other bots. Codes you add yourself and codes posted in your gift channel still work, and redemptions are unaffected.

**"The Disk or Databases line turned yellow."**
* Press **Run Cleanup**. If Disk stays low afterwards, the host itself is short on space. That's a hosting-side fix the bot can't clear. You can try manually cleaning up `__pycache__` folders on the host to free some space.

**"There's a stack of failed or queued jobs in the Queue line."**
* Open **Running Now** to see what they are. If they're stuck (not moving over several minutes), stop the stuck one or use **Clear Queue**. A big number that's steadily shrinking is just a long run in progress.

**"I clicked a menu and got a note that the button stopped working."**
* The menu timed out or the bot restarted since it was opened. Run `/settings` again. To keep menus usable longer, raise **Menu timeout** under Settings.

**"I updated the bot and a feature isn't behaving."**
* Try **Reload Cogs** on that feature first. If that doesn't help, or the **Dependencies** line shows missing or outdated packages, do a full **Restart Bot** so startup can finish the install. If you still have issues, ask for help on our [Discord](https://discord.gg/apYByj6K2m).

**"I pressed Restart Bot and it never came back."**
* Check whether the **Python** line said "Windows". On a Windows host the bot must be started again on that machine. On other hosts it should reconnect on its own within a minute or so.

---

_See also: **[Support Tickets](Support-Tickets)** for the support request that carries a health snapshot automatically._
