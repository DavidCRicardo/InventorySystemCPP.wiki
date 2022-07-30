Below are listed all the items present on the demo.
It's also available a brief explanation about how to create your own items using, whether BP or C++.

***

# Type
* Miscellaneous
* Equipment
* Consumable

## Equipments

* Simple Axe
* Cardboard Boots
* Cardboard Chest
* Cardboard Gloves
* Bone Sword

_All the equipment items will have different attributes. Player's Attributes doesn't have influence on the demo._

## Consumables
* Red Apple
* Green Apple 
* Bread
* Baguette
* Hambone

_At the moment, all the consumable items doesn't influence on the demo_

# Quality
* Common
* UnCommon
* Rare
* Epic
* Legendary

# Equipment Slots
* Weapon
* Chest	
* Feet
* Hands	

# How to Create Items 
## Using BP
_work in progress..._
## Using C++
New C++ Class

![image](https://user-images.githubusercontent.com/34064130/181905248-0387ac3d-0967-4c97-8b82-e33b4297fb15.png)

Set WorldActor as Parent Class

![image](https://user-images.githubusercontent.com/34064130/181905272-71e947e6-dcb9-482c-a2bd-479a2a05e590.png)

Set a name and Create Class.

![image](https://user-images.githubusercontent.com/34064130/181905331-9138cdea-e053-4a6e-a87e-17944f08eb85.png)
![image](https://user-images.githubusercontent.com/34064130/181905360-82a79d24-ce4b-4690-a5e0-eac793f549c8.png)

On code, it will need necessary to set ID and StaticMesh for that Item.

_We could initialize all the item by hand, but on this project, they are all being loaded from one DataTable using the previous ID. _
_More details about updating DataTable on the next section._

![image](https://user-images.githubusercontent.com/34064130/181905475-71615196-8aef-40e9-85b9-846524c5b476.png)

Finally, it is possible to drag and drop our new item easily to the world.

![image](https://user-images.githubusercontent.com/34064130/181906114-f954bdb9-f4d9-4895-a947-d49eb712f259.png)

## Updating DataTable
If you are loading the items' information through a DataTable, you will need to update it with the new item.

Add new row for our new item

![image](https://user-images.githubusercontent.com/34064130/181906517-604fc991-ffc7-4256-a5d2-60e763b35732.png)

Set all the information that you wish.

![image](https://user-images.githubusercontent.com/34064130/181906537-a287db9e-bb1e-4e99-b3b8-542f0a1ae695.png)

_Both on BP and C++ Class, it's only necessary to set our ID._