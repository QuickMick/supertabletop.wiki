# Game File

the game file aka "def.json" is a file every game needs. It defines all values, which are necessary in order to load and play the game.

The file itselfe consist of various values. First, it starts with the name of the game, followed by the creators username. The next value is called "resources" and is an array of images, which the game needs to display all game objects. So every resource should be named in this array. If an texture is references in an object, but is not loaded by using this array, then a default texture is used.

The resources are stored in public/resources/<username>/<gamename>/
this path has to be combined. So the filenames inside of the resources array are just relative. Just save everything plane inside of this folder.
```json
{
  "name":"codewords <string>",
  "creator":"mick <string>",   
  "resources":["c1.png", "c2.png","filename.extension<string>"]    
  
```

The next value is called "description", it is an object, which contains the both values "caption", and "text".
Basically, this is shown when the user wants to see more information of the game and should be used by a gamecreator to describe how the game works/the rules (instuctions).

```json
  "description":{
    "caption":"codewords instructions",
    "text":"asdf södkf laskföl kaslöf ak"
  },
```

The next block in the json file is the "table" definition. This value is optional, the user does not necessarily need to define it. If no table was definded, the default table is displayed later in the game.
The table is an object, which the values widht, hight (both integers), which are defining the size of the table itselfe. the next value is the texture of the table. this is the name of the image, which is displayed as table. it should also appear in the previously mentioned "resources" array.

The next value "seats", describes where the players are located on the table, it must contain 8 seats at maximum. "seats" is an array of objects, where each object has the variable "id" which is the id of the seat, "position", where it is located on the table (usually at the borders), rotation (currently not implemented) and "width" and "height", which defines the zone of the table, just the assigned user is able to see. The last value "rotation" describes the snaping radius, so when a game object is dragged in the near of this radius, the object automatically snaps to this point.

```json
  "table":{
    "width":2300,
    "height":1500,
    "texture":"table.jpg",
    "seats":[
      {
        "id":"player1",
        "position":{"x":575,"y":100},
        "rotation":0,
        "width":400,
        "height":100,
        "radius":50
      }
    ]
  }
```

```json
```

```json
```

```json
```

```json
```

```json
```

