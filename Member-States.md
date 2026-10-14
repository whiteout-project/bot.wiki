# 🗺️ Member States

The Gift Redemption API needs to know which in-game **state** each of your members belongs to before it will hand out a gift code reward. That means every member on your list needs a state on file, and a handful of them may have the wrong one or none at all. Member States is the toolkit that fills those in for you, mostly at the press of a button, and lets you correct the odd member by hand.

Most of your members are already sorted and will keep redeeming without you lifting a finger.

⚠️ Member States is **Global Admin only**. Other admin tiers see the button grayed out.

---

## 🧭 Where to find it

Run `/settings` and open **Alliances**, then press **Member States**. You will land on the Member States menu with these buttons:

* **Members to Fix** - lists every member with no state on file or with a state the Gift Redemption API rejected, so you can set their state by hand, give them their alliance's state, or have the bot search for it (through your API first when [Player Sync](Player-Sync) is set up). The button shows how many members need fixing.
* **Alliance States** - give each alliance its home state automatically, and mark alliances whose members come from many different states.
* **State Scan** - let the bot look up missing and wrong states by itself while it has nothing else to do, and choose which state numbers it checks. The button shows whether it is On or Off.

---

## 🛠️ Setting it up

This is a one-time migration you run after updating. The first two steps are instant and clear the vast majority of your roster.

1. **Auto-bind Alliances _(required)_** Open **Alliance States** and press **Auto-bind Alliances**. It reads the states your members already have and gives each alliance the state most of them are in. Alliances with no clear majority are marked Multistate so they are never forced into the wrong state.
2. **Use Alliance State _(required)_** Open **Members to Fix** and press **Use Alliance State**. Every member with a blank state now gets their alliance's home state. This is instant and sends no requests to the Gift Redemption API.
3. **Scan for the rest _(optional)_** If members are still listed, press **Scan These Now** to have the bot find their states in the background, or turn on **Auto-scan** under **State Scan** and let it work through them whenever the bot is idle.

---

## ⚙️ How it works

1. **Home state.** Each alliance gets a home state, the state its members mostly live in. New members added to that alliance default to it.
2. **Your API first, if you have one.** If you use [Player Sync](Player-Sync), a scan asks the API for each member's state before anything else. Members the API places are saved straight away. Only the rest go through the steps below. Each lookup counts toward the API's daily request limit. When that limit is reached, the scan stops. It continues the next day with the members it hasn't looked up yet. Auto-scan doesn't start until the limit resets.
3. **Checking a state.** To confirm or find a member's state, the bot sends a deliberately invalid gift code. The Gift Redemption API checks the player and state before it looks at the code, so a wrong state comes back as "no such player here" and the right state comes back as "that code does not exist". The bot learns the correct state without ever redeeming anything.
4. **Likely states first.** For each member the bot first tries the alliance's state, the states their alliance-mates are in, and the states around their old one (transfers stay close to where a player started). Most members are found at this step.
5. **Then the whole range.** If the likely states miss, the bot checks every state number in the scan range, one after the other. The Gift Redemption API cannot tell a state that does not exist from a wrong one, which is why the range is a setting: by default it runs from 1 to the highest state any member or alliance has on file. Over a wide range this can take several hours per member.
6. **Gift codes always come first.** Scans run as the lowest-priority background job. When a gift code needs redeeming the scan steps aside and then continues exactly where it stopped, even after a bot restart.
7. **Two speeds.** **Scan These Now** checks several members at once at a normal pace. **Auto-scan** checks one member at a time, slowly, and only while the bot has nothing else to do: it waits while gift codes redeem, while screenshots are being read (OCR) and while the Gift Redemption API's limit is nearly used up.
8. **Fixing a state redeems the missed codes.** Whenever a member's correct state gets set, by you or by a scan, the bot redeems any still-valid codes they missed, so they catch up on their own.
9. **Not found.** A member the full range scan cannot find is skipped by Auto-scan for 30 days, then tried again. They either left the game or are in a state outside your range.

---

## 🙋 Using it day to day

### Adding new members
You do not need to do anything special. When you add a member (through Manage Members, or through an ID channel or self-registration, see [Member Registration](Member-Registration)), the bot works out their state automatically. If you use [Player Sync](Player-Sync), the bot takes the state your API reports. Otherwise, if their alliance has a home state, they're usually confirmed in one quick check. Anyone still without a state shows up under Members to Fix. A scan fills in their state later.

### Members to Fix
After a redemption run, the summary may say a few members have "No state on file" or a "Wrong state on file". That is normal, especially after a state transfer event. All of them are collected on the **Members to Fix** screen:

* **Pick a member** from the list and type their state - they redeem again right away.
* **Set All to State** - put every member with a wrong state in one state at once. Use this when a whole group transferred to the same new state together.
* **Use Alliance State** - give every member with no state their alliance's home state. Instant.
* **Scan These Now** - have the bot find each listed member's state in the background. If you use Player Sync, it looks each member up through your API first. It only scans the ones the API couldn't place. It steps aside whenever a gift code needs redeeming. When the API's daily request limit is used up, it asks you to press it again tomorrow.
* **Dismiss Warnings** - clear the wrong-state warnings. Anyone still in the wrong state reappears after the next redemption.

If you set a member's state by hand while a scan is busy with them, the scan stops for that member and keeps your value.

### Alliance States
* **Auto-bind Alliances** - give each alliance the state most of its members are in.
* **Pick an alliance** from the list to mark or unmark it as Multistate. Use this for a public or mixed alliance where members come from all over. Multistate alliances are never bound to one state, and their members redeem with their own individual states.

### State Scan
* **Auto-scan** - turn the background scan on or off. It is off after an update until you turn it on. Player Sync's Auto Sync also fills in missing states while it's on.
* **Set Range** - the lowest and highest state number to check. Leave both fields empty to go back to the default, 1 to the highest state on file. Changing the range restarts every member's scan from the beginning, because progress belongs to the old range.

You can see what a running scan is doing on this screen, and stop it from **Maintenance -> Bot Health -> Running Now** (see [Bot Health](Bot-Health)). Stopping an auto-scan there also switches Auto-scan off, so it does not start again by itself.

### Setting states by hand in Manage Members
You can also set states from your roster. Open **Alliances -> Manage Members**, pick an alliance, then:

* Select one member and press **Edit** to set their **name**, **furnace level**, **state**, **Power** and **Combat Power** in one small form.
* Press **Bulk Edit** to set many members at once, one `id, name, level, state, power, CP` per line (the box is pre-filled with the members you are looking at).
* Or export the alliance, fill in the **State** column in a spreadsheet, and import the file back - the states apply to everyone in it.

Any state you set here clears that member's wrong-state warning, exactly like Members to Fix does.

---

## ⚙️ Home state vs state lock

These sound similar but do different jobs, and keeping them separate is what stops a cleanup from accidentally kicking members out.

| Concept | What it is | Does it reject anyone? |
|---|---|---|
| **Home state** | The state an alliance's members mostly share. Used as the default for new members and to help find states. Set automatically by Auto-bind, or by you with the **Set State** button on the alliance. | No. It never blocks a member from being added or redeeming. |
| **State lock** | A deliberate restriction you turn on with the **State Lock** toggle on the alliance's hub. It uses the alliance's home state, so you set a home state first, then flip the lock on. | Yes. Only members in that exact state can be added to the alliance. |

💡 Setting a home state and turning on the lock are two separate actions, on purpose. **Set State** only ever sets the home state and never locks anything, so cleanup and everyday state-setting can't accidentally shut anyone out. The **State Lock** toggle is the only thing that restricts who can be added, and only when you deliberately switch it on. Auto-bind likewise only sets home states, so running the migration never locks an alliance.

---

## ❓ Tips & troubleshooting

**"A redemption run showed a few members with the wrong or missing state. Did something break?"**
* No, that is expected, especially right after an in-game state transfer event. Open Members to Fix: use Use Alliance State for members with no state, and type the correct state or use Set All to State for the rest. They will redeem fine next time.

**"A scan is taking forever."**
* That is normal for members the likely states did not find. Checking a wide range one state at a time can take several hours per member, and Auto-scan deliberately goes slowly so it never gets in the way. If you already know a member's state, setting it by hand is instant.

**"The scan finished but some members are still unknown."**
* They either left the game or are in a state outside your scan range. Remove them, set their state by hand, or widen the range under State Scan -> Set Range.

**"The Gift Redemption API was down and a scan was running. Are those members now marked as not found?"**
* No. When the Gift Redemption API does not answer, the bot stops that member at the state it was checking and continues from there on the next run, instead of skipping ahead.

**"A whole group transferred to a new state and they are all flagged."**
* Open Members to Fix and use **Set All to State**: enter the new state once and it applies to every member with a wrong state at the same time.

**"I run a public alliance with members from everywhere. Auto-bind won't bind it."**
* That is correct. The bot detected the mix and left it as Multistate on purpose, so it is never forced into one wrong state. Its members still redeem using their own states.

**"Auto-bind left an alliance unbound, and it is not multistate."**
* That alliance does not have enough members with a known state yet for the bot to pick a majority. If you know the state, open Alliances, pick the alliance, press **Set State** and enter the number, then run Use Alliance State. If you do not know it, run a scan. If the alliance has plenty of members with known states and still will not bind, ask on our [Discord](https://discord.gg/apYByj6K2m).

---

_See also: **[Gift Codes](Gift-Codes)** for the redemption that these states feed, and **[Player Sync](Player-Sync)** for looking states up through a player-data API._
