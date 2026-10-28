# 🎨 Themes

Themes control how the bot **looks**: the emojis on every button and message, the colors of its embeds, and the divider lines inside them. Use the built-in default, pick a different theme, or build your own. Each Discord server can use its own theme. Themes are purely cosmetic and never change how a feature works.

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
* **Share Online (soon)** - reserved for a future theme-sharing website, and disabled.
* **Main Menu** - back to the main settings menu.

---

## 🎨 What's in a theme

A theme has three editable parts:

* **Icons** - the themed emojis used across every button and message (the check mark, home button, settings gear, event icons, and so on).
* **Colors** - the colors of the bot's message panels (and a couple used on chart headers).
* **Dividers** - the decorative separator lines the bot draws inside its messages.

Every server uses one theme at a time: its own applied theme, or else the bot-wide **Global Active** default.

---

## 👤 Who can change themes

| Action | Who can do it |
|---|---|
| Apply a theme to your server (or revert to global) | Any admin |
| Create a new theme | Any admin |
| Import or export a theme | Any admin |
| Edit a theme | The server that created it, or a Global Admin |
| Delete a theme | The owner or a Global Admin (with the checks below) |
| Set the bot-wide default (**Set Default**) | Global Admin only |

A theme is owned by the server it was created on. The built-in **default** theme can be edited but never deleted.

---

## 🙋 Using it day to day

### Switching to a different theme

Pick a theme from the dropdown. **Apply to Server** uses it on your server only, the safe choice for a single alliance. **Set Default** changes the bot-wide default. To go back to the default from your server's own theme, click **Revert to Global**.

### Creating your own theme

Click **Create** and give it a name (and an optional description). The editor opens with a copy of the default. Change only the parts you want.

### Editing a theme

In the editor you can:

* **Pick an icon category** (Status, Navigation, Actions, Display, Events, Minister, and more) to change individual icons. Choose an icon, then either **Enter URL** (paste a direct image link or an emoji) or send an emoji or image in the chat within 5 minutes. The bot turns an uploaded image into a custom emoji it hosts for you.
* **Dividers** - edit the Upper, Middle, and Lower divider lines (a start piece, a repeating pattern, an end piece, and a length), with an option to wrap them in a code block so Discord doesn't reformat them.
* **Colors** - set the four embed panel colors and two header colors, either by typing a hex code (like `#3AA3FF`) or picking from ready-made swatches (Blue, Red, Green, Gold, Purple, Pink, Teal, Orange, Gray, White).
* **Reset Icons / Reset Colors / Reset Dividers** - put a section back to the default look.
* **Preview** - see sample screens rendered with your theme.
* **Save & Exit** - return to the Themes menu. Your edits save as you make them.

### Importing and exporting

**Export** downloads the selected theme as a `.json` file. To bring one in, click **Import** and send the `.json` file in the channel (or use `/pimp import`). Imported themes arrive switched **off** and never overwrite the default. If the name is taken, the bot adds a number. Apply it when you're ready.

### Deleting a theme

Select a theme, click **Delete** and confirm. You can't delete the built-in **default**, the current **global default**, or any theme a server is still using. Switch those off first if you need to remove one.

If you prefer typing commands, there's also a `/pimp` command group (`/pimp menu`, `set`, `global`, `import`, `export`, and more).

---

## ❓ Tips & troubleshooting

**"Some icons show up as a ghost 👻."**
* The bot has lost access to one of the theme's custom emojis. Re-import the theme, or make sure the bot still has access to those emojis. If the ghosts keep returning, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"The Edit button is grayed out."**
* You can only edit themes your own server created, unless you're a Global Admin. A small ✎ in the dropdown marks the themes you can edit. Make your own with **Create** to customize it freely.

**"I changed the default but my server looks the same."**
* Your server has its own theme applied, and the global default doesn't touch it. Click **Revert to Global** to follow the default again.

**"My custom image won't set as an icon."**
* Use a direct image link ending in `.png`, `.jpg`, `.gif`, or `.webp`, attach the image, or paste an emoji. Oversized images are shrunk automatically.
