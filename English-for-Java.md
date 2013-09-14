# English Wiki - Part of Laby and the Java language

## Methods

    void left();

**Call:**
**_left();_**

**Description:**
The ant turns left.

**Return value:**
None


***

    void right();

**Call:**
**_right();_**

**Description:**
The ant turns right.

**Return value:**
None

***

    void forward();

**Call:**
**_forward();_**

**Description:**
The ant tries to move forward. If the route is blocked, an error message is printed to the output console.

**Return value:**
None

***

    void take();

**Call:**
**_take();_**

**Description:**
The ant tries to pick up a rock from the tile ahead. If no rock is present, or if the ant is already carrying a rock, an error message is printed to the output console.

**Return value:**
None

***
    void drop();

**Call:**
**_drop();_**

**Description:**
The ant tries to drop a rock on the tile ahead. if the ant is not carrying a rock, or if the tile ahead is occupied by a wall, rubble, a door or another rock, an error message is printed to the output console.

**Return value:**
None

**Additional information:**
Dropping a rock on a web will destroy the web.

***

    void escape();

**Call:**
**_escape();_**

**Description:**
The ant tries to escape the maze through the door ahead. If no door is ahead, or if the ant is carrying a rock, an error message is printed to the output console.

**Return value:**
None

***

    void say(String message);

**Call:**
**_say(String message);_**
E.G.: say("Hello World.");

**Description:**
Print a message to the output console.

**Return value:**
None

***

    Tile look();

**Call:**
**_Tile tile = look();_**

**Description:**
The ant looks at the tile ahead.

**Return value:** _Tile_
  
* When looking on an empty tile, on a small web or on rubble, the return value is _Void_.
* When looking on a wall, the return value is _Wall_.
* When looking on a rock, the return value is _Rock_.
* When looking on a big web, the return value is _Web_.
* When looking on a door, the return value is _Exit_.
* There is another type of tile which is not expected to be returned - _Unknown_.
  
**Additional information:**
To use in a condition, compare to the expected return types:

`if (look()==Wall)
  {
    left();
  }`
  