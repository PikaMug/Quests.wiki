Should you wish to change the plugin's language, Quests has many localization files which are located at /plugins/Quests/lang/**ISO**/strings.yml by default, where "**ISO**" represents your preferred [language code](https://support.crowdin.com/api/language-codes/). Translations are provided [via Crowdin](https://crowdin.com/project/translate-quests), a platform where anyone can contribute, with English(en-US) being the source language.

You may select the language of choice for your server by changing the [language code](https://support.crowdin.com/api/language-codes/) value of `language` in [config.yml](https://github.com/FlyingPikachu/Quests/wiki/2-%E2%80%90-Configuration). If a particular string/sentence has not been localized, it will default to English. To avoid this, you may edit the strings.yml file directly or [contribute a translation on Crowdin](https://crowdin.com/project/translate-quests).

### Viewing

Opening a strings.yml file that contains non-English characters on an English computer may not display those characters correctly. In the case of Windows, this is because Windows in English uses the ANSI character set, while the preferred format is UTF-8. Unfortunately, Windows makes this difficult to change, so we recommend an editing program that supports UTF-8. [Notepad++](https://notepad-plus-plus.org/) is a popular choice.

Pro-tip: If you find that certain files are gone, or the entire /lang folder is missing, make sure your folder permissions are not restricting the plugin. If you're on Windows, right-click on your /plugins folder, select Properties, and go to the Security tab. Click "Advanced" and then, in the Permissions tab, select "Change Permissions". Choose "Add" and in the Select User or Group window, type "everyone" in the text box. Click "Check Names" and then choose "OK". Continue clicking "OK" until all windows are closed.

### Updates

New language strings will sometimes be added to a separate file in the same folder as your chosen language file whenever you update Quests. This file will be named similarly to your current file, but with "_new" appended at the end of the name (for example, "en-US/strings_new.yml" or "fr-FR/strings_new.yml"). Simply copy the strings from this new file into your current one.

If you haven't edited the default language file, you could also simply delete the file and allow Quests to create a new one with the updated strings next time the server is started.

### Editing

Here are some tips to follow when editing a language file:

* Keep the double quotation marks on the ends of each translation string
* Do not use double quotation marks in any of your translation strings or you will likely break them. You can use single quotes however.
* Do not change anything in < >'s. This is special data that later gets replaced by something else when the translation is accessed. You are welcome to move it around, but it cannot be translated. For example, "`<player>` has forcibly started the Quest `<quest>`." could be modified to something like, "The Quest `<quest>` has been given to player `<player>`" but translating the `<player>` and `<quest>` tags to another language won't work.
* Feel free to use regular brackets and parentheses in your translations.
* All of the Quests command translations are prefixed with COMMAND_ and are in all caps. You can change the specific Quests commands like list, take and quit, but you cannot change the /quests, /quest and /questadmin commands to anything else. Make sure to change the help displays for each of them if you change them.
* Strings that start lowercase are meant to be that way for formatting purposes. You can change it to uppercase if you want but it won't look pretty afterwards.

If you are ever unsure about whether or not your edits are correct, or you receive errors on startup, try using an online YAML parser to check your language file. One such parser can be found [here](http://yaml-online-parser.appspot.com/).

### Formatting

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

#### PlaceholderAPI

Starting with Quests 3.2.4, [PlaceholderAPI](https://www.spigotmc.org/wiki/placeholderapi/) tokens (called "[placeholders](https://www.spigotmc.org/wiki/placeholderapi-placeholders/)") can be used in strings which your players typically encounter. Admin strings, like those for the Quests and Event editors will not accept placeholders. The following is an example of how to customize a string with a player's name.

`journalPutAway: "You put away your Quest Journal."` --> `journalPutAway: "You put away %player_name%'s Quest Journal."`

Be advised that the "journalTitle" string will not accept placeholders, as allowing tokens there would break the book's metadata. If you're skeptical as to whether a string will accept a placeholder, best practice is to just try it!

### Troubleshooting

#### Some menu options aren't working!

Certain menu options may be difficult to use as a result of crowdsourced localization. Setting the value of `ask-confirmation` to `false` in [config.yml](https://github.com/FlyingPikachu/Quests/wiki/Configuration) may help minimize these issues.

#### There are no language files or folders!

Chances are Quests does not have permissions to generate the files. You may try running your server as an Administrator, or granting comprehensive folder permissions.

If you're on Windows, right-click on your /plugins folder, select Properties, and go to the Security tab. Click "Advanced" and then, in the Permissions tab, select "Change Permissions". Choose "Add" and in the Select User or Group window, type "everyone" in the text box. Click "Check Names" and then choose "OK". Continue clicking "OK" until all windows are closed.

Now, backup your Quests folder and delete the original (you can copy over any data from the backup later). Try running the server, allowing Quests to generate new files, and see if the issue is resolved.