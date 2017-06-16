## Document Structure in the MongoDB Collection
As long as the software is in a valid state there is a 1-to-1 correspondence between tiles displayed on the GUI by the client and documents stored in the database collection by the server.  Each document is (effectively) a JSON array with the following keys
* _id : automatically added by MongoDB - ignored by sitePlanJungle
* tile_id : sitePlanJungle's unique ID for the tile
* location : JSON array storing the location of the tile's upper left corner before apply its subsequent rotation
   * x : translation measured rightwards (east) from the left (west) side of the image
   * y : translation measured downwards (south) from the top (north) of the image
* dimensions : JSON array storing the dimensions of the tile (in unrotated coordinates)
