# 🌐 Multiple Servers

One installation of the bot can serve as many Discord servers as you want. You do not need a second bot token, a second copy of the files, or a second install. Invite the same bot to the other server and it works there straight away.

The trade-off is that the bot's data is shared. Alliances, members, gift codes and admins all live in one set of databases on the machine hosting the bot, not inside any particular Discord server. Channels, notifications and themes are set separately in each server, so a new server starts with a clean slate on top of the same shared roster.

---

## 🧭 Inviting the bot to another server

You generate a fresh invite link from the same Discord application you set the bot up with, see [Creating a Discord Application](Creating-a-Discord-Application).

1. Open your application in the [Discord Applications Portal](https://discord.com/developers/applications).
2. In the left sidebar under **Settings**, click **OAuth2** and scroll down to **OAuth2 URL Generator**.
3. Under **Scopes**, tick **bot**.
4. Under **Bot Permissions**, tick **Administrator**.
5. Copy the URL at the bottom of the page, open it in your browser, pick the server and confirm.

💡 The bot token stays the same. A token is what your installation uses to log in as the bot; an invite link only says which server to add it to. You can generate as many invite links as you need, and generating one never affects the token or the servers the bot is already in.

⚠️ The bot needs **Administrator** in every server it joins. Without it, `/settings` refuses to open and tells you so.

Slash commands are registered for the bot as a whole rather than per server, so `/settings`, `/register` and the rest are available in a newly joined server as soon as the bot is in it.

---

## ⚙️ How it works

1. **One bot, one set of databases.** Everything the bot knows sits in its `db` folder on the machine hosting it. Discord servers do not hold any of it, which is why adding or removing a server never adds or deletes alliance data.

2. **Each alliance is stamped with the server it was created in.** When you use **Add Alliance**, the bot records which Discord server you were in at the time. That stamp is what a Server Admin's access is based on. There is no button to move an alliance to a different server afterwards.

3. **Admins are bot-wide accounts.** The admin list is a single list for the whole bot. What each admin can actually reach is worked out per server from that stamp, see [Permissions](Permissions).

4. **Per-server settings are stored against the server ID.** Notifications, ID channels and an applied theme are saved with the Discord server they were set up in, so they never leak into another server.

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

An admin's tier decides how far across your servers they can see. This is the part people get wrong most often, because Server Admin sounds broader than it is.

* **Global Admin** works in every server the bot is in and sees every alliance and every member, no matter where the alliance was created.
* **Server Admin** sees only the alliances created in the Discord server they are using the bot from. In any other server they see nothing.
* **Alliance Admin** sees only the alliances they were assigned, and can reach them from any server the bot is in.

Full detail is on [Permissions](Permissions).

### Running the same alliance in two servers

An alliance exists once on the bot, so there is no second copy to configure. A Global Admin can open it from either server and the roster is the same either way.

Its report channels do not split, though. Each alliance has one Activity Log, one Redemption Log, one Sync Log, one bear score channel and one gift code channel for the whole bot. If someone sets an alliance's bear score channel from the second server, the report moves there. It does not start posting in both.

⚠️ The second server does not get its own copy. Setting an alliance channel again overwrites the previous one, wherever it was.

### Adding members who are already on the bot

A player ID can only be in one alliance. If you try to add an ID that another alliance already has, even one on a different server, it comes back under **Already Exists** instead of being added. To put them somewhere else, use **Transfer Members** (or **Transfer (n)** on the member list) rather than adding them again.

Alliance names work the same way: **Add Alliance** checks the name against every alliance on the bot, so two servers cannot both have an alliance called the same thing.

### Minister Scheduling

Minister Scheduling is the one feature that is not multi-server. It binds itself to the first Discord server it is opened in, and all of its menus and posted schedules stay there. A Global Admin can unbind it with **Delete Server ID** and set it up again elsewhere, see [Minister Scheduling](Minister-Scheduling).

---

## 🔁 Moving the bot to a different server

Because the databases live with the bot rather than with Discord, moving to a new server loses nothing:

1. **🔗 Invite the bot to the new server _(required)_** Use the steps above, and give it **Administrator** there.
2. **✅ Check your data is there _(recommended)_** Run `/settings` in the new server as a Global Admin. Your alliances and members are all present.
3. **🔕 Rebuild anything per-server _(required)_** Notifications, ID channels and the applied theme do not follow you across. Set them up again in the new server.
4. **👋 Remove the bot from the old server _(optional)_** Only once you are happy with the new one. Leaving it in both is fine too.

⚠️ Alliances keep the stamp of the server they were created in, and nothing in the bot moves that stamp. After a move, a Global Admin reaches everything from the new server as normal, but a Server Admin there sees no alliances at all. Promote the people who need access to Global Admin, or assign them as Alliance Admin for the alliances they run.

When the bot is removed from a server, any notifications belonging to that server are paused rather than deleted, and the bot sends every Global Admin a direct message listing them with **Re-enable** and **Delete Permanently** buttons. After a move the old channels are gone for good, so **Delete Permanently** is the right choice, then build the notifications again in the new server.

If Minister Scheduling was bound to the old server, run **Delete Server ID** before you remove the bot from it, then reopen Minister Scheduling in the new server to bind it there.

---

## ❓ Tips & troubleshooting

**"The bot joined my second server but `/settings` does nothing."**
* It is missing **Administrator** in that server. Go to server settings, open **Roles**, find the bot's role, and turn on Administrator. If it has Administrator and the command still does nothing, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"I created an alliance in my other server and now I can't see it."**
* You are a Server Admin, and Server Admins only see alliances created in the server they are using. Either run the bot from the server the alliance was made in, or have a Global Admin assign you to that alliance as an Alliance Admin, which works from anywhere.

**"It says the alliance name already exists, but I don't have one with that name."**
* Another server on the same bot does. Names are checked across the whole bot, not per server, so pick a name that is not in use anywhere. Adding the alliance tag or the state number is the usual way around it.

**"My bear reports suddenly started arriving in the other server."**
* Someone set that alliance's bear score channel from the other server. There is one channel per alliance, so the newer setting replaced the old one. Set it back from the server you want the reports in.

**"Notifications stopped after I took the bot out of a server."**
* That is expected. They are paused, not deleted, and the Global Admins get a direct message with the list. If you want them back, the bot has to be in that server again; otherwise use **Delete Permanently** to clear them.

---

_See also: **[Permissions](Permissions)** for what each admin tier reaches across servers, and **[Alliances](Alliances)** for the member data that is shared between them._
