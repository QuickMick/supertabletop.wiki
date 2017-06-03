# Game File

the game file aka "def.json" is a file every game needs. It defines all values, which are necessary in order to load and play the game.

The file itselfe consist of various values. First, it starts with the name of the game, followed by the creators username. The next value is called "resources" and is an array of images, which the game needs to display all game objects.

The resources are stored in public/resources/<username>/<gamename>/
this path has to be combined. So the filenames inside of the resources array are just relative. Just save everything plane inside of this folder.
`if(x == 1)`
`
{
  "name":"codewords", // string
  "creator":"mick",   // string
  "resources":[..]    // array of strings
  
  ... to be continued
`