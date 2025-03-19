# `Item`
`Item` is mostly just a wrapper for `ItemStack` and `ItemMeta` allowing easier editing of Items.

# Package
`carslo.mods.custom_content_api.ItemSystem`

# Properties

## `itemStack`
The Item use for editing.\
Type: [org.bukkit.inventory.ItemStack](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemStack.html)\
Getter: public\
Setter: private

## `itemMeta`
The `ItemMeta` of `Item.itemStack`\
Type: [org.bukkit.inventory.meta.ItemMeta](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/meta/ItemMeta.html)\
Getter: public, returns the `ItemMeta` of `Item.itemStack`\
Setter: protected, Sets the `ItemMeta` of `Item.itemStack`

## `persistentDataContainer`
The `PersistentDataContainer` of [Item.itemStack](#itemStack)\
Type: [org.bukkit.persistence.PersistentDataContainer](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/persistence/PersistentDataContainer.html)\
Getter: public, Returns the `PersistentDataContainer` of `Item.itemStack.itemMeta`

## `type`
TEXT\
Type: [TYPE](LINK)\

## `displayName`

## `lore`


- `type`
  - type: `org.bukkit.Material`
  - public get, public set
    - get: Returns the `Material` of `Item.itemStack`
    - set: Change the `Material` of `Item.itemStack`
- `displayName`
  - type: `String`
  - public get, public set
    - get: Returns the `DisplayName` of `Item.itemStack.ItemMeta`
    - set: Change the `DisplayName` of `Item.itemStack.ItemMeta`
- `lore`
  - type: `List<String>`
  - public get, public set
    - get: Returns the `Lore` of `Item.itemStack.ItemMeta`
    - set: Change the `Lore` of `Item.itemStack.ItemMeta`

# Methods:
- Item(`ItemStack`): Creates an Item via an ItemStack
  - parameters:
    - ItemStack (`org.bukkit.inventory.ItemStack`) The ItemStack to use.
- Item(`Material`): Creates an Item via a Material
  - parameters:
    - Material (`org.bukkit.Material`) The Material to use.