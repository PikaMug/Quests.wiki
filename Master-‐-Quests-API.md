**Alert:** This information is intended for developers. Learn how to use Java first!

The API for Quests is simple and lightweight. **For Quests 3.6.0 and above, just build against the plugin itself!** For older builds, you must first choose one of the libraries specific to the custom module you wish to create. There are 3 **legacy** libraries available for download:

* [Custom Requirements](https://www.dropbox.com/s/ilxsdchsznsj4iq/CustomRequirement.jar?dl=0) [3.5.9 and below]
* [Custom Rewards](https://www.dropbox.com/s/q7b0cuxqix7erzs/CustomReward.jar?dl=0) [3.5.9 and below]
* [Custom Objectives 3](https://www.dropbox.com/s/aeuugb9ajpfqv84/CustomObjective3.jar?dl=0) [Quests 3.2.7 to 3.5.9]
  * [Custom Objectives 2](https://www.dropbox.com/s/m08kwsoh1wu9hqs/CustomObjective2.jar?dl=0) [Quests 2.0.0 to 3.2.6]
  * [Custom Objectives](https://www.dropbox.com/s/kfpa11ogz8rsajw/CustomObjective.jar?dl=0) [Quests 1.9.0 and below]

After making your selection, follow the directions below for help creating your first module, which you should then place in your server's _Quests/modules_ folder once its finished and compiled.

### Requirements API

Building a Quests Requirement is very simple. To get started, create a Java class that extends the CustomRequirement class found in the Custom Requirement library. After that, check out this example of a Custom Requirement where the player must have a particular name in order to take the Quest:

```java
package xyz.janedoe;

import java.util.Map;
import org.bukkit.entity.Player;
import me.blackvein.quests.CustomRequirement;

public class NameRequirement extends CustomRequirement {
    // Construct the requirement
    public NameRequirement() {
	this.setName("Name Requirement");
	this.setAuthor("Jane Doe");
	this.addData("Name");
	this.addData("Case-Sensitive");
	this.addDescription("Name", "The player's name must contain this value in order to take the Quest.");
	this.addDescription("Case-Sensitive", "Should the name check be case-sensitive or not? (Enter \'true\' or \'false\'");
	}
    
    // Test whether a player has met the requirement
    @Override
    public boolean testRequirement(Player player, Map<String, Object> data) {
	String caseSensitive = (String) data.get("Case-Sensitive");
		
	// Check whether the name must be case-sensitive
	if (caseSensitive.equalsIgnoreCase("true")) {
	    // Mark the requirement as satisfied if name matches
	    return player.getName().contains((String)data.get("Name"));
	} else {
	    // Mark the requirement as satisfied if name matches, ignoring case
	    return player.getName().toLowerCase().contains(((String)data.get("Name")).toLowerCase());
	}
    }
}
```

In the constructor of your class, you may use any of the following methods:

* setName() - Sets the name of the Custom Requirement
* setAuthor() - Sets the author of the Custom Requirement
* addData() - Add a piece of data that the user must give input for when they add the Custom Requirement to their Quest.
* addDescription() - Add a description for a piece of data. Note: The first argument must match a valid data name that has been added.
Inside testRequirement() is where you perform your logic to determine whether the player passes the requirement, returning true if they do, and false if they do not. 

The data Map contains the data that the person who created the Quest gave to it. In this example, the data Map contains the two values for 'Name' and 'Case-Sensitive'. 

Note: Although the data Map values are Objects, they are in effect Strings and cannot be cast to anything else. You must perform manual type-conversion if you want to obtain integers, booleans and whatnot.

### Rewards API

Building a Quests Reward is very simple. To get started, create a Java class that extends the CustomReward class found in the Custom Reward library. After that, check out this example of a Custom Reward where a player gets a GUI Inventory that pops up containing iron, gold and diamonds:

```java
package xyz.janedoe;

import java.util.Map;

import org.bukkit.Bukkit;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.Inventory;
import org.bukkit.inventory.ItemStack;

import me.blackvein.quests.CustomReward;

public class LootReward extends CustomReward {
    // Construct the reward
    public LootReward() {
        this.setName("Loot Reward");
        this.setAuthor("Blackvein");
        this.setRewardName("Loot Chest");
        this.addData("Title");
        this.addData("NumIron");
        this.addData("NumGold");
        this.addData("NumDiamond");
        this.addDescription("Title", "Title of the loot inventory interface.");
        this.addDescription("NumIron", "Enter the number of iron ingots to give in the loot chest.");
        this.addDescription("NumGold", "Enter the number of gold ingots to give in the loot chest.");
        this.addDescription("NumDiamond", "Enter the number of diamonds to give in the loot chest.");
    }
    
    // Give loot reward to a player
    @Override
    public void giveReward(Player player, Map<String, Object> data) {
        String title = (String) data.get("Title");
        int numIron = 0;
        int numGold = 0;
        int numDiamond = 0;
        
        // Attempt to load user input as integers
        try {
            numIron = Integer.parseInt((String) data.get("NumIron"));
        } catch (NumberFormatException nfe) {
        	Bukkit.getLogger().severe("Loot Reward has invalid Iron number: " + numIron);
        }
        try {
            numGold = Integer.parseInt((String) data.get("NumGold"));
        } catch (NumberFormatException nfe) {
        	Bukkit.getLogger().severe("Loot Reward has invalid Gold number: " + numGold);
        }
        try {
            numDiamond = Integer.parseInt((String) data.get("NumDiamond"));
        } catch (NumberFormatException nfe) {
        	Bukkit.getLogger().severe("Loot Reward has invalid Diamond number: " + numDiamond);
        }
        
        // Create a temporary inventory to add items to
        Inventory inv = Bukkit.getServer().createInventory(player, 3, title);
        int slot = 0;

        if (numIron > 0) {
            // Add item to current slot in temporary inventory, then get next slot ready
            inv.setItem(slot, new ItemStack(Material.IRON_INGOT, numIron > 64 ? 64 : numIron));
            slot++;
        }
        if (numGold > 0) {
            // Add item to current slot in temporary inventory, then get next slot ready
            inv.setItem(slot, new ItemStack(Material.GOLD_INGOT, numGold > 64 ? 64 : numGold));
            slot++;
        }
        if (numDiamond > 0) {
            // Add item to current slot in temporary inventory
            inv.setItem(slot, new ItemStack(Material.DIAMOND, numDiamond > 64 ? 64 : numDiamond));
        }
        
        // Open temporary inventory for player to accept items
        player.openInventory(inv);
    }
}
```

In the constructor of your class, you may use any of the following methods:

* setName() - Sets the name of the Custom Reward
* setAuthor() - Sets the author of the Custom Reward
* setRewardName() - Sets the reward name (text that will appear when the player completes the Quest) of the Custom Reward.
* addData() - Add a piece of data that the user must give input for when they add the Custom Reward to their Quest.
* addDescription() - Add a description for a piece of data. Note: The first argument must match a valid data name that has been added.

Inside giveReward() is where you perform your logic to give the player whatever it is your Custom Reward gives. 
The data Map contains the data that the person who created the Quest gave to it. In this example, the data Map contains four values: One for the title of the GUI, and three for the amount of iron/gold/diamonds. 

Note: Although the data Map values are Objects, they are in effect Strings and cannot be cast to anything else. You must perform manual type-conversion if you want to obtain integers, booleans and whatnot.

### Objectives API

Building a Quests Objective is a bit more complicated than Requirements or Rewards. To get started, create a Java class that extends the CustomObjective class found in the Custom Objective library. If you want to catch one of Bukkit's Events, you'll need to implement the Listener class. After that, check out this example of a Custom Objective where a player must gain a certain amount of experience to advance:

```java
package xyz.janedoe;

import me.blackvein.quests.CustomObjective;
import me.blackvein.quests.Quest;
import me.blackvein.quests.Quests;
import org.bukkit.Bukkit;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerExpChangeEvent;

public class ExperienceObjective extends CustomObjective implements Listener {
    // Get the Quests plugin
    Quests qp = (Quests)Bukkit.getServer().getPluginManager().getPlugin("Quests");
	
    // Construct the objective
    public ExperienceObjective() {
        this.setName("Experience Objective");
        this.setAuthor("Jane Doe");
        this.setEnableCount(true);
        this.setShowCount(true);
        this.setCountPrompt("Enter the experience points that the player must acquire:");
        this.setDisplay("Acquire experience points: %count%");
    }

    // Catch the Bukkit event for a player gaining/losing exp
    @EventHandler
    public void onPlayerExpChange(PlayerExpChangeEvent evt){
    	// Make sure to evaluate for all of the player's current quests
    	for (Quest quest : qp.getQuester(evt.getPlayer().getUniqueId()).getCurrentQuests().keySet()) {
    	     // Check if the player gained exp, rather than lost
    	     if (evt.getAmount() > 0) {
    		// Add to the objective's progress, completing it if requirements were met
                incrementObjective(evt.getPlayer(), this, evt.getAmount(), quest);
            }
    	}
    }
}
```

In the constructor of your class, you may use any of the following methods:

* setName() - Sets the name of the Custom Objective
* setAuthor() - Sets the author of the Custom Objective
* setEnableCount() - Sets whether the Custom Objective 'counts' (the player needs to repeat a task multiple times)
* setShowCount() - Sets whether the player is shown their progress in achieving the Custom Objective (set this to false if you disable the count)
* setCountPrompt() - Sets the prompt for the user when they set the count for the objective. It should be something that tells the user what the count is. In the case above, it explains that the count is the number of experience that the player must acquire.
* setDisplay() - Sets the display for the objective (The text that is shown to the player in their objectives list). Note: Place %count% where you want the objective count to appear. You may also put %data%, where data is the name of a piece of data you have added. It will replace that with the value entered by the user.
* addData() - Add a piece of data that the user must give input for when they add the Custom Objective to their Quest.
* addDescription() - Add a description for a piece of data. Note: The first argument must match a valid data name that has been added.
Your class must implement Listener. Create EventHandlers for the events related to your objective. Quests will automatically register the class as a listener. Inside your EventHandlers, determine whether the player has completed part or all of the objective, and then use incrementObjective() to advance the player.
The first and the second argument of incrementObjective() should always be the player and 'this' respectively. The third argument is how much to increment the objective by. Note: If your objective does not have a count, still use the incrementObjective() method but just increment it by 1 to signal that the objective has been completed.


Here is another example of a Custom Objective using data. This objective requires the player to drop a certain number of a certain type of item:

```java
package xyz.janedoe;

import me.blackvein.quests.CustomObjective;
import me.blackvein.quests.Quest;
import me.blackvein.quests.Quests;

import org.bukkit.Bukkit;
import org.bukkit.entity.EntityType;
import org.bukkit.event.EventHandler;
import org.bukkit.event.player.PlayerDropItemEvent;
import org.bukkit.inventory.ItemStack;

public class DropItemObjective extends CustomObjective {
    // Get the Quests plugin
    Quests qp = (Quests)Bukkit.getServer().getPluginManager().getPlugin("Quests");

    // Construct the objective
	public DropItemObjective() {
        this.setName("Drop Item Objective");
        this.setAuthor("Jane Doe");
        this.setEnableCount(true);
        this.setShowCount(true);
        this.setCountPrompt("Enter the amount that the player must drop:");
        this.addDatum("Item Name"); // Legacy = addData()
        this.addDescription("Item Name", "Enter the name of the item that the player must drop");
        this.setDisplay("Drop %Item Name%: %count%");
    }

    // Catch the Bukkit event for a player dropping an item
    @EventHandler
    public void onPlayerDropItem(PlayerDropItemEvent evt){
    	// Make sure to evaluate for all of the player's current quests
    	for (Quest quest : qp.getQuester(evt.getPlayer().getUniqueId()).getCurrentQuests().keySet()) {
    	    Map<String, Object> map = getDataForPlayer(evt.getPlayer(), this, quest); // Legacy = getDatamap()
            ItemStack stack = evt.getItemDrop().getItemStack();
            String userInput = (String) map.get("Item Name");
            EntityType type = EntityType.fromName(userInput);
            // Return error if user-specified item name is invalid
            if (type == null) {
            	Bukkit.getLogger().severe("Drop Item Objective has invalid item name: " + userInput);
            	return;
            }
            // Check if the item the player dropped is the one user specified
            if (evt.getItemDrop().getItemStack().getType().equals(type)) {
    		// Add to the objective's progress, completing it if requirements were met
            	incrementObjective(evt.getPlayer(), this, stack.getAmount(), quest);
            }
    	}
    }
}
```

The `Map<String, Object>` contains the data that the person who created the Quest gave to it. In this example, the data map contains two values: One for the ID of the item that the player needs to drop, and one for the name.

Note: Although the data map values are of type Object, they are stored internally as type String and cannot be cast to anything else. You must perform manual type-conversion if you want to obtain integers, booleans, et al.

**Legacy page source** - http://web.archive.org/web/20140908183254/http://blackvein.net/api.html