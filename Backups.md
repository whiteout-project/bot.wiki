# 💾 Backups

Your bot stores a lot of information: every alliance, every member, their states, gift code history, attendance, settings, all of it. Backup are a copy of all that information, zipped up so you can restore it back if something ever goes wrong. Hard drives fail, a bad update can break things, and a wrong click can delete something you spent hours on. A recent backup turns any of those from a disaster into a five-minute fix.

The bot backs itself up on a schedule, so you are covered out of the box.

⚠️ The whole Backup System menu is **Global Admin only**. Regular alliance admins will not see it.

---

## 🧭 Where to find it

Run `/settings`, open **Maintenance**, then press **Backup System**. You will land on the **Backup System** menu, with these buttons:

* **Set Password** - set a password so future backups are encrypted; anyone who gets the file needs the password to open it.
* **Create Backup** - make a backup right now, either sent to your Discord DMs or saved on the server.
* **Auto Backup Settings** - turn scheduled backups on or off, set how often they run, and how many are kept.
* **View Local Backups** - list the backup files saved on the server and clean up old ones.
* **Back** - return to the Maintenance menu.

---

## 🛠️ Setting it up

There is nothing you have to do to be protected: automatic backups are already on when the bot starts, running every 3 hours and keeping the most recent 2. The steps below are optional ways to tailor things to your liking.

1. **Set a password _(recommended)_.** Press **Set Password** and type a password. From then on, every backup the bot makes for you is encrypted, so even if the file ends up in the wrong hands the data inside stays locked. Leave the box empty and submit to remove the password again. Keep this password somewhere safe, because without it an encrypted backup cannot be opened, not even by you.
2. **Keep a backup off the server _(optional)_.** A backup that lives on the same server as the bot will not help if that whole server dies. Press **Create Backup** and choose **Send to DM** now and then, so you always have a recent one sitting safely in your own Discord messages.
3. **Adjust the schedule _(optional)_.** Open **Auto Backup Settings** to change how often backups run or how many are kept, or to switch automatic backups off entirely if you would rather handle it by hand.

---

## ⚙️ How it works

1. **On a timer.** With automatic backups on, the bot quietly checks the clock and, once your chosen interval has passed since the last one, makes a fresh backup on its own. You do not have to be online or press anything.
2. **A safe snapshot.** The bot backs up every one of its databases: alliances and members, states, gift codes and their history, attendance, notifications, themes, settings, and the rest. It does this in a way that stays consistent even while the bot is actively writing, so a backup never catches the data half-written.
3. **Zipped and labelled.** All those copies are bundled into a single `.zip` file, along with a short README that spells out when it was made and how to restore it. If you set a password, the zip is encrypted with it.
4. **Where it is kept.** Automatic backups are saved into a `backups` folder on the server next to the bot. Manual backups can go there too, or straight to your Discord DMs, your choice.
5. **Tidied up automatically.** To stop old backups piling up and filling the disk, the bot keeps only the most recent few of each kind (automatic and manual) and deletes the rest. You control those keep counts under Auto Backup Settings.
6. **Watches the disk.** Before making a backup the bot checks there is room. If space is tight it skips the backup rather than filling the drive, and the menu shows a low disk space warning when free space drops under 100 MB.

---

## 🙋 Using it day to day

### Making a backup right now
Press **Create Backup** and pick one of two options:

* **Send to DM** - the bot sends the backup straight to your Discord direct messages. Handy for keeping an off-server copy, but Discord caps the file at around 24 MB, and the file expires from Discord after 30 days, so download and store it somewhere of your own.
* **Save Locally** - the bot saves the backup into its `backups` folder on the server. No size limit, and it stays until you (or the automatic cleanup) remove it.

Either way you get a confirmation with the file name and size. If you set a password earlier, the file is encrypted and its name ends in `_encrypted`.

### Managing saved backups
Press **View Local Backups** to see the backups saved on the server, each with its size and the date and time it was made, plus a summary of how many you keep of each type. The **Clean Old Backups** button trims anything beyond your keep limits (for example, if you keep 5 manual and 2 automatic, it removes the older extras). If everything is already within limits it simply tells you there was nothing to remove.

### Changing the schedule
Press **Auto Backup Settings** to fine-tune the automatic backups:

* **Auto Backup: On / Off** - toggle scheduled backups on or off.
* **Edit Interval** - set how many hours to wait between backups (1-168, so anywhere from hourly to weekly).
* **Edit Retention** - set how many backups to keep of each type: automatic (1-30) and manual (1-30). Older ones past the limit are deleted automatically.

### Restoring from a backup
Restoring is a deliberately manual, hands-on job; there is no "restore" button in the bot, on purpose, because putting data back means overwriting everything currently there. When you genuinely need it, the steps (also written inside each backup's README) are:

1. Get the backup `.zip` file and unzip it. If it is encrypted, you will need the password you set.
2. Replace the contents of the bot's `db` folder with the database files from the zip.
3. Restart the bot.

After the restart the bot is running on the restored data, exactly as it was at the moment that backup was made.

⚠️ Restoring overwrites the bot's current data completely. Everything that changed since that backup was taken (members added, codes redeemed, settings changed) is replaced by the older copy and cannot be recovered. Only restore when you genuinely want to roll back to that earlier state, and if you are unsure, make a fresh backup of the current data first so you can change your mind.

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
* They are saved as `.zip` files in a `backups` folder on the server, right next to the bot. Press **View Local Backups** to see the list with names, sizes, and timestamps. They are not sent anywhere by themselves, so if you want a copy off the server, use **Create Backup - Send to DM** now and then.

**"The bot says it could not create a backup."**
* Almost always this is disk space. The menu shows your free space, and warns you when it drops under 100 MB. Free up room (start with **View Local Backups - Clean Old Backups**) and try again. A DM backup can also fail simply because the file is over Discord's ~24 MB limit; in that case use **Save Locally** instead. If it keeps failing with plenty of free space, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"I set a password and now I cannot open my backup."**
* An encrypted backup can only be opened with the exact password that was set when it was made. There is no way to recover the data without it, by design. Store the password somewhere safe and separate from the backups, and if you have lost it, the only fix is to set a new password and make fresh backups going forward.

**"How do I put a backup back?"**
* See "Restoring from a backup" above. In short: unzip the file, replace the bot's `db` folder contents with the files inside, and restart the bot. Remember it overwrites everything newer than that backup, so be sure you want to roll back before you do it.

**"Do I still need my own backups if automatic ones are on?"**
* Yes, keep at least one off-server copy. Automatic backups live on the same machine as the bot, so if that machine is lost or its disk fails, they go with it. A quick **Send to DM** every so often (then downloaded and kept safe) means you are still covered even in the worst case.

**"Can I back up more or less often?"**
* Yes. Open **Auto Backup Settings - Edit Interval** and set anything from 1 hour to 168 hours (a week). Backing up more often means less lost if something goes wrong, at the cost of a bit more disk use; **Edit Retention** controls how many are kept so it never runs away with your space.
