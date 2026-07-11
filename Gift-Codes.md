# 🎁 Gift Codes

The bot redeems gift codes for your members **for you automatically**. It finds new codes, checks if they're valid, then redeems each code for every member of your alliance - so nobody has to redeem them manually.

It receives and shares codes through our Gift Code Distribution API: when any bot running this codebase finds a working code, every other bot picks it up. In practice that means new codes are redeemed themselves without you lifting a finger. This page walks you through it.

---

## 🧭 Where to find it

Run `/settings` and open **🎁 Gift Codes**. The main menu is **Gift Code Operations**, with these buttons:

* **Add Gift Code** - manually type in a new code; the bot validates it and adds it.
* **List Gift Codes** - show all active codes, when they were added, and how many players have used each.
* **Redeem Gift Code** - manually redeem a code (or all codes) for one alliance or all of them.
* **Settings** - channels, automatic redemption, priority, the validation Test ID, and more.
* **Redemption History** - review the results of past redemption runs.
* **Delete Gift Code** - remove a code from the database (Global Admin only; rarely needed).
* **Main Menu** - back to the bot's main menu.

---

## 🛠️ Setting it up

Gift Codes works out of the box: every new alliance starts with **Automatic Redemption already on**, and codes arrive from the community pool on their own, so a fresh alliance needs no setup at all. The steps below are optional extras, all under **Settings**.

1. **🔁 Automatic Redemption (already on).** Each alliance is created with automatic redemption **enabled**, so new valid codes redeem to your members by themselves. You only visit Settings → **Automatic Redemption** if you want to turn it **off** for an alliance, or switch it on for one you'd disabled (you can also **Enable All Alliances** / **Disable All Alliances** at once).

2. **📢 Set up a gift code channel.** Settings → **Channel Management** → **Configure Channel** → pick the alliance, then pick a text channel (e.g. `#giftcodes`). The bot then **watches that channel**: when anyone posts a code there, it's detected and validated automatically. Tip: follow the official WOS `#giftcodes` channel into your channel so new codes land there for you.

3. **📊 Set the order (optional, Global Admin).** Settings → **Redemption Priority** → reorder your alliances with **Move Up** / **Move Down**. This decides which alliance redeems first when a new code arrives. Only matters if you run several alliances and care about the order.

One channel belongs to one alliance, and the bot will warn you if a channel is already used elsewhere.

---

## ⚙️ How it works behind the scenes

Once it's set up, the bot handles all of this on its own.

1. **Find codes.** Codes come from three places: the **Gift Code Distribution API** (the shared pool the bot checks every few minutes, pulling in anything new), the **channel you set up** (anyone can paste a code there), and codes you **add by hand**.

2. **Validate.** Before rolling a code out to everyone, the bot tests it against the game by trying it on **a random one of your own alliance members** (they simply get the code a little early). The result is **valid**, **invalid**, or still **validating** (couldn't tell yet - it re-checks shortly). If you'd rather it always test with one specific account, you can set a **Test ID** (see below).

3. **Share.** Valid codes are pushed back up to the **Gift Code Distribution API** so everyone else's bot gets them too, and codes that turn out to be expired or invalid are cleaned out of it automatically.

4. **Redeem for members.** If Automatic Redemption is on for an alliance, the bot lines the code up to be redeemed for **every member** of that alliance, in your chosen priority order.

5. **Solve the captcha.** Each in-game redemption needs a 4-character image captcha solved. The bot does this **automatically with a local recognition model**.

6. **Go through the roster.** For each member it logs in, solves the captcha, and submits the code while skipping anyone who already has it. Redemptions are timed to respect the redemption API's rate limits, and anything that hits a temporary snag is retried automatically.

7. **Keep tidy.** Codes that expire are detected and removed, so your list stays current.

---

## 🙋 Using it day to day

Most days you don't have to do anything - codes arrive from the pool and redeem themselves. When you do want to act:

### Adding a code yourself

Click **Add Gift Code** and type it in. The bot validates it on the spot and tells you the result: **Validated** (added, and queued for auto-redemption if that's on), **Invalid** (not added), **Added (Validating)** if it couldn't tell yet, or that the code is **already in the list**. A validating code is re-checked within a few minutes and again on its regular 2-hour sweep.

### Posting a code in the channel

Just paste the code into your gift channel as plain text. The bot reacts to your message so you can see what happened at a glance: ✅ validated, ⚠️ validating, ❌ invalid, or ℹ️ already known, and replies with the details.

### Redeeming manually

Click **Redeem Gift Code**, pick an alliance (or **All Alliances**), pick a code (or **All Codes**), and confirm. The redemptions are added to a shared queue that processes them one batch at a time, and you'll get a confirmation showing how many redemptions were queued and your position in line. Use this when an alliance doesn't have Automatic Redemption on, or to push a backlog of codes to a newly added member.

### Watching progress

While a batch runs, the bot posts a live progress message that updates as it goes - showing **Total Members**, **Success**, **Already Redeemed**, **Retrying**, and **Failed**, plus a breakdown of any failures. A few "failed" rows are normal: a code only redeems if a player's furnace is high enough for that reward, and some VIP codes require Chief Concierge unlocked (~10k USD spent). Login failed or rate-limit hiccups get retried on their own, but may also error out if it happens too often.

---

## ⚙️ Settings reference

The **Settings** menu holds these options.

| Setting | Who | What it does |
|---|---|---|
| 📢 **Channel Management** | Admin | Set or remove the gift channel each alliance watches for new codes. |
| 🔁 **Automatic Redemption** | Admin | Turn auto-redemption of new valid codes on/off per alliance (or all at once). |
| 📊 **Redemption Priority** | Global Admin | Reorder which alliances redeem first. |
| 🔎 **Channel History Scan** | Admin | Scan the recent messages in a gift channel (up to 75) for codes you may have missed. |
| 🧾 **Redemption Summary** | Admin | Per-alliance: post a results summary in the gift channel after each code finishes redeeming. |
| 🆔 **Set Test ID** | Global Admin | The player ID used to validate new codes. Leave it blank to rotate through random alliance members (the default). |
| 🗑️ **Clear Redemption Cache** | Global Admin | Wipe the cache of who redeemed what, so every code can be redeemed again. Mainly used for testing - it lets the bot retry redemption for everyone. |
| ◀️ **Back** | - | Return to the main gift menu. |

### 🔍 The CAPTCHA solver

Redeeming a code in-game needs a 4-character image CAPTCHA solved, and the bot does this **automatically** with a built-in reader and specialized engine - there's nothing to turn on and nothing for you to type. The Settings menu shows a read-only **CAPTCHA Solver** status line so you can confirm it loaded and see how it's doing. If it ever fails to load (a rare startup hiccup), redemptions are skipped until the bot is restarted.

---

## ❓ Tips & troubleshooting

**"New codes aren't redeeming on their own."**
* Automatic Redemption is on by default, so first confirm it hasn't been switched off for that alliance (Settings → **Automatic Redemption**). Then glance at the **CAPTCHA Solver** status line in the Settings menu - if the reader failed to load at startup, redemptions are skipped until it is working.

**"The bot ignores codes posted in my channel."**
* One channel is watched per alliance. Confirm the channel is set under **Settings → Channel Management** for that alliance, and post the code as plain text (not inside a link or an image). Ensure the bot isn't rate-limited by Discord at the moment.

**"Some members show as Failed."**
* That's usually normal: a player's furnace may be too low for that reward or they didn't spend enough to redeem the VIP code, an account may be invalid (eg. banned or deleted), or the Gift Redemption API rate-limited a request (those retry automatically). The failure breakdown tells you which.

**"A code I added seems to be stuck on Validating."**
* The bot couldn't get a clear yes/no from the game yet. It re-checks within a few minutes and again on its 2-hour sweep, and will redeem it automatically once it confirms the code is valid.