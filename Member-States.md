# 🗺️ Member States

The Gift Redemption API needs to know which in-game **state** each of your members belongs to before it will hand out a gift code reward. That means every member on your list needs a state on file, and a handful of them may have the wrong one or none at all. Member States is the toolkit that fills those in for you, mostly at the press of a button, and lets you correct the odd member by hand.

Most of your members are already sorted and will keep redeeming without you lifting a finger. This page walks you through the one-time cleanup, how to fix a member the bot flags during redemption, and how to set states yourself when you know them.

---

## 🧭 Where to find it

Run `/settings` and open **Alliance Management**, then press **Member States**. You will land on the Member States menu, which shows how many members have a wrong state, how many are missing one, and how many alliances still need setting up, with these buttons:

* **Wrong States** - opens the list of members the game rejected during redemption, so you can set their real state, fix a whole transferred group at once, or have the bot search for it.
* **Auto-bind Alliances** - looks at each alliance's members and sets the alliance's home state to the one most of them share; alliances whose members are genuinely split across states are marked Multistate instead.
* **Assign State to Missing** - gives every member who has no state on file their alliance's home state, instantly and without any calls to the game.
* **Detect Missing States** - for the leftover members whose state still is not known, asks the Gift Redemption API to work it out in the background, one member at a time.
* **Multistate Alliances** - open a list to mark or unmark alliances whose members come from many different states (public or mixed alliances).

---

## 🛠️ Setting it up

This is a one-time migration you run once after updating. Do the three steps in order and the vast majority of your roster is done in seconds.

1. **Auto-bind Alliances (do this first).** This reads the states your members already have and binds each alliance to the state the majority are in. Alliances with no clear majority are auto-flagged Multistate so they are never forced into the wrong state.
2. **Assign State to Missing.** Any member with a blank state now inherits their alliance's home state. This is instant and sends no game requests, so it clears the bulk of the "missing state" count immediately.
3. **Detect Missing States (only if any remain).** A few members may still be unknown, usually people who moved to a different state than their alliance. This asks the Gift Redemption API to find each one. It runs in the background and is deliberately slow - roughly 30 minutes per member - and it never sends any rewards, it only reads.

⚠️ Steps 1 and 2 are instant and safe to run anytime. Step 3 makes live requests, so only run it when there are genuinely unknown members left to fix.

---

## ⚙️ How it works behind the scenes

1. **Home state.** Each alliance gets a home state - the state its members mostly live in. New members added to that alliance default to it.
2. **Probe.** When the bot needs to confirm or discover a member's state, it sends a deliberately invalid gift code. The Gift Redemption API checks the player and state before it ever looks at the code, so a wrong state comes back as "no such player here" and the right state comes back as "that code does not exist" - which is how the bot learns the correct one without ever redeeming anything.
3. **Transfer-aware search.** Because in-game state transfers only move a city a limited distance, the bot checks the states nearest the member's last-known or alliance state first, so it usually finds the answer without scanning far.
4. **Detection runs in the background, and gift codes always come first.** Searching for a single member's state can take around 30 minutes, so it runs as a low-priority background job. The moment a gift code needs redeeming, detection steps aside, lets the whole redemption finish, then picks up exactly where it left off - even across a bot restart.
5. **Fixing a state redeems the missed codes.** Whenever a member's correct state gets set - by you or by detection - the bot automatically redeems any still-valid codes they missed while their state was wrong, so they catch up on their own.
6. **Multistate.** An alliance whose members are spread across several states is flagged Multistate and is never bound to a single state; its members simply keep their own individual states.

---

## 🙋 Using it day to day

### Adding new members
You do not need to do anything special. When you add a member (through Member Management, an ID channel, or self-registration), the bot works out their state automatically. If their alliance has a home state they are usually confirmed in one quick check; otherwise their state is filled in later by Detect Missing States, and they will still show up on your roster in the meantime.

### Fixing members flagged during redemption
After a redemption run, the summary may say a few members "have no state on file" or are "no longer in the state on file". That is normal, especially after a state transfer event. Members with no state are cleared by Assign State to Missing (and then Detect Missing States for any leftovers). Members with the wrong state are collected on the **Wrong States** screen, which gives you four ways to fix them:

* **Pick a member** from the list and type their correct state - they redeem again right away.
* **Set All to State** - put every listed member in one state at once. Use this when a whole group transferred to the same new state together.
* **Detect States** - have the bot search the game for each member's state in the background (about 30 minutes each). Good when you do not know where they went.
* **Clear List** - dismiss the warnings. Any member who is still in the wrong state simply reappears after the next redemption.

### Setting states by hand in Member Management
You can also set states from your roster. Open **Alliance Management -> Member Management**, pick an alliance, then:

* Select one member and press **Edit** to set their **name**, **furnace level** and **state** in one small form.
* Press **Bulk Edit** to set many members at once, one `id, name, level, state` per line (the box is pre-filled with the members you are looking at).
* Or export the alliance, fill in the **State** column in a spreadsheet, and import the file back - the states apply to everyone in it.

Any state you set here clears that member's wrong-state warning and starts their catch-up on missed codes, exactly like the Wrong States screen does.

### Marking a mixed alliance
If you run a public or mixed alliance where members come from all over, open **Multistate Alliances**, pick the alliance from the list, and it toggles between normal and Multistate. Multistate alliances never get bound to one state, and their members keep redeeming with their own individual states.

---

## ⚙️ Home state vs state lock

These sound similar but do different jobs, and keeping them separate is what stops a cleanup from accidentally kicking members out.

| Concept | What it is | Does it reject anyone? |
|---|---|---|
| **Home state** | The state an alliance's members mostly share. Used as the default for new members and to help resolve states. Set automatically by Auto-bind, or by you with the **Set State** button on the alliance. | No. It never blocks a member from being added or redeeming. |
| **State lock** | A deliberate restriction you turn on with the **State Lock** toggle on the alliance's hub. It uses the alliance's home state, so you set a home state first, then flip the lock on. | Yes. Only members in that exact state can be added to the alliance. |

💡 Setting a home state and turning on the lock are two separate actions, on purpose. **Set State** only ever sets the home state - it never locks anything - so cleanup and everyday state-setting can't accidentally shut anyone out. The **State Lock** toggle is the only thing that restricts who can be added, and only when you deliberately switch it on. Auto-bind likewise only sets home states, so running the migration never locks an alliance.

---

## ❓ Tips & troubleshooting

**"A redemption run showed a few members with the wrong or missing state. Did something break?"**
* No, that is expected, especially right after an in-game state transfer event. For members with no state, run Assign State to Missing. For members with the wrong state, open Wrong States and either type the correct state or use Set All to State. They will redeem fine next time, and the codes they missed are caught up automatically.

**"Detecting a state is taking forever."**
* That is normal - searching the game for one member's state can take around 30 minutes, and it checks members one at a time to stay well under the Gift Redemption API's limits. It runs in the background and never holds up gift codes, so you can leave it going. If you already know a member's state, setting it by hand (Wrong States, or Member Management -> Edit) is instant.

**"I set a member's state - do I have to redeem the old codes for them manually?"**
* No. As soon as you set the correct state, the bot queues a catch-up that redeems any still-valid codes they missed. You do not need to run anything.

**"A whole group transferred to a new state and they are all flagged."**
* Open Wrong States and use **Set All to State** - enter the new state once and it applies to every listed member at the same time, instead of detecting them one slow member at a time.

**"I run a public alliance with members from everywhere. Auto-bind won't bind it."**
* That is correct - the bot detected the mix and left it as Multistate on purpose, so it is never forced into one wrong state. Its members still redeem using their own states. You can confirm or set this yourself under Multistate Alliances.

**"Auto-bind left an alliance unbound, and it is not multistate."**
* That alliance just does not have enough members with a known state yet for the bot to pick a majority. If you know the state, set it yourself: open Alliance Management, pick the alliance, press **Set State** and enter the number - that sets the home state only, no lock. Then come back and run Assign State to Missing to fill its members. If you do not know the state, run Detect Missing States to discover it.

**"Will binding an alliance to a state kick out members who live elsewhere?"**
* No. Binding only sets the home state, which never rejects anyone. Existing members are never removed, and they keep redeeming. Only a state lock (which you set deliberately on an alliance) restricts who can be added.

**"A new member was added but has no state yet."**
* If their alliance had no home state, the bot could not guess it at add time. Set it yourself under Member Management -> Edit, or run Detect Missing States and it will find and fill in their state.
