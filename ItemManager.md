# Item manager

## Create an item

|Method|returns|
|:--|:--|
|CreateItem(`string` name, `int` level, `int` value, `ItemRarity` rarity, `string` itemPrefabName)|`Item`|
|CreateWeapon(`string` name, `int` level, `int` value, `ItemRarity` rarity, `string` itemPrefabName, `float` damage, `Enchantment` enchantment)|`Weapon`|
|CreateArmor(`string` name, `int` level, `int` value, `ItemRarity` rarity, `string` itemPrefabName, `float` defence, `Enchantment` enchantment)|`Armor`|


## Methods

* GetRarityColor(`ItemRarity` itemRarity) - returns `Color`
* GetRarityBox(`ItemRarity` itemRarity) - returns `GameObject`