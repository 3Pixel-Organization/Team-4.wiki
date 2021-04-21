# Work in progress

# Attack system. Basic understanding
The attack system is for attacking objects
# IDamageable
This interface contains the definition for the damage method
|Method|Description|Returns|
|:--|:--|:--|
|Damage(`Attack` attack)|Used to damage an object|`AttackResponse`|

# Attack
Attack supports multiplication with floats and = > operations 
## Constructor
|Constructor|Description|
|:--|:--|
|Attack(`float` damage)|Auto generates attack from damage|
|Attack(`AttackType` type)|Auto generates attack from type|
|Attack(`float` damage, `AttackType` type)|Creates an attack with the values, self = null|
|Attack(`float` damage, `AttackType` type, `GameObject` Self)|Creates an attack with the values|

## Properties
|Type|Name|Description|
|:--|:--|:--|
|`float`|Damage|The amount of damage|
|`AttackType`|Type|The type of attack|
|`GameObject`|Self|Contains the game object that attacked, this value is optional|
