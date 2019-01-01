**Notice:** This information is intended for intermediate users. Read carefully!

For plugins which do not integrate directly with Quests, you will need a module. This is a jar file which acts as a middleman between Quests and the plugin which you desire integration with. The module must be placed in the _Quests/modules_ folder, while the target plugin goes in the _/plugins_ folder as usual.

Below is a list of every plugin for which a module is currently available, along with a description of how it links. Note that each module is entirely optional and can be removed at any time.

| Plugin | Module | Description |
|--------------|-------------|-------------|
| MythicMobs | [Link](https://www.spigotmc.org/resources/mythicmobs-%E2%9A%94-quests-add-on-%E2%9A%94.7261/) | Kill MythicMobs objective |
| CustomMobs | [Link](https://www.spigotmc.org/resources/custommobs-quests-module.56686/) | Kill CustomMobs objective for Quests 3.2.7 and _above_ |
| CustomMobs(Legacy) | [Link](https://www.spigotmc.org/resources/custommobs-quests.25679/) | Kill CustomMobs objective for Quests 3.2.6 and _below_ |
| Magic | [Link](http://jenkins.elmakers.com/job/MagicQuests/) | Link with various Magic spells and tasks |

**Pro-tip:** Modules are created by developers using the [Quests API](https://github.com/FlyingPikachu/Quests/wiki/Master-%E2%80%90-Quests-API), whereas [dependencies](https://github.com/FlyingPikachu/Quests/wiki/Beginner-%E2%80%90-Dependencies) do not require a module.