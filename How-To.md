# How to Create Items 

***

## Using BP
New Blueprint Class

![image](https://user-images.githubusercontent.com/34064130/181919677-abdd218a-c5e4-4b50-a5a0-c7d0fa9d4356.png)

Set WorldActor as Parent Class

![image](https://user-images.githubusercontent.com/34064130/181919652-6dec1121-fb1c-4e9d-9c16-15c314c0bd18.png)

Set the ID

![image](https://user-images.githubusercontent.com/34064130/181919780-036db7ca-0d64-47e1-91d1-84a245dc1663.png)

_We could initialize all the item by hand, but on this project, they are all being loaded from one DataTable using the previous ID._

_More details about updating DataTable in the next section._

_Recommended to set Static Mesh, to be visible on Client, otherwise, it will be only visible on Server._

_If you are playing on Standalone Mode, it's recommended but not mandatory_

![image](https://user-images.githubusercontent.com/34064130/181920852-bf1cd582-7583-46f0-a7ce-8e575818e2c2.png)

Finally, it is possible to drag and drop our new item easily into the world.

![image](https://user-images.githubusercontent.com/34064130/181921060-b336c152-6234-44b0-906c-73239028f1e6.png)


***

## Using C++
New C++ Class

![image](https://user-images.githubusercontent.com/34064130/181905248-0387ac3d-0967-4c97-8b82-e33b4297fb15.png)

Set WorldActor as Parent Class

![image](https://user-images.githubusercontent.com/34064130/181905272-71e947e6-dcb9-482c-a2bd-479a2a05e590.png)

Set a name and Create Class.

![image](https://user-images.githubusercontent.com/34064130/181905331-9138cdea-e053-4a6e-a87e-17944f08eb85.png)
![image](https://user-images.githubusercontent.com/34064130/181905360-82a79d24-ce4b-4690-a5e0-eac793f549c8.png)

On code, it will need necessary to set ID and StaticMesh for that Item.

_We could initialize all the item by hand, but on this project, they are all being loaded from one DataTable using the previous ID._

_More details about updating DataTable in the next section._

![image](https://user-images.githubusercontent.com/34064130/181905475-71615196-8aef-40e9-85b9-846524c5b476.png)

Finally, it is possible to drag and drop our new item easily into the world.

![image](https://user-images.githubusercontent.com/34064130/181906114-f954bdb9-f4d9-4895-a947-d49eb712f259.png)

***

## Updating DataTable
If you are loading the items' information through a DataTable, you will need to update it with the new item.

Add new row for our new item

![image](https://user-images.githubusercontent.com/34064130/181906517-604fc991-ffc7-4256-a5d2-60e763b35732.png)

Set all the information that you wish.

![image](https://user-images.githubusercontent.com/34064130/181906537-a287db9e-bb1e-4e99-b3b8-542f0a1ae695.png)

_Both on BP and C++ Class, it's only necessary to set our ID._