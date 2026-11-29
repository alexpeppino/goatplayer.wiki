These are the main modules:

### Line Reader
Reads the commands and any other kind of textual input.
It has Autocompletion to help the user composing the command.

### Command Parser
After a command has been composed, it is parsed. If the command is a query, an ordered list of database indexes is created.

### Musiclibrary Scanner
This is used to scan the music library, and read all metadata.

### Audiofiles Database
A database of all the music library is created. The database contains all the infos about the audiofiles.

### Browser
A Browser receives a list of database indexes and prints the window.

### Player / editor
The Player is a browser which can also play the audiofiles and edit the playlists.

### Lists
This is the manager of the playlists created by the Editor. In a Goat playlist, each item has parameters such as: start and end positions, speed, relative volume. Those parameters are set using the Player/editor.

### Mediaplayer
This is the link between the Player and mpv. 

### Equalizer
Here the user can edit the equalization presets. There are 10 main frequencies inside a superset of 32.

## Other windows

### Most Listened
This is a window that prints a list of the most listened artists, titles, albums and composers.

### [Properties](/alexpeppino/goatplayer/wiki/Properties)
Prints all the properties for the selected audiofile.

### Contextual Menu
This is available for the selected line of a window.
