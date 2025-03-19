ActionItems is an abstract class which allows adding functionality to Items

# Package
carslo.mods.custom_content_api.ItemSystem

# Properties

## item
The Item used for the ActionItem.\
Type: [CustomItem](https://github.com/Cardlo45/Custom-Conten-API/wiki/CutomItem)\
Getter: public
Setter: private

# Methods

## Constructors

### CustomItem()
This Constructor only registers the ActionItem in [CustomContentAPI.itemList](https://github.com/Cardlo45/Custom-Conten-API/wiki/CustomContentAPI#itemList)

## giveItem(Player player)
Give this item to the Player.\
player: [org.bukkit.entity.Player](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Player.html)

## updateItem(Player player)
Update this item in the inventory of the Player.\
player: [org.bukkit.entity.Player](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Player.html)

## CanLeftClick(PlayerInteractEvent e)
Can the Player use the LeftClick Functionality of the Item.\
abstract\
e: [org.bukkit.event.player.PlayerInteractEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerInteractEvent.html)\
return: [boolean](https://kotlinlang.org/docs/booleans.html)

## OnLeftClick(PlayerInteractEvent e)
The Action of the LeftClick.\
abstract\
e: [org.bukkit.event.player.PlayerInteractEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerInteractEvent.html)

## CanRightClick(PlayerInteractEvent e)
Can the Player use the RightClick Functionality of the Item.\
abstract\
e: [org.bukkit.event.player.PlayerInteractEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerInteractEvent.html)\
return: [boolean](https://kotlinlang.org/docs/booleans.html)

## OnLeftClick(PlayerInteractEvent e)
The Action of the LeftClick.\
abstract\
e: [org.bukkit.event.player.PlayerInteractEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerInteractEvent.html)

# Examples
## Java
<details>
<summary>Open</summary>

```java

import carslo.mods.custom_content_api.ItemSystem.ActionItem;
import carslo.mods.custom_content_api.ItemSystem.CustomItem;

import org.bukkit.event.player.PlayerInteractEvent;

import java.util.Arrays;

import org.bukkit.Material;
import org.bukkit.inventory.EquipmentSlot;

public class ExampleItem extends ActionItem {
    // initilizing the Item
    public ExampleItem() {
        item = new CustomItem(Material.WOODEN_SWORD);
        item.setCustomID("example_sword");
        item.setItemVersion(1);
        item.setDisplayName("Example Sword");
        item.setLore(Arrays.asList("Wields the power to change shape."));
    }

    @Override
    public boolean CanLeftClick(PlayerInteractEvent e) {
        // Returning fale since we do not implement a left click behavior.
        return false;
    }

    @Override
    public void OnLeftClick(PlayerInteractEvent e) {
        return;
    }

    @Override
    public boolean CanRightClick(PlayerInteractEvent e) {
        // There is no reason we shouldn't be able to
        return true;
    }

    @Override
    public void OnRightClick(PlayerInteractEvent e) {
        // Execute if in Main Hand
        // We dont need to test if we hold the item in our hand it's automatic
        if (e.getHand() != EquipmentSlot.HAND)
            return;
        e.setCancelled(true);
        CustomItem cItem = new CustomItem(e.getItem());
        switch (cItem.getType()) {
            case Material.WOODEN_SWORD:
                cItem.setType(Material.STONE_SWORD);
                break;
            case Material.STONE_SWORD:
                cItem.setType(Material.IRON_SWORD);
                break;
            case Material.IRON_SWORD:
                cItem.setType(Material.GOLDEN_SWORD);
                break;
            case Material.GOLDEN_SWORD:
                cItem.setType(Material.DIAMOND_SWORD);
                break;
            case Material.DIAMOND_SWORD:
                cItem.setType(Material.WOODEN_SWORD);
                break;
            default:
                break;
        }
        e.getPlayer().getInventory().setItem(EquipmentSlot.HAND, cItem.getItemStack());
    }
}
```
</details>

## Kotlin
<details>
<summary>Open</summary>

```kotlin
import carslo.mods.custom_content_api.ItemSystem.ActionItem;
import carslo.mods.custom_content_api.ItemSystem.CustomItem;
import org.bukkit.Material
import org.bukkit.event.player.PlayerInteractEvent
import org.bukkit.inventory.EquipmentSlot

public class ExampleItem : ActionItem {
	public constructor() {
		item = CustomItem(Material.WOODEN_SWORD)
		item.customID = "example_sword"
		item.itemVersion = 1
		item.displayName = "Example Sword"
		item.lore = listOf("Wields the power to change shape.")
	}

	public override fun CanLeftClick(e: PlayerInteractEvent): Boolean { 
		// Returning fale since we do not implement a left click behavior.
		return false
	}

	public override fun OnLeftClick(e: PlayerInteractEvent) { 
		return
	}

	public override fun CanRightClick(e: PlayerInteractEvent): Boolean { 
		// There is no reason we shouldn't be able to
		return true
	}

	public override fun OnRightClick(e: PlayerInteractEvent) { 
		if (e.hand != EquipmentSlot.HAND) return
		e.setCancelled(true)
		var cItem: CustomItem = CustomItem(e.item!!) // e.item will never be null in OnRightClick() or OnLeftClick()
		cItem.type = when (cItem.type) {
			Material.WOODEN_SWORD -> Material.STONE_SWORD
			Material.STONE_SWORD -> Material.IRON_SWORD
			Material.IRON_SWORD -> Material.GOLDEN_SWORD
			Material.GOLDEN_SWORD -> Material.DIAMOND_SWORD
			Material.DIAMOND_SWORD -> Material.WOODEN_SWORD
			else -> return
		}
		e.player.inventory.setItem(EquipmentSlot.HAND, cItem.itemStack)
	}
}
```
</details>