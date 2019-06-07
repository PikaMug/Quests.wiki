## Updating from 2.0.0

If you are updating from Quests 2.0.0 ALPHA, you will need to adjust some files manually.

First, item data in quests.yml is now handled with Material names instead of Item IDs. Please regenerate your quest configuration file or manually update it using Material names from [this link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) (ex. replace "id-264" with "name-diamond"). If you have items with displaynames, you will need to update them as well (ex. "name-Fancy Dirt" becomes "displayname-Fancy Dirt").

Second, all delays and durations will now only accept seconds as a unit of time (starting in 2.3.4). Quests that do not have delays/durations are unaffected. However, any that do will need to be updated to use seconds instead of milliseconds. 

Third, if any of your player files located in the Quests/data/ folder are named after usernames (and not UUIDs), you'll want to run any version of Quests up to Quests 3.3.0 that has the built-in file name converter. Simply set `convert-data-on-startup: true` in your config.yml and run the server, or run /questadmin convert in-game. Alternatively, you can manually rename each file with each player's UUID (which can be determined [here](https://mcuuid.net/)).

Finally, you may also wish to update Quests/lang/en.yml with the new phrases which will generate in en_new.yml (or just delete en.yml), and your player blacklist with UUIDs in config.yml. In the most recent builds of Quests, the player blacklist is removed entirely.

## Updating to Quests 2.2.2

New language strings will now sometimes be added to a new file in the same folder as your language file when you update Quests. This file will be named similarly to your current file, but with "_new" appended at the end of the name (for example, "en_new.yml" or "fr_new.yml"). Simply copy the strings from this new file into your current one.

**Pro-tip:** For more information on editing your language file, [view the guide](https://github.com/FlyingPikachu/Quests/wiki/Casual-%E2%80%90-Translations).

## Updating to Quests 2.3.4

All delays and durations will now only accept seconds as a unit of time. Quests that do not have delays/durations are unaffected. However, any that do will need to be manually updated to use seconds instead of milliseconds. 

## Updating to Quests 3.2.4

Updating requires that you regenerate your preferred language file in _/lang/****/strings.yml_ after backing up your old one. Failing to do so will, at the very least, break the Quests Editor for that locale.

## Updating to Quests 3.7.1

The "allow-quitting" config setting has been replaced with a per-quest option available under "Edit Options" in the Quests Editor. The plugin will continue to use the config.yml setting as default until you specify the per-quest option.