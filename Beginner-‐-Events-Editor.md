Similar to how all quests have stages, they can also optionally have events. An event is something that happens during a quest, but is typically cosmetic and doesn't inherently progress the quest. For example, causing a player to lose hunger or get struck by lightning are considered events.

To make an event, run **/quests events** in-game (it is not currently accessible from the console). You will be greeted with the following:

![EventsEditor](https://i.imgur.com/ik0Cpm0.png)

Enter '1' in chat so the plugin may prompt you to enter a name for your event. This can be any alphanumeric sequence, which means letters and numbers are OK, but no special characters or symbols! Don't worry, you can change it later if you're unsure.

![NameEvent](https://i.imgur.com/GgJ0BDB.png)

After you've chosen a valid name, this screen will appear:

![CreateEvent](https://i.imgur.com/VIqYMtk.png)

That's a lot of options! So many, in fact, you'll have to scroll up/down to see them all. For now, enter '9' to setup an event which will force thunder across a world for a while.

![ThunderPrompt](https://i.imgur.com/14ScCYG.png)

Input '1' to select one of your Minecraft server's worlds by name. They will be listed for your convenience, but you can only select one! You may create a second event later if you wish to deal out thunder across multiple worlds.

Once that's done, enter '2' to set a duration of time in seconds. This is how long your thunder event will last for. As an example, type in 180 for the event to last 3 minutes.

Enter all the appropriate prompt numbers for 'Done' until you've saved your event! You should be greeted with this message:

![Save](https://i.imgur.com/RJb5Bab.png)

Nice job! Unlike the [Quests Editor](https://github.com/PikaMug/Quests/wiki/3-%E2%80%90-Quests-Editor), there is no need to reload the plugin. Exit the Event Editor and consider linking your event to a quest in order to use it. To run your event the moment a player takes your quest, see option 7 in the Quests Editor:

![CreateQuest](https://i.imgur.com/kraWByt.png)

Alternatively, go to the 'Edit Stages' menu and select option 9 to run the event before, during, or after an objective:

![StageEvents](https://i.imgur.com/HbTmIFE.png)

Chat and command events are run when the player enters a specific keyword or command in-game, respectively.