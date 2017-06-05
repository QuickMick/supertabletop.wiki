the game file aka "def.json" is a file every game needs. It defines all values, which are necessary in order to load and play the game.

The file itselfe consist of various values. First, it starts with the name of the game, followed by the creators username. The next value is called "resources" and is an array of images, which the game needs to display all game objects. So every resource should be named in this array. If an texture is references in an object, but is not loaded by using this array, then a default texture is used.

The resources are stored in public/resources/<username>/<gamename>/
this path has to be combined. So the filenames inside of the resources array are just relative. Just save everything plane inside of this folder. Just *.png and *,jpg are allowed.
```json
{
  "name":"codewords <string>",
  "creator":"mick <string>",   
  "resources":["c1.png", "c2.png","back.png","table.jpg","filename.extension<string>"]    
  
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

The next value "seats", describes where the players are located on the table, it must contain 8 seats at maximum. "seats" is an array of objects, where each object has the variable "id" which is the id of the seat, "position", where it is located on the table (usually at the borders), rotation and "width" and "height", which defines the zone of the table, just the assigned user is able to see. The last value "rotation" describes the snaping radius, so when a game object is dragged in the near of this radius, the object automatically snaps to this point.
"offset" means, how far the displayed zone is translated away from its origin (position)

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
        "offset":{"x":-200,"y":-50},
        "radius":50
      }
    ]
  }
```

This is leading us over to the "snapzones" variable of the file. Seats a bit similar to the snapzones. Snapzones can be placed in the editor and contain the position, radius and an optional id (the id is just used by user scribts).
Snapzones are, like seats, points where a game object orientates it selfe to the given position, if it is inside of the radius.
This can be placed in the editor, so it is easier for the user to positionize game objects later in the gameplay.
A snapzon can be for example a position, where the user has to put his token often. rotaion is used to automatically rotate the object and it has to be in the range of 0 to 2PI (radiands in float).

```json
  "snapzones":[
    {
      "id":"testSnap",
      "position":{"x":150,"y":150},
      "rotation":1.50,
      "radius":320
    }
```

The next field of the game definition is one of the most important. It is called "object_def" and contains all informaion about the gameobject. A game object like for example a token or a card has to be defined in the "object_def" object first, becaus an instance of it can be created.

A key in the "object_def" is the type of the object, e.g. "card", the value is the definition of this type.
the reason why type is inside of the object also is, that you are able to define diferent prefabs of the same type.
So you can reate a red card and a green card, but both are of the same type, so they can stacked together.

the definition contains various values, some of them are optional.
The definition contains the type (again, should be same as key)(string), a classification ("card","token",...)(string),
the width and height of the card (both integers), isStackable (boolean), true, if the user is able to put it on a stack of other objects (of the same type). E.g. cards are stackable, but it does not make sense if the tokens of a chess game would be stackable. "isTurnable" means that the object can be turned (e.g. a card), if it is turnable, it needs to have more than one surface. "surfaceIndex" says, which of the surfaces is currently on top (visible to all users).
"surfaces" is an array of surface objects and defines the surfaces itself.
A surface consints of an optional "texture" (the name of the texture needs to be defined in the resources array),
an optional color (interger, colorString) and optional text.
The text field itselfe is an array, because a surface can constist of more than one text-lable. a text object contains the position (relative to the cards position), content (the actual text as string), size (fontsize), color (color of the text as interger,colorString) and font (default is "monospace")

the last value is "hitArea", which is optional. it defines the collision shape, and defines which part of the enitity is clickable. there are currently two shapes defined ("type"= "circle" or "rectangle").
if the type is circle, a "radius" value is necessary, if the type is "rectangle" the "width" and "hight" values are necessary instead.
the offset value is optional an says, how much the hitArea is translated away relativly to the startpoint (entityposition)

```json
"object_def":{
    "wordcard":{
      "classification": "card",
      "type": "wordcard",
      "width": 100,
      "height": 75,
      "isStackable": true,
      "isTurnable": true,
      "surfaceIndex":0,

      "surfaces":[
        {
          "texture": "c1.png",
          "color":"0xFFFFFF",
          "text": [
            {
              "position": {
                "x": 0,
                "y": 0
              },
              "content": "surfaces.0",
              "size": 12,
              "color": "0x11ff3d",
              "font": "monospace"
            }
          ]
        },
        {
          "texture": "back.png",
          "text": [
            {
              "position": {
                "x": 0,
                "y": 0
              },
              "content": "testtext",
              "size": 172,
              "color": "0x11ff3d",
              "font": "monospace"
            }
          ]
        }
      ],
    "hitArea":{
          "type":"circle",
          "offset":{"x":0,"y":0},
          "radius":25
      }
    }
  }
```
The next value of the game definition is called "stacks", it contains an array of all prefabricated stacks in the game. A stack is for example a bunch of grouped cards (e.g. poker cards) and the user is able to shuffle it and draw from it.
A stack object is an object which contains the "position" and "rotation" of the stack and its content. The apperiance of the stack is defined by its first card. Just objects with the same classification and the same type can be in a stack.
the "content" of the stack is an array, which contains "instances" of objects which are defined in the "object_def" array. EXCEPT, they do not contain any position or rotaion value. See unstacked, for how the instantiation works.

value "shuffle" is boolean, and when it is true, then the stacks content gets shuffled while loading.

```json
 "stacks":[
    {
      "position":{"x":100,"y":100},
      "rotation":0.34,
      "shuffle":true
      "content":[
        {
          "type":"wordcard",
          "overwrite":{
             "position":{"x":0,"y":0},
             "surfaces.0":{"texture":"c2.png"}
        }
    }
  ]
```

The "unstacked" array contains instances of game objects, which are not part of a stack.
The first value of an object, which is in this array is the "type", aka key in the "object_def" array.
e.g. "wordcard" in this case. When the object gets created in the game, it looks up the values from "object_def"."wordcard" and then iterates over the "overwrite" object, and overwrites each default value, whith the value defined in the instance.
You are able to put in paths there also. In this case, the position of the object is defined. Position was not declared in the original object definition, so in this case, it is created instead.
The next overwrite is "surfaces.0", this means, it takes the "surfaces" value of the definistion, then takes array position 0 and puts in the value. In this case every value of surface.0 is overwritten.

```json
 "unstacked":[
    {
      "type":"wordcard",
      "overwrite":{
        "position":{"x":10,"y":10},
        "surfaces.0":{"texture":"s1.png","color":"0x4286f4"}
      }
    }
  ]
}
```
NOTE: stacked and unstacked will probably be combined later in the development process.

