This is mostly for myself to reference.

SpriteState renderTick()
* Called whenever the tile is rendered.
* Should return a spritestate of the tile's texture.
* Can be overridden to do animations and the like.

string clone(Coordinate location)
* Creates a copy of that tile at the specified location.
* Returns the ID of the created tile.
* Has to be overridden.

void setPos(Coordinate location)
* Sets the position of the tile to the coordinate.

Coordinate getPos()
* Returns the location of the tile.

Other stuff:
* The spritestate should be public to allow other tiles to mess with it's appearance.