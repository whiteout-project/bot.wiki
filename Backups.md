# 💾 Backups

The bot backs itself up every 3 hours and keeps the most recent 2, out of the box. A backup is a zipped copy of everything the bot stores: alliances, members, their states, gift code history, attendance and settings. Restore one and the bot is back where it was, whether the drive failed, an update broke something, or a wrong click deleted hours of work.

⚠️ The whole Backup System menu is **Global Admin only**. Regular alliance admins don't see it.

---

## 🧭 Where to find it

Run `/settings`, open **Maintenance**, then press **Backup System**:

* **Set Password** - encrypt future backups. Anyone who gets the file needs the password to open it.
* **Create Backup** - make a backup right now, sent to your Discord DMs or saved on the server.
* **Auto Backup Settings** - turn scheduled backups on or off, set how often they run and how many are kept.
* **View Local Backups** - list the backup files saved on the server and clean up old ones.
* **Import from JS Bot** - bring alliances, members, admins and gift code history over from the JS bot.
* **Back** - return to the Maintenance menu.

---

## 🛠️ Setting it up

Automatic backups are on from the start. These steps are optional.

1. **Set a password _(recommended)_.** Press **Set Password** and type a password. Every backup after that is encrypted. Submit an empty box to remove the password. Keep it somewhere safe: without it, an encrypted backup can't be opened, not even by you.
2. **Keep a backup off the server _(optional)_.** A backup on the same server as the bot won't help if that server dies. Use **Create Backup** → **Send to DM** now and then to keep a recent copy in your own Discord messages.
3. **Adjust the schedule _(optional)_.** Open **Auto Backup Settings** to change the interval or keep counts, or to switch automatic backups off.

---

## ⚙️ How it works

1. **On a timer.** Once your interval has passed since the last backup, the bot makes a fresh one on its own.
2. **A safe snapshot.** The bot backs up every one of its databases: alliances and members, states, gift codes and their history, attendance, notifications, themes, settings and the rest. The copy stays consistent even while the bot is writing. The settings include your [Player Sync](Player-Sync) API key if you set one. Keep your backups private.
3. **Zipped and labeled.** Everything goes into one `.zip` file with a short README on when it was made and how to restore it. If you set a password, the zip is encrypted with it.
4. **Where it is kept.** Automatic backups go into a `backups` folder on the server next to the bot. Manual backups go there too, or to your Discord DMs.
5. **Tidied up automatically.** The bot keeps only the most recent few of each kind (automatic and manual) and deletes the rest. You set those keep counts under Auto Backup Settings.
6. **Watches the disk.** If space is tight, the bot skips the backup rather than filling the drive. The menu warns you when free space drops under 100 MB.

---

## 🙋 Using it day to day

### Making a backup right now
Press **Create Backup** and pick one:

* **Send to DM** - the bot sends the backup to your Discord direct messages. Discord caps the file at 24 MB. Download it and store it somewhere of your own.
* **Save Locally** - the bot saves the backup into its `backups` folder on the server. No size limit. It stays until you or the automatic cleanup remove it.

If you set a password, the file is encrypted and its name ends in `_encrypted`.

### Managing saved backups
Press **View Local Backups** to see the backups saved on the server. **Clean Old Backups** removes anything beyond your keep limits. For example, if you keep 5 manual and 2 automatic, it removes the older extras.

### Changing the schedule
Press **Auto Backup Settings**:

* **Auto Backup: On / Off** - toggle scheduled backups.
* **Edit Interval** - set the hours between backups.
* **Edit Retention** - set how many automatic and manual backups to keep. Older ones past the limit are deleted automatically.

### Restoring from a backup
There is no restore button in the bot, on purpose: putting data back overwrites everything currently there. The steps (also in each backup's README) are:

1. Get the backup `.zip` file and unzip it. If it is encrypted, you need the password you set.
2. Replace the contents of the bot's `db` folder with the database files from the zip.
3. Restart the bot.

After the restart the bot runs on the restored data, exactly as it was when that backup was made.

⚠️ Restoring overwrites the bot's current data completely. Everything that changed since that backup was taken (members added, codes redeemed, settings changed) is replaced by the older copy and can't be recovered. Only restore when you want to roll back to that earlier state. If you're unsure, make a fresh backup of the current data first so you can change your mind.

### Importing from the JS bot
A one-time migration for communities moving over from the JS bot. Everything the JS bot stores lives in a single file called `Database.db`, and that file is all you need from the old install.

Press **Import from JS Bot**. The menu looks for a `Database.db` in the bot's folder and its `backups` folder and offers any it finds as a **Use** button. Otherwise press **Upload File** and post the `Database.db` (or a zip containing it) in the channel within 5 minutes.

You then get a preview of what will be added. Press **Start Import** to go ahead or **Cancel** to back out. The bot backs up its current data first (a `preimport` zip in the backups folder). You can undo the import by restoring that backup. The imported data is live as soon as the import finishes, no restart needed.

The import only adds what is missing. Alliances with the same name are treated as the same alliance, members already in the bot are left untouched, and running the same import twice adds nothing.

What comes over: alliances with their settings, members (ID, state, plus name and furnace level where the JS bot has them stored), admins with their alliance assignments, gift codes with each member's redemption history, ID channels, name and level change history, and test IDs. Notifications, attendance and bear data stay behind. Set those up fresh.

---

## ⚙️ Settings reference

| Setting | Default | Description |
|---|---|---|
| **Auto Backup** | On | Whether the bot makes scheduled backups by itself. |
| **Interval** | Every 3 hours | How long the bot waits between automatic backups (1-168 hours). |
| **Retention (Automatic)** | Keep last 2 | How many automatic backups to keep before deleting older ones (1-30). |
| **Retention (Manual)** | Keep last 5 | How many manual backups to keep before deleting older ones (1-30). |
| **Password** | None | An optional password that encrypts every future backup you make. |

---

## ❓ Tips & troubleshooting

**"Where do the automatic backups actually go? I never see them."**
* They are `.zip` files in a `backups` folder on the server, next to the bot. **View Local Backups** lists them. They aren't sent anywhere by themselves. For a copy off the server, use **Create Backup → Send to DM**.

**"The bot says it could not create a backup."**
* Almost always this is disk space. Free up room (start with **View Local Backups → Clean Old Backups**) and try again. A DM backup also fails when the file is over Discord's 24 MB limit. Use **Save Locally** instead. If it keeps failing with plenty of free space, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"I set a password and now I cannot open my backup."**
* An encrypted backup only opens with the exact password set when it was made. There is no way to recover the data without it. Store the password somewhere safe and separate from the backups. If you lost it, set a new password and make fresh backups going forward.

**"Do I still need my own backups if automatic ones are on?"**
* Yes, keep at least one off-server copy. Automatic backups live on the same machine as the bot. If that machine is lost or its disk fails, they go with it.

**"I imported from the JS bot but the members have no names."**
* The import copies names exactly as the JS bot stored them, and the bot can't look names up itself. Fill them in through Member Management. Screenshot features like Bear Tracking and Attendance match players by name. Those members aren't recognized until their names are set.
