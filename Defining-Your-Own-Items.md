# Passive Items
For Items that aren't usable or equippable, you can simply define a new **Item** object.
There are two arguments that always have to be provided, the name and description of the Item.
```py
default cherries = Item( "Cherries" , "Spit the seeds at your foes!")
```
**Item** can additionally be given several keyword arguments.

```py
default orange = Item( "Orange" , "Lezalith's massive stash of oranges for making juice." , 
	                  image = "lezInventory/example_items/images/17_Orange.png" ,
	                  stackable = True, 
	                  stack_size = 2579)
```
# Functional Items
## No \_\_init\_\_
## \_\_init\_\_