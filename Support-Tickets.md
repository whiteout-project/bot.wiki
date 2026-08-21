# 🆘 Support Tickets

Every self-hosted bot eventually hits a moment where something misbehaves and you need someone to look at it. **Request Support** is the bot's built-in help desk for exactly that. It points you to the people who can actually help, and it packages up everything they will ask you for so you are not left digging through folders on your server.

In one place it gives you the community links to ask your question, and a one-click way to collect your bot's recent logs and system details into a single file you can hand over.

---

## 🧭 Where to find it

Run `/settings`, open **Maintenance**, then press **Request Support**. You will land on the **Bot Support Information** screen, which lists where to get help (the community Discord, the GitHub repository, and GitHub Issues for bug reports and feature requests) and carries these buttons:

* **Gather Logs** - collects your bot's recent logs and system details into a single file and sends it to you to share with support.
* **Back** - returns to the Maintenance menu.

⚠️ Only admins can use **Gather Logs**. If someone without admin rights presses it, the bot politely refuses and nothing is collected.

---

## ⚙️ How it works

This is not a mailbox that emails the developers, and pressing the button does not notify anyone on its own. The bot is community-run and open source, so support happens out in the open where anyone can help. Here is what each part actually does.

1. **It shows you where to ask.** The Bot Support Information screen links to the community Discord (for questions and general help) and to the project's GitHub: the main repository for the code, and the Issues page for reporting bugs or requesting features. You choose where to go based on what you need.
2. **It packages the evidence for you.** When you press Gather Logs, the bot gathers every log file that changed in the last 24 hours and adds a short summary file describing your setup: the bot's version, what system it is running on (operating system, Python version, whether it is in Docker), and a quick health snapshot. All of this is zipped into one file named for the date and time it was created.
3. **It delivers the file privately.** The bot tries to send the zip to your Discord DMs first. If your DMs are closed, it hands you the file right there in the channel as a private (ephemeral) message. Either way, you are the only one who receives it.
4. **You share it when you ask for help.** Once you have the file, you attach it to your question on the community Discord or to a GitHub issue. That single file answers most of the first questions a helper would ask, so you get to a real answer faster.

The health snapshot inside the summary file (uptime, latency, database and log sizes, dependency status, and more) comes straight from the bot's own health checks. See **[Bot Health](Bot-Health)** for what those numbers mean.

---

## 🙋 Using it day to day

### Getting help
Open **Request Support** and read the Bot Support Information screen. For a quick question or "is anyone else seeing this?", head to the community [Discord](https://discord.gg/apYByj6K2m). For something reproducible that looks like a genuine bug, or a feature you would like to see, open a GitHub issue instead so it is tracked. When you post, describe the problem in as much detail as you can: what you did, what you expected, and what happened instead.

### Gathering logs to attach
Press **Gather Logs**. The bot works for a moment, then sends you a zip file (in your DMs, or privately in the channel if your DMs are closed) and confirms how large the file is and how many log files it contains. Download it and attach it to your Discord message or GitHub issue. You do not need to open or edit the file. It is meant to be handed over as-is.

### What is inside the file
The zip contains two kinds of thing: your recent log files (only those changed in the last 24 hours, so it stays small and relevant), and a plain-text summary of your setup and a health snapshot. If nothing has been logged in the last day, the bot still includes a note saying so, so the file is never empty. Nothing in it is secret to you (it is your own bot's diagnostics), but treat it as you would any server detail and only share it with people you are asking for help.

---

## ❓ Tips & troubleshooting

**"I pressed Request Support but nobody replied. Did it send a ticket?"**
* No, and that is expected. Request Support does not message the developers automatically. It is a self-service help desk. To actually reach someone, use the links on the screen: ask on the community Discord, or open a GitHub issue for a bug or feature. Attaching a Gather Logs file makes it far more likely you get a fast, useful answer.

**"Gather Logs says only admins can use it."**
* That is by design. Collecting logs and system details is limited to admins. Ask a bot admin to press Gather Logs and share the file, or have your admin rights granted first.

**"I never got the file in my DMs."**
* Your Discord DMs are probably closed, so the bot could not message you privately. In that case it falls back to handing you the file directly in the channel as a private message only you can see. Look for that instead. To receive it in DMs next time, allow direct messages from server members in your Discord privacy settings.

**"The bot says my support logs are too large."**
* If the collected logs add up to more than the size Discord allows to be attached, the bot cannot send the bundle in one piece. In that case, reach out on the community Discord and share only the specific log files that cover the time the problem happened, rather than everything at once.

**"How recent are the logs it collects?"**
* Only files changed in the last 24 hours are included, on purpose, so the bundle stays small and focused on the problem you are having right now. If the issue happened longer ago, mention that when you ask for help and share the relevant older log files by hand.

---

_See also: **[Bot Health](Bot-Health)** for the health snapshot included in the support bundle._
