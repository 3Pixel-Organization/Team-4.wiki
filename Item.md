# Item
## Constructor
|Constructor|Description|
|:--|:--|
|Item()|don't use|
|Item(`string` name, `int` level, `int` value, `ItemRarity` rarity, `string` itemPrefabName)|Makes an item with all basic stats set|
|Item(`ItemData` itemData, `bool` loadModel)|Creats an item from ItemData|

Note: **Try using the [ItemManager](https://github.com/3Pixel-Organization/Team-4/wiki/ItemManager#create-an-item) instead of the item constructors for making items**

## Properties
|Type|Name|Description|
|:--|:--|:--|
|`string`|name|The name of the item|
|`int`|level|level of the item|
|`int`|value|value of an item|
|`ItemRarity`|rarity|rarity of an item|
|`string`|itemPrefabName|name of the prefab the item should use|
|`GameObject`|model|The model is auto set from the itemPrefab|
|`Sprite`|sprite|The sprite is auto set from the itemPrefab|

Created by @lolmanQ