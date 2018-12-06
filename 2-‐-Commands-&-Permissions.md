The 3 main commands are **/quests**, **/quest**, and **/questadmin**. To use them, you must set up [permissions](https://bukkit.gamepedia.com/Understanding_Permissions)n.

All of the following permissions are granted by default, so unless you would like to remove the command from users, you can skip to the next section:

| Permission | Description |
|--------------|-------------|
| quests.quest | View current quest objectives |
| quests.questinfo | View information about a quest |
| quests.quests | Display plugin help |
| quests.list | List all quests |
| quests.take | Accept a quest via command |
| quests.quit | Quit current quest |
| quests.stats | View quest statistics |

Rather than categorize all sub-commands, it is simpler to just [look at Quests's internal plugin.yml](https://github.com/FlyingPikachu/Quests/blob/master/src/main/resources/plugin.yml). This  is a file containing all commands and permissions, along with their descriptions and default values.

Note that _quests.admin.*_ and _quests.editor.*_ can be used to encompass all admin and editor permissions, respectively.

[Click here to look at the plugin.yml file!](https://github.com/FlyingPikachu/Quests/blob/master/src/main/resources/plugin.yml)