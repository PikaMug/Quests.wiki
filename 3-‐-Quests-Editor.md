Let's make a quest! By default, the Quests Editor is available only to server ops. However, with the [correct permissions](https://github.com/FlyingPikachu/Quests/wiki/1-%E2%80%90-Commands-&-Permissions) in place, it's as simple as running **/quests editor** in-game (it is not currently accessible from the console). You will be greeted with the following:

![QuestsEditor](https://i.imgur.com/5fLdQpa.png)

Enter '1' in chat so the plugin may prompt you to enter a name for your quest. This can be any alphanumeric sequence, which means letters and numbers are OK, but no special characters or symbols! Don't worry, you can change it later if you're unsure.

![NameQuest](https://i.imgur.com/GkVeTPZ.png)

After you've chosen a valid name, this screen will appear:

![CreateQuest](https://i.imgur.com/HeG9w9K.png)

<details>
 <summary>Click here to see the breakdown.</summary>

| # | - | Choice | Description |
|---|---|--------|-------------|
| 1 | - | Set name | Change the name of your quest |
| 2 | - | Set ask message | Shown to player when accepting quest |
| 3 | - | Set finish message | Shown to player after completing quest |
| 4 | - | Set NPC start | Must speak to this Citizens NPC to start quest |
| 5 | - | Set Block start | Must step on this block to start quest |
| 6 | - | Set Region | Must enter this WorldGuard region to start quest |
| 7 | - | Set initial Action | Quests action to run at start of quest |
| 8 | - | S
| 8 | - | Set GUI Item display | Use NPC GUI to start quest instead of chat |
| 8 | - | Set GUI Item display | Use NPC GUI to start quest instead of chat |et GUI Item display | Use NPC GUI to start quest instead of chat |
</details>

That's a lot of choices! For now, let's address those in RED. These are required for each and every quest you make. Enter '2' and then input the first thing you'd like the player to hear for your quest. Once you're done, enter '3' to input the final message to come from your quest.

**Pro-tip:** If you have [Citizens 2](https://www.spigotmc.org/resources/citizens.13811/) installed for NPCs, you may enter '4' to select an NPC that you'd like to hand out the quest.

Great job! Now, if you go to save your quest, you'll get the following error:

![NoStages](https://i.imgur.com/MAfvZnH.png)

This is because all quests must contain at least one stage. So, let's create one! Enter '11' to begin.

![AddStage](https://i.imgur.com/IDiDfRJ.png)

This screen will show all stages for your quest. Enter '1' to proceed.

![StageEditor](https://i.imgur.com/aUeb4JQ.png)

Behold the magic of Quests! There are so many different objectives to choose from that the possibilities seem endless! Let's try a basic quest to break some blocks. Enter '1' to continue to the Blocks menu, then '1' again to select Break blocks.

**Pro-tip:** Custom objectives come from special add-ons which often link with other plugins, found [here](https://github.com/PikaMug/Quests/wiki/Casual-%E2%80%90-Modules). To use one, it must be installed in your /Quests/modules folder at startup.

![BreakBlock](https://i.imgur.com/92gvGDI.png)

Here, you can enter whichever block you would like the player to break. Dirt makes for an easy challenge, so let's have the player break five of them. If you're using a Minecraft version _older_ than 1.13, you can also set durability to use block variants (for example, a value of '3' would equate to Podzol rather than Dirt).

**Pro-tip:** Players may break blocks without affecting the quest by using a pickaxe with the Silk Touch enchantment. This feature cannot be disabled.

Enter all the appropriate prompt numbers for 'Done' until you're back at the ask/finish message screen. You're nearly finished! Enter '13' and then '1' to save your quest! You should be greeted with this message:

![Save](https://i.imgur.com/KSscR2X.png)

Great work! You've completed making a quest. To give it a try either run **/questadmin reload** or restart the server (do _not_ use /reload) and then **/quests take [yourQuestName]**. Once you make a few more, you should share your most interesting quest lines on [our Discord](https://discordapp.com/invite/d56CQ6e). Have fun!