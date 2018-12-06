The 3 main commands are **/quests**, **/quest**, and **/questadmin**. The first two are enabled for all users by default, while the last one is reserved for server ops. To change this behavior, such as giving **/questadmin** to your administrators, you must set up [permissions](https://bukkit.gamepedia.com/Understanding_Permissions).

Below is a chart which describes each command and their associated permission. Note that the subcommands can change if you [select another plugin language](https://github.com/FlyingPikachu/Quests/wiki/Translations), but the permissions will remain the same.

| Command | Permission | Description |
|--------------|-------------|-------------|
| /quest | quests.quest | View current quest objectives |
| /quest [quest] | quests.questinfo | View information about a quest |
| /quests | quests.quests | Display plugin help |
| /quests list | quests.list | List all quests |
| /quests take [quest] | quests.take | Accept a quest via command |
| /quests quit [quest] | quests.quit | Quit current quest |
| /quests stats | quests.stats | View quest statistics |
| /quests top | quests.top | View plugin leaderboards |
| /quests info | quests.info | View plugin information |
| /quests journal | quests.journal | Toggle the Quest Journal |

If you start your server and discover that no-one can use Quests commands, try granting the _quests.*_ permission to all users.

Administrator commands, which should only be granted to those you trust not to misuse them, are outlined below.

| Command | Permission | Description |
|--------------|-------------|-------------|
| /questadmin | quests.admin | Display administrator help |
| /questadmin stats [player] | quests.admin.stats | View quest statistics of a player |
| /questadmin give [player] [quest] | quests.admin.give | Force a player to take a quest |
| /questadmin quit [player] [quest] | quests.admin.quit | Force a player to quit a quest |
| /questadmin points [player] | quests.admin.points | Set a player's Quest Points |
| /questadmin takepoints [player] | quests.admin.takepoints | Take away a player's Quest Points |
| /questadmin givepoints | quests.admin.givepoints | Add to a player's Quest Points |
| /questadmin pointsall | quests.admin.pointsall | View plugin leaderboards |
| /questadmin finish | quests.admin,finish | View plugin information |
| /questadmin nextstage | quests.admin.nextstage | Toggle the Quest Journal |
| /questadmin reset | quests.admin.reset | Toggle the Quest Journal |
| /questadmin remove | quests.admin.remove | Toggle the Quest Journal |
| /questadmin togglegui | quests.admin.togglegui | Toggle the Quest Journal |
| /questadmin reload | quests.admin.reload | Toggle the Quest Journal |
| N/A | quests.admin.drop | Toggle the Quest Journal |
| N/A | quests.editor.editor | Toggle the Quest Journal |
| N/A | quests.editor.editor | Toggle the Quest Journal |
| N/A | quests.editor.editor | Toggle the Quest Journal |
| N/A | quests.editor.editor | Toggle the Quest Journal |
| N/A | quests.editor.editor | Toggle the Quest Journal |
| N/A | quests.editor.editor | Toggle the Quest Journal |
| N/A | quests.editor.editor | Toggle the Quest Journal |


Note that _quests.admin.*_ and _quests.editor.*_ can be used to encompass all admin and editor permissions, respectively!

For an advanced look at Quests commands and permissions, [visit the plugin.yml file.](https://github.com/FlyingPikachu/Quests/blob/master/src/main/resources/plugin.yml)