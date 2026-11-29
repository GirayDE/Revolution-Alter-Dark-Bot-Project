# AlterDarkBot (ADB)e — Update Notes

Welcome to the latest **AlterDarkBot (ADB)** update! This release focuses on making everyday farming, bossing, script management, and multi-language support smoother, cleaner, and easier to use across all devices.

---

## What's New in This Update

### 1. Bot Manager
- **GitHub Bot List Sync**: You can now connect your **Bot List (`BOT BAWAAN`)** directly to a GitHub repository, folder, or raw `.adb`/`.gbot` link. Paste your GitHub link, click **Sync**, and your bot scripts and subfolders will load right inside Bot Manager. Your link is saved automatically so it stays synced whenever you refresh or reopen the app.
- **Drop List Auto-Pickup & Filter**: Any item added to your **Drop List** is automatically picked up during farming. On the **Item** tab, a new **Decline Except Drop List** checkbox lets you automatically decline every drop except the items you registered in your Drop List.
- **Smarter Kill & Drop Farming**: When running a `Kill` command, the bot now moves straight to the next command if no target monster is in the area. If the monster is present and you are farming a drop with a target quantity, it keeps fighting and collecting drops until the required amount is reached.
- **Skill Rotation & Class Auto-Sync**: Changing a skill slot in the Skill Rotation editor now updates the skill name immediately, and switching your class in-game automatically updates the skill names in your list to match your current class.
- **Batch Quest Turn-In**: Turning in quests now supports batch completion when you have enough items for multiple turn-ins at once.
- **Client Tab — Bypass Map Level / Locked**: Added a checkbox on the **Client** tab to bypass client-side map level and locked-zone restrictions.
- **Bot Explorer & Mode Custom Polish**: Fixed the white-box bug when searching in Bot Explorer, improved its layout and button spacing, and refined **Mode Custom** (`TARGET & ULTRA BOSS` and `AURA / DEBUFF & INOVASI`) for cleaner alignment and more reliable Ultra Boss warning, aura, and evade handling.

---

### 2. Maid Remake
- **Multi-Profile Configs (Save & Load)**: Added a config profile dropdown with **`+`** and **`-`** buttons so you can save, name, switch, and delete multiple Maid Remake setups that remain saved after restarting the app.
- **Custom Skill Presets**: Added **`+`** and **`-`** buttons next to **Skill Preset** so you can save your own named class skill rotations and remove custom presets anytime.
- **Locked Zone Handler & Bypass Map Level**: Converted **Locked Zone Handler** into a clean checkbox and added **Bypass Map Level** in **Options**.
- **Improved Attack Priority**: Maid Remake now prioritizes monsters listed in **Attack Priority**, targets other monsters only when priority targets are gone, and immediately switches back as soon as a priority target respawns.
- **Improved Special Anims & Skill Action**: **Special Anims** now reacts to both boss warning messages and active buffs/debuffs/auras, and automatically retries casting your **skill action** slot if it was briefly blocked by Global Cooldown.

---

### 3. Cell Grabber
- **Direct Tercessuinotlim Fast Travel**: Fast Map Travel shortcuts to `tercessuinotlim` (Oblivion, Twins, Taro, Swindle, Nulgath, Polish, Carnage, Lae) now teleport directly to `tercessuinotlim` without stopping at `citadel` first.

---

### 4. Option Menu & Multi-Language Support
- **Added Tagalog (Philippine)**: **Tagalog** is now available in the Option Menu language selector alongside English, Indonesian, Japanese, Malay, Russian, Portuguese, Arabic, Chinese, Thai, Vietnamese, Hindi, and Latin.
- **Full UI & Notification Translation**: Switching languages in the Option Menu now updates the **Main Menu**, **Option Menu**, **Bot Manager** (tabs, empty lists, Script Preview, Bot Explorer, and Mode Custom), **Quest Tracker**, **Grab Quest**, **Update Info** window, and in-app notifications/status messages.
- **Cleaner Layout & English Splash Screen**: Removed the `Resurrect (0s)` button from the Option Menu for a more balanced bottom row, and updated the startup loading screen to clean English.
