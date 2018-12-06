### Updating from 2.0.0

If you are updating from Quests 2.0.0 ALPHA, you will need to adjust some files manually.

First, item data in quests.yml is now handled with Material names instead of Item IDs. Please regenerate your quest configuration file or manually update it using Material names from [this link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) (ex. replace "id-264" with "name-diamond"). If you have items with displaynames, you will need to update them as well (ex. "name-Fancy Dirt" becomes "displayname-Fancy Dirt").

Second, all delays and durations will now only accept seconds as a unit of time (starting in 2.3.4). Quests that do not have delays/durations are unaffected. However, any that do will need to be updated to use seconds instead of milliseconds. 

Third, if any of your player files located in the Quests/data/ folder are named after usernames (and not UUIDs), you'll want to run any version of Quests up to Quests 3.3.0 that has the built-in file name converter. Simply set `convert-data-on-startup: true` in your config.yml and run the server, or run /questadmin convert in-game. Alternatively, you can manually rename each file with each player's UUID (which can be determined [here](https://mcuuid.net/)).

Finally, you may also wish to update Quests/lang/en.yml with the new phrases which will generate in en_new.yml (or just delete en.yml), and your player blacklist with UUIDs in config.yml. In the most recent builds of Quests, the player blacklist is removed entirely.

### Translations prior to 3.2.0

Quests has a language file which is located at /plugins/Quests/lang/en.yml by default. This YAML document can be edited at your discretion, whether it remain English-language or translated to something of your choice. However, it is recommended that you copy/paste a new file if you plan on editing the entire file. You can then rename the file (e.g. from "en.yml" to "fr.yml") and change the 'language' setting in config.yml to the name of your new language file.

#### Updates

As of Quests 2.2.2, new language strings will sometimes be added to a new file in the same folder as your language file when you update Quests. This file will be named similarly to your current file, but with "_new" appended at the end of the name (for example, "en_new.yml" or "fr_new.yml"). Simply copy the strings from this new file into your current one.

If you are using the default "en.yml" language file, you may also simply delete the file and allow Quests to create a new one with the updated strings next time the server is started.

#### Guidelines

Here are some tips to follow when editing the language file:

* Keep the double quotation marks on the ends of each translation
* Do not use double quotation marks in any of your translations or you will likely break them. You can use single quotes however.
* Do not change anything in < >'s. This is special data that later gets replaced by something else when the translation is accessed. You are welcome to move it around, but it cannot be translated. For example, "`<player>` has forcibly started the Quest `<quest>`." could be modified to something like, "The Quest `<quest>` has been given to player `<player>`" but translating the `<player>` and `<quest>` tags to another language won't work.
* Feel free to use regular brackets and parentheses in your translations.
* All of the Quests command translations are prefixed with COMMAND_ and are in all caps. You can change the specific Quests commands like list, take and quit, but you cannot change the /quests, /quest and /questadmin commands to anything else. Make sure to change the help displays for each of them if you change them.
* If you change the 'cmdCancel', 'cmdClear' etc. translations, make sure to change the translations that have things like "or enter 'cancel' to return" to match your new cancel command.
* Things that are lowercase are meant to be that way for formatting purposes. You can change it to uppercase if you want but it won't look pretty afterwards.

#### Formatting

You may put any of the following formatting tokens into your language files.

* %br% - Line break
* %tab% - Tab character
* %rtr% - Return carriage character
* %bold% - Bold chat color
* %italic% - Italic chat color
* %underline% - Underline chat color
* %strikethrough% - Strike-through chat color
* %magic% - Magic (end text) chat color
* %reset% - Reset formatting
* %white% - White chat color
* %black% - Black chat color
* %aqua% - Aqua chat color
* %darkaqua% - Dark aqua chat color
* %blue% - Blue chat color
* %darkblue% - Dark blue chat color
* %gold% - Gold chat color
* %gray% - Gray chat color
* %darkgray% - Dark gray chat color
* %pink% - Pink (light purple) chat color
* %purple% - Purple (dark purple) chat color
* %green% - Green chat color
* %darkgreen% - Dark green chat color
* %red% - Red chat color
* %darkred% - Dark red chat color
* %yellow% - Yellow chat color

#### Parsing

If you are ever unsure about whether or not your edits are correct, or you receive errors on startup, try using an online YAML parser to check your language file. One such parser can be found [here](http://yaml-online-parser.appspot.com/).