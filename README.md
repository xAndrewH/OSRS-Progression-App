# OSRS Planner

A free planner for Old School RuneScape accounts. Type your RuneScape name and it shows your gear and DPS for every boss, slayer, collection log, quests, diaries, money makers, upgrades, dailies and more.

**Open it:** https://xandrewh.github.io/OSRS-Progression-App/

## Getting started

1. In RuneLite, open the Plugin Hub and install **Character Export** and **RuneProfile** (both free). Log in and open your bank once.
2. Open the planner, press **Choose export folder** and pick `%USERPROFILE%\.runelite\character-exporter` (on a Mac, `~/.runelite/character-exporter`). That loads every account you play: bank, gear, inventory, stats, quests, diaries and combat achievements. RuneProfile adds your whole collection log with item counts by itself, and kill counts come from the official hiscores through Wise Old Man.
3. After that, press **Sync** whenever you want the latest. It reads the folder again and checks RuneProfile, and shows when RuneLite was last active.

**On your phone:** type your RuneScape name for everything RuneProfile has, and press **Send to phone** next to your account on your computer for your bank, gear and inventory.

Nothing is uploaded anywhere: the planner reads your files right in your browser, and only your name is sent to RuneProfile and Wise Old Man to look up your public profile. To use it like an app, choose **Install** in Chrome or Edge's address bar or menu.

## Updates

When a new version is published, the planner shows **"A new version of the planner is ready — Update now"**. Click it and the new version loads straight away, keeping your accounts and settings.

## Credits

- Item, drop, quest, diary, collection log, money-making and update data, item icons and GE prices: the [Old School RuneScape Wiki](https://oldschool.runescape.wiki/), under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/). Prices from the wiki's [Real-time Prices](https://prices.runescape.wiki/).
- DPS calculations: the [OSRS Wiki DPS Calculator](https://tools.runescape.wiki/osrs-dps/) by Weird Gloop, GPL-3.0 ([source](https://github.com/weirdgloop/osrs-dps-calc)). Bundled here as `osrs-calc.js`.
- Efficient hours, rates and gains: [Wise Old Man](https://wiseoldman.net/).
- Account data: [RuneProfile](https://runeprofile.com/) (public API) and the [Character Export](https://runelite.net/plugin-hub/show/character-export) RuneLite plugin by DZWNK. Kill counts from the official hiscores through [Wise Old Man](https://wiseoldman.net/).
- Fonts: RuneScape fonts by WolfieMario and Bucket, made with FontStruct (CC BY-NC-SA and CC BY-SA).

This planner is free software under the GNU General Public License v3.0 (see `LICENSE`).

Not affiliated with or endorsed by Jagex Ltd. Old School RuneScape and RuneScape are trademarks of Jagex Ltd. Game data is shown for non-commercial, informational use.
