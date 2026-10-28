# 🌐 Multiple Servers

One installation of the bot can serve as many Discord servers as you want. You don't need a second bot token, a second copy of the files, or a second install. Invite the same bot to the other server and it works there straight away.

The trade-off is that the bot's data is shared. Alliances, members, gift codes and admins all live in one set of databases on the machine hosting the bot, not inside any Discord server. Channels, notifications and themes are set separately in each server. A new server starts with a clean slate on top of the same shared roster.

---

## 🧭 Inviting the bot to another server

You generate a fresh invite link from the same Discord application you set the bot up with. See [Creating a Discord Application](Creating-a-Discord-Application).

1. Open your application in the [Discord Applications Portal](https://discord.com/developers/applications).
2. In the left sidebar under **Settings**, click **OAuth2** and scroll down to **OAuth2 URL Generator**.
3. Under **Scopes**, tick **bot**.
4. Under **Bot Permissions**, tick **Administrator**.
5. Copy the URL at the bottom of the page, open it in your browser, pick the server and confirm.

💡 The bot token stays the same. The token is how your installation logs in as the bot. An invite link only says which server to add it to, and generating one never affects the token or the servers the bot is already in.

⚠️ The bot needs **Administrator** in every server it joins. Without it, `/settings` refuses to open and tells you so.

Slash commands like `/settings` and `/register` are available in a newly joined server as soon as the bot is in it.

---

## ⚙️ How it works

1. **One bot, one set of databases.** Everything the bot knows sits in its `db` folder on the machine hosting it. Adding or removing a server never adds or deletes alliance data.

2. **Each alliance is stamped with the server it was created in.** When you use **Add Alliance**, the bot records which Discord server you were in. A Server Admin's access is based on that stamp. There is no button to move an alliance to a different server afterwards.

3. **Admins are bot-wide accounts.** The admin list is a single list for the whole bot. What each admin can reach is worked out per server from that stamp. See [Permissions](Permissions).

4. **Per-server settings are stored against the server ID.** Notifications, ID channels and an applied theme are saved with the Discord server they were set up in. They never leak into another server.

---

## 🔀 What's shared and what's separate

| Thing | Scope |
|---|---|
| 🛡️ Alliances and their member lists | Shared - one roster for the whole bot, whichever server the alliance was created in |
| 🆔 Player IDs | Shared - a player ID can exist only once across the entire bot, in one alliance |
| 🏷️ Alliance names | Shared - **Add Alliance** rejects a name that already exists anywhere on the bot |
| 🎁 Gift codes | Shared - a code added in one server is redeemed for every alliance on the bot |
| 📊 Attendance, bear hunt and history records | Shared - they belong to the member and the alliance, not to a server |
| 🔐 The admin list | Shared - one list of admins, with per-server scoping (see below) |
| 🔧 Backups, updates, bot health and bot presence | Shared - one installation, one set of maintenance settings |
| 🔄 Player Sync setup | Shared - one API connection, key and request budget for the whole bot |
| 🔔 Notifications | Per server - each server keeps its own, and they only fire in the server they were created in |
| 📥 ID Channel | Per server - the same alliance can take registrations in a different channel in each server |
| 🎨 Theme | Per server - **Apply to Server** overrides the bot-wide default for that server only |
| 📢 Activity Log, Redemption Log, Sync Log, bear score channel, gift code channel | Per alliance - one channel each for the whole bot, not one per server |
| 🏛️ Minister Scheduling | One server only - it binds to the first server it is opened in |

---

## 🙋 Using it day to day

### Who sees what

An admin's tier decides how far across your servers they can see. Server Admin is narrower than it sounds.

* **Global Admin** works in every server the bot is in and sees every alliance and every member, no matter where the alliance was created.
* **Server Admin** sees only the alliances created in the Discord server they are using the bot from. In any other server they see nothing.
* **Alliance Admin** sees only the alliances they were assigned, and can reach them from any server the bot is in.

Full detail is on [Permissions](Permissions).

### Running the same alliance in two servers

An alliance exists once on the bot. A Global Admin can open it from either server and sees the same roster.

⚠️ Its report channels don't split. If someone sets an alliance's bear score channel (or any other alliance channel) from the second server, the report moves there and stops posting in the first.

### Adding members who are already on the bot

If you add an ID that another alliance already has, even one on a different server, it comes back under **Already Exists**. To move them, use **Transfer Members** (or **Transfer (n)** on the member list).

### Minister Scheduling

Minister Scheduling binds to the first server it is opened in, and its menus and posted schedules stay there. A Global Admin can unbind it with **Delete Server ID** and set it up again elsewhere. See [Minister Scheduling](Minister-Scheduling).

---

## 🔁 Moving the bot to a different server

The databases live with the bot rather than with Discord. Moving to a new server loses nothing:

1. **🔗 Invite the bot to the new server _(required)_** Use the steps above, and give it **Administrator** there.
2. **✅ Check your data is there _(recommended)_** Run `/settings` in the new server as a Global Admin. Your alliances and members are all present.
3. **🔕 Rebuild anything per-server _(required)_** Notifications, ID channels and the applied theme don't follow you across. Set them up again in the new server.
4. **👋 Remove the bot from the old server _(optional)_** Only once you are happy with the new one. Leaving it in both is fine too.

⚠️ Alliances keep the stamp of the server they were created in, and nothing in the bot moves that stamp. After a move, a Global Admin reaches everything from the new server as normal, but a Server Admin there sees no alliances at all. Promote the people who need access to Global Admin, or assign them as Alliance Admin for the alliances they run.

When the bot is removed from a server, that server's notifications are paused rather than deleted. Every Global Admin gets a direct message listing them with **Re-enable** and **Delete Permanently** buttons. After a move the old channels are gone for good. Choose **Delete Permanently**, then build the notifications again in the new server.

If Minister Scheduling was bound to the old server, run **Delete Server ID** before you remove the bot from it. Then reopen Minister Scheduling in the new server to bind it there.

---

## ❓ Tips & troubleshooting

**"The bot joined my second server but `/settings` does nothing."**
* It is missing **Administrator** in that server. Go to server settings, open **Roles**, find the bot's role, and turn on Administrator. If it has Administrator and the command still does nothing, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"I created an alliance in my other server and now I can't see it."**
* You are a Server Admin. Either run the bot from the server the alliance was made in, or have a Global Admin assign you to that alliance as an Alliance Admin. That works from any server.

**"It says the alliance name already exists, but I don't have one with that name."**
* Another server on the same bot does. Pick a name that isn't in use anywhere. Adding the alliance tag or the state number is the usual way around it.

**"Notifications stopped after I took the bot out of a server."**
* They are paused, not deleted. To get them back, the bot has to be in that server again. Otherwise use **Delete Permanently** to clear them.

---

_See also: **[Permissions](Permissions)** for what each admin tier reaches across servers, and **[Alliances](Alliances)** for the member data that is shared between them._
