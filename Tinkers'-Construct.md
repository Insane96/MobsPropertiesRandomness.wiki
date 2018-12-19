## Adding Tinkers' Construct Items as Equipment

You can add TConstruct items as equipment using the CraftTweaker mod.
* First off get your TConstruct item in your hotbar.
![TConstruct item in your hotbar](https://i.imgur.com/heIRBeL.png)

* Run the command `/ct hand`, you'll get something like this:
![/ct hand](https://i.imgur.com/wBo0asK.png)

* You can now click on the NBT to copy it (if it doesn't work properly get into the game log, located in the _logs_ folder in the _minecraft_ folder, and copy that text from there).
![](https://i.imgur.com/hKBBbEW.png)

* The content of the string copied is now `<modid:item_id>.withTag({all\_the\_tags\_we\_need})`. Now get the item_id and put it in the `id` of the item (in this case `tconstruct:pickaxe`) and the content of the method withTag (in this case `{StatsOriginal: etc.}`) in the "nbt" tag of the json. Now the most important parts: you may find things like `as float` or `as byte` in the nbt, you need to remove those, just delete them. Then remember that you need to escape double quotes (with Notepad++ is simple, just select all the content of the curly brackets and do a replace (Ctrl+H) `"` -> `\"`. All left to do is now enclose those tags in the tag "tag", in this case you must have something like `"nbt": "{tag:{StatsOriginal: etc.}}"`.

This should be the final result of the JSON
```json
{
	"mob_id": "minecraft:zombie",
	"equipment": {
		"main_hand": {
			"chance": {
				"amount": 100
			},
			"items": [
				{
					"id": "tconstruct:pickaxe",
					"nbt": "{tag:{StatsOriginal: {AttackSpeedMultiplier: 1.0, MiningSpeed: 5.0, FreeModifiers: 3, Durability: 240, HarvestLevel: 1, Attack: 2.9}, Stats: {AttackSpeedMultiplier: 1.0, MiningSpeed: 5.0, FreeModifiers: 3, Durability: 240, HarvestLevel: 1, Attack: 4.4}, Special: {Categories: [\"harvest\", \"aoe\", \"tool\"]}, TinkerData: {Materials: [\"wood\", \"flint\", \"bone\"], Modifiers: [\"toolleveling\"]}, Modifiers: [{identifier: \"ecological\", color: -7444965, level: 1}, {identifier: \"crude\", color: -9868951, level: 2, crude2: 1}, {identifier: \"fractured\", color: -1186113, level: 1}, {identifier: \"toolleveling\", color: 16777215, level: 1}], Traits: [\"ecological\", \"crude2\", \"fractured\", \"toolleveling\"]}}",
					"weight": 1
				}
			]
		}
	}
}
```
And the Zombies spawning.
![](https://i.imgur.com/US5wxqG.png)