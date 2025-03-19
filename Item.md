# `Item`
`Item` is mostly just a wrapper for `ItemStack` and `ItemMeta` allowing easier editing of Items.

Package: `carslo.mods.custom_content_api.ItemSystem`

Properties:
- `itemStack`: The Item.
  - type: `org.bukkit.inventory.ItemStack`
  - public get, private set
- `itemMeta`
  - type: `org.bukkit.inventory.meta.ItemMeta`
  - public get, protected set
    - get: Returns the `ItemMeta` of `Item.itemStack`
- `persistentDataContainer`
  - type: `org.bukkit.persistence.PersistentDataContainer`
  - public get
    - get: Returns the `PersistentDataContainer` of `Item.itemStack.ItemMeta`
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

Methods:
- Item(`ItemStack`): Creates an Item via an ItemStack
  - parameters:
    - ItemStack (`org.bukkit.inventory.ItemStack`) The ItemStack to use.
- Item(`Material`): Creates an Item via a Material
  - parameters:
    - Material (`org.bukkit.Material`) The Material to use.