## Document Structure in the MongoDB Collection
As long as the software is in a valid state there is a 1-to-1 correspondence between tiles displayed on the GUI by the client and documents stored in the database collection by the server.  Each document is (effectively) a JSON array with the following keys
* _id : automatically added by MongoDB - ignored by sitePlanJungle
* tile_id : sitePlanJungle's unique ID for the tile
* location : JSON array storing the location of the tile's upper left corner before apply its subsequent rotation
   * x : translation measured rightwards (east) from the left (west) side of the image
   * y : translation measured downwards (south) from the top (north) of the image
* dimensions : JSON array storing the dimensions of the tile (in unrotated coordinates)
   * x : east-west/length
   * y : north-south/width
* theta : rotation angle (positive is clockwise)
* color : what HTML recognized color to render the tile
* userRef : Field provided with the intention of allowing the user to assign an alphanumeric code for distinguishing the individual tile, e.g. 'Ex-129' for Exhibitor #129
* userLabel : Field provided with the intention of allowing the user to provide a brief descriptive designation, e.g. 'First Aid Station'