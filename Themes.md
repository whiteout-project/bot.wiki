# 🎨 Themes

Themes control how the bot **looks**: the emojis on every button and message, the colors of its embeds, and the decorative divider lines inside them. You can stick with the built-in default, pick a different theme, or build your own to match your alliance's style, and each Discord server can even use its own theme.

Themes are purely cosmetic: changing one never changes how any feature works, only how it looks.

---

## 🧭 Where to find it

Run `/settings` and open **Themes**. The main menu is **Theme Settings**, with these buttons:

* **Create** - make a brand-new theme.
* **Edit** - customize the theme selected in the dropdown (only enabled if you're allowed to edit it).
* **Import** - load a theme from a `.json` file someone shared with you.
* **Export** - save the selected theme to a `.json` file to back up or share.
* **Set Default** - make the selected theme the bot's default everywhere (Global Admin only).
* **Apply to Server** - use the selected theme on this server only. Once applied, this button becomes **Revert to Global** to switch back.
* **Delete** - remove the selected theme (with the safety checks below).
* **Share Online (soon)** - reserved for a future theme-sharing website; disabled for now.
* **Main Menu** - back to the main settings menu.

---

## 🎨 What's in a theme

A theme is three kinds of thing, all editable:

* **Icons** - the themed emojis used across every button and message (the check mark, home button, settings gear, event icons, and so on).
* **Colors** - the colors of the bot's message panels (and a couple used on chart headers).
* **Dividers** - the decorative separator lines the bot draws inside its messages.

Every server uses one theme at a time. If your server has applied its own theme, it uses that; otherwise it follows the bot-wide **Global Active** default.

---

## 👤 Who can change themes

Any admin can open Themes and use them, but making changes depends on who owns what:

| Action | Who can do it |
|---|---|
| Apply a theme to your server (or revert to global) | Any admin |
| Create a new theme | Any admin |
| Import or export a theme | Any admin |
| Edit a theme | The server that created it, or a Global Admin |
| Delete a theme | The owner or a Global Admin (with the checks below) |
| Set the bot-wide default (**Set Default**) | Global Admin only |

When you create a theme it's owned by the server you made it on. The built-in **default** theme can be edited but never deleted.

---

## 🙋 Using it day to day

### Switching to a different theme

Pick a theme from the dropdown, then choose how widely to apply it. **Apply to Server** uses it on your server only, which is the safe choice for a single alliance. **Set Default** (Global Admin only) changes the bot-wide default instead. If your server is on its own theme and you want to go back to the default, select it and click **Revert to Global**.

### Creating your own theme

Click **Create**, give it a name (and an optional description), and the editor opens straight away. A new theme starts as a copy of the default, so every icon, color, and divider is already filled in and you just change the parts you want.

### Editing a theme

From the editor hub you can:

* **Pick an icon category** (Status, Navigation, Actions, Display, Events, Minister, and more) to change individual icons. Choose an icon, then either **Enter URL** (paste a direct image link or an emoji) or just send an emoji or image in the chat within 5 minutes. The bot turns an uploaded image into a custom emoji it hosts for you.
* **Dividers** - edit the Upper, Middle, and Lower divider lines (a start piece, a repeating pattern, an end piece, and a length), with an option to wrap them in a code block so Discord doesn't reformat them.
* **Colors** - set the four embed panel colors and two header colors, either by typing a hex code (like `#3AA3FF`) or picking from ready-made swatches (Blue, Red, Green, Gold, Purple, Pink, Teal, Orange, Gray, White).
* **Reset Icons / Reset Colors / Reset Dividers** - put a section back to the default look.
* **Preview** - see sample screens (a settings menu, alliance changes, gift status, member info, and a player lookup) rendered with your theme before you commit.
* **Save & Exit** - your edits save as you make them, so this just returns you to the Themes menu.

### Importing and exporting

**Export** downloads the selected theme as a `.json` file. To bring one in, click **Import** and send the `.json` file in the channel (or use the `/pimp import` command). Imported themes always arrive switched **off** so they never change your look by surprise, they never overwrite the default, and if the name is already taken the bot adds a number to keep it unique. Apply it when you're ready.

### Deleting a theme

Select a theme and click **Delete**, then confirm. The bot protects you from breaking things: you can't delete the built-in **default**, the current **global default**, or any theme a server is still using, and admins below Global Admin can only delete themes their own server created. Switch those off first if you really need to remove one.

There's also a `/pimp` command group (`/pimp menu`, `set`, `global`, `import`, `export`, and more) if you prefer typing commands over clicking through the menu.

---

## ❓ Tips & troubleshooting

**"Some icons show up as a ghost 👻."**
* That means the bot has lost access to one of the theme's custom emojis. Re-import the theme, or make sure the bot still has access to those emojis, and the icons will come back. If the ghosts keep returning, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"The Edit button is grayed out."**
* You can only edit themes your own server created, unless you're a Global Admin. In the dropdown, a small ✎ marks the themes you're allowed to edit. Make your own with **Create** and you can customize it freely.

**"I changed the default but my server looks the same."**
* If your server has its own theme applied, the global default won't touch it. Use **Apply to Server** to set the one you want, or **Revert to Global** to follow the default again.

**"My custom image won't set as an icon."**
* Use a direct image link ending in `.png`, `.jpg`, `.gif`, or `.webp`, or attach the image, or paste an emoji. Oversized images are shrunk automatically before they're used.
