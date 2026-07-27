# 🔐 Permissions

Permissions controls **who can manage the bot** and how much each person can touch. The bot uses four admin tiers, from the all-powerful Bot Owner down to admins limited to a single alliance, and this is where you add other admins and set what each one can reach.

The very first person to run `/settings` on a fresh bot automatically becomes the first Global Admin (and Bot Owner), so you don't set anything up to get started - you come here when you want to give someone else admin access. This page walks you through it.

---

## 🧭 Where to find it

Run `/settings` and open **Permissions** (this menu is **Global Admin only**). It shows the current Bot Owner, a count of admins by tier, and a list of every admin, with these controls:

* **+ Add admin (pick a user)…** - pick a Discord user to make them an admin.
* **Open an admin…** - pick an existing admin to change their tier or remove them.
* **View Audit Log** - a history of every permission change (who added, changed, or removed whom).
* **Claim Bot Owner** - only shown if the bot has no owner yet; the first Global Admin to click it becomes the permanent owner.
* **Back** - return to the Settings menu.

When there are more than 25 admins the list pages with **Prev** / **Next**.

---

## 👤 The admin tiers

Higher tiers can do everything the lower ones can.

| Tier | Can access |
|---|---|
| 👑 **Bot Owner** | Everything a Global Admin can, and is the one permanent "anchor" account. It can only change hands through **Transfer Owner**. |
| 🎖️ **Global Admin** | All alliances on all servers, plus admin management and the bot-wide settings. You can have several. |
| 🛡️ **Server Admin** | Every alliance that belongs to their Discord server - including ones added later. |
| 📌 **Alliance Admin** | Only the specific alliance (or alliances) they're assigned to. |

The difference between a Server Admin and an Alliance Admin is scope: a Server Admin automatically covers *all* the alliances on their Discord server, while an Alliance Admin is limited to the exact alliances you pick for them.

---

## 🛠️ Adding and managing admins

### Adding an admin

1. **👤 Pick the person.** On the Permissions menu, use **+ Add admin (pick a user)…** and choose the Discord user. (If they're already an admin, the bot tells you to open them from the list instead.)

2. **🎚️ Choose their tier.** On the Add Admin screen, the **Tier** dropdown offers **Global Admin**, **Server Admin**, or **Alliance Admin**. It defaults to **Server Admin**, which is the safe middle choice (all alliances on their server, nothing to pick).

3. **📌 Pick alliances (Alliance Admin only).** If you choose **Alliance Admin**, a second dropdown appears - select the specific alliance(s) they'll be limited to. This step is required for that tier.

4. **✅ Save.** Click **Add Admin**. That's it - they can now use the bot at their tier.

### Editing or removing an admin

Open someone from the **Open an admin…** dropdown to reach their screen. From there you can change their **Tier** (and, for an Alliance Admin, which alliances they get) and click **Save**, or click **Remove Admin** and confirm. A couple of safety rules apply: the **Bot Owner can't be edited or removed** here (use Transfer Owner instead), and you **can't remove yourself if you're the last Global Admin** - promote someone else to Global first.

### Transferring ownership

The **Bot Owner** is a single permanent account that can't be deleted, so handing it over has its own flow. Open your *own* admin entry and click **Transfer Owner**, pick another **Global Admin** to receive it, and confirm. You become a regular Global Admin and they become the Owner. The recipient has to already be a Global Admin, so promote them first if needed.

⚠️ **Bot Owner is a permission tier, not control of the bot itself.** Whoever hosts the bot - the person with the bot token and access to the machine and its databases - keeps full control no matter who holds this tier, and can always restore their own access. Transferring ownership only changes who the bot treats as its top admin. If you're genuinely handing the whole bot over to someone else, the hosting has to move across as well.

---

## ⚙️ What each tier can actually do

Being able to open a feature doesn't mean every button inside it is available to you - some actions are reserved for higher tiers, and buttons above your level show greyed out rather than hidden.

| Action | Lowest tier that can do it |
|---|---|
| View and manage your own alliances' members, gift codes, attendance, bear data, etc. | Any admin (scoped to the alliances you cover) |
| Add an alliance, export members | Server Admin |
| Transfer members | Server Admin - or an Alliance Admin who covers two or more alliances |
| Manage admins (this Permissions menu) | Global Admin |
| Self-Registration, Member States, and setting a global default theme | Global Admin |
| Gift Codes: Redemption Priority, Set Test ID, Clear Redemption Cache | Global Admin |
| Maintenance: Updates, Backups, Bot Health / restart, Bot Presence, External OCR service | Global Admin |

---

## ❓ Tips & troubleshooting

**"Should this person be a Server Admin or an Alliance Admin?"**
* A **Server Admin** covers *every* alliance on their Discord server, including any you add later. If you want to limit someone to specific alliances only, make them an **Alliance Admin** and pick those alliances. Switching a Server Admin down to Alliance tier narrows their access, and the bot warns you when it does.

**"A button is greyed out and I can't click it."**
* That action is above your tier. For example, only Global Admins can open Permissions or Member States, manage Maintenance, or set the global default theme.

**"I can't remove an admin (or the owner)."**
* The **Bot Owner** is locked - the only way to change who it is is **Transfer Owner** (and the new owner must already be a Global Admin). You also can't remove yourself while you're the **last Global Admin**; promote someone else to Global first.

**"I just added or removed an admin but nothing changed yet."**
* Admin changes take a few seconds to take effect. Give it a moment and try again.

**"Who changed our admins?"**
* Open **View Audit Log** - it records every add, tier change, removal, and ownership transfer, with timestamps.
