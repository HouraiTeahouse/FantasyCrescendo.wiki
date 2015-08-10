With recent changes, there has been an introduction of a dynamic damage formula, one that can be changed via various modifiers. These modifiers are applied in a per Character basis, and can be the result of either game settings or through various statuses on players. Likewise, these modifiers aren't limited in how they work either, as long as it is a valid mathematical operation, it can be done.

## Damage Modifier Priority
Damage Modifiers have an associated priority when added to the damage formula. It determines **when** a modifier is applied to the damage. Higher priority modifiers are applied earlier than lower priority modifiers.

## List of Damage Modifiers
Below are a list of currently available modifiers, and their conditions and effects.

|Modifier Name|Priority|Effect|Sources|
|:--|:--|:--|:--|:--|
|Base Damage|2,147,483,647|The base damage for any damage dealt|Always active|
|Default Priority|0|N/A|N/A|
|Stale Move Negation|-1,000,000,000|Lowers damage for any attack that has been repeated multiple times|Always Active|
|Invincibility|-2,147,483,648|Nullifies all damage. Damage always becomes 0 when active.|Various|