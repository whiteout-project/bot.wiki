🌟 Features
-----------

### 🏰 Alliances

*   Add, edit, and manage multiple alliances via the per-alliance **Alliance Hub**
*   Member operations: add (single or bulk), remove, transfer between alliances, import and export
*   Edit names, Furnace levels, states, Power and Combat Power by hand, one member or in bulk
*   Member States tools to fill in and correct the state each redemption needs
*   History of nickname, Furnace, Power and Combat Power changes over time
*   ID Channel for member self-add, or use the `/register` slash command
*   Per-alliance Channel Setup (ID, Activity Log, Redemption Log, Sync Log)

### 🔄 Player Sync

*   Keep member names, Furnace levels, states, Power and pictures up to date from a player-data API you connect with your own API key
*   Automatic sync on a schedule, or sync all alliances or one alliance on demand
*   Per-alliance Sync Log channel with live progress and the changes each run found
*   New members, the state scan, gift code transfer checks and `/w` use the API once it's set up

### 🎁 Gift Codes

*   **Manual Gift Code Management:** Add, view, and delete gift codes
*   **Automatic Redemption:** Set up automatic gift code usage for alliances
*   **Gift Code Channel Monitoring:** Monitor Discord channels for new gift codes
*   **Bulk Redemption:** Redeem codes for entire alliances at once
*   **Code Validation:** Automatic validation and cleanup of expired codes

### 🔔 Notifications

*   Event reminders for Bear Trap, Crazy Joe, Castle Battle, SvS, Mercenary Prestige, and more
*   Guided **Setup Wizard** for first-time configuration of all regular alliance events
*   Multiple notification times per event (default 10m/5m/at-time, or custom)
*   Separate reminders per event phase, such as each SvS phase or Canyon Clash legion
*   Event Rotation to match an event's dates to your own server's cycle
*   Live-updating Schedule Boards listing upcoming events per channel

### 📋 Attendance

*   Track event attendance per alliance, from screenshots or by hand
*   Edit a saved session later, including battle stats and per-stat MVPs
*   No-Shows view ranking repeat absentees, with excused absences discounted
*   Per-event and per-player reports with charts
*   Export to CSV, TSV, or HTML

### 🐻 Bear Tracking

*   Upload Bear Hunt screenshots — OCR parses damage rankings automatically
*   Up to four trap slots, plus an optional linked farm alliance that rolls up into the main one
*   Per-trap damage history tracking per-trap and per-player
*   Damage trend charts over time

### 🏛️ Minister Scheduling

*   Manage Construction, Research, and Training day appointments
*   View current reservations and reserve your slot
*   Archive past SvS prep weeks for reference

### 🎨 Themes

*   Customize icons, colors, and dividers across the bot
*   Global default theme with per-server theme overrides
*   Browse and apply themes from the bundled gallery

### 🔧 Permissions & Settings

*   Tiered admin system: Global, Server, and Alliance admins
*   Grant any tier to a Discord role, so every member holding it inherits that access
*   Configure alliance control messages and logging

### 🛠️ Maintenance

*   **Backup System:** Encrypted database backups with personal encryption keys, and a one-time import from the JS bot
*   **Bot Health:** Dashboard for API status, DB / disk / log monitoring
*   **Support Tools:** Bundle recent logs + system info into a ZIP for bug reports
*   **About / Updates:** Project links and one-click update checker

🔄 Auto-Update System
---------------------

The bot includes an automatic update system:

*   Checks for updates on startup
*   Downloads and installs updates from GitHub
*   Automatically backs up your database before updates
*   Prompts for confirmation before applying updates

To run with automatic updates (for non-interactive environments):

    python main.py --autoupdate
