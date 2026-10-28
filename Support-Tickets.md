# 🆘 Support Tickets

**Request Support** points you to the people who can help with a misbehaving bot, and packages up everything they will ask you for. It is not a ticket system: pressing it does not open a ticket or notify anyone.

---

## 🧭 Where to find it

Run `/settings`, open **Maintenance**, then press **Request Support**. The **Bot Support Information** screen lists where to get help (the community Discord, the GitHub repository, and GitHub Issues for bug reports and feature requests) and carries these buttons:

* **Gather Logs** - collects your bot's recent logs and system details into a single file and sends it to you to share with support.
* **Back** - returns to the Maintenance menu.

⚠️ Only admins can use **Gather Logs**. If someone without admin rights presses it, the bot refuses and nothing is collected.

---

## ⚙️ How it works

The bot is community-run and open source. Support happens in the open, where anyone can help.

1. **It shows you where to ask.** The community Discord is for questions and general help. On GitHub, the main repository holds the code and the Issues page is for reporting bugs or requesting features.
2. **It packages the evidence for you.** Gather Logs collects every log file that changed in the last 24 hours and adds a summary file describing your setup: the bot's version, the system it runs on (operating system, Python version, whether it is in Docker), and a health snapshot. All of it is zipped into one file named for the date and time it was created.
3. **It delivers the file privately.** The bot sends the zip to your Discord DMs. If your DMs are closed, it hands you the file in the channel as a private (ephemeral) message instead. Either way, only you receive it.
4. **You share it when you ask for help.** Attach the file to your question on the community Discord or to a GitHub issue. It answers most of the first questions a helper would ask.

The health snapshot (uptime, latency, database and log sizes, dependency status, and more) comes from the bot's own health checks. See **[Bot Health](Bot-Health)** for what those numbers mean.

---

## 🙋 Using it day to day

### Getting help
For a quick question or "is anyone else seeing this?", head to the community [Discord](https://discord.gg/apYByj6K2m). For a reproducible bug or a feature request, open a GitHub issue so it is tracked. Describe what you did, what you expected, and what happened instead.

### Gathering logs to attach
Press **Gather Logs**, download the zip the bot sends you, and attach it to your Discord message or GitHub issue. Hand it over as-is. You don't need to open or edit it.

### What is inside the file
Your recent log files and a plain-text summary of your setup with the health snapshot. If nothing was logged in the last day, the bot includes a note saying so. Nothing in it is secret to you, but treat it like any server detail and only share it with the people you are asking for help.

---

## ❓ Tips & troubleshooting

**"I pressed Request Support but nobody replied. Did it send a ticket?"**
* No. Request Support doesn't message anyone. To reach someone, ask on the community Discord or open a GitHub issue, and attach a Gather Logs file.

**"I never got the file in my DMs."**
* Your Discord DMs are probably closed. Look for the private message in the channel instead. To receive it in DMs next time, allow direct messages from server members in your Discord privacy settings.

**"The bot says my support logs are too large."**
* Discord allows attachments up to 8 MB, and the bot can't send a bigger bundle in one piece. Ask on the community Discord and share only the log files that cover the time the problem happened.

**"How recent are the logs it collects?"**
* Only files changed in the last 24 hours. If the issue happened longer ago, mention that when you ask for help and share the relevant older log files by hand.

---

_See also: **[Bot Health](Bot-Health)** for the health snapshot included in the support bundle._
