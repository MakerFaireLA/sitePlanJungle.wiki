## Mouse
* The mouse allows you to reposition tiles by dragging them.  When you drop a tile its new position is immediately reported to the server and recorded by the database.  Other users will also see that tile's location update as the server will relay the signal.

## Keyboard Shortcuts
* ctrl-w : nudge tile 1 px north
* ctrl-s : nudge tile 1 px south
* ctrl-a : nudge tile 1 px west
* ctrl-d : nudge tile 1 px east
* ctrl-q : rotate tile 1 deg counter-clockwise
* ctrl-e : rotate tile 1 deg clockwise

## Console Commands
There are only two coded so far.  (My apologies.)
* 'del lastClicked' : deletes the tile last clicked with the mouse
* 'dup lastClicked++' : duplicates the tile last clicked with the mouse, incrementing the "User Reference Number".  (Currently this only works for tiles with "User Refs" of the form 'Ex-#' e.g. exhibitor tables.)

