# The command line editor

When entering a command, there are:
* a command
* some arguments with values

Queries are a kind of command for selecting audiofiles. Examples:

`play artist="the beatles"` Select all files where artist contains "the beatles" (case insensitive).

`play artist=⟨Jean-Michel Jarre⟩ album=⟨Equinoxe⟩` Exact values for artist and album are given (using autocompletion).

`play composer=⟨Edvard Grieg⟩ album=⟨Piano Concerto no. 1⟩`

`play album=⟨Pulse (Disc 1)⟩` Exact value for the album (using autocompletion).

`play year=1955` Search all files where year is 1955.

`play year=1960:1969` Search all files where year is between 1960 and 1969.

`play artist=dav` Search where artist contains "dav" (case insensitive).

`play album=pulse` Search where album contains "pulse" (case insensitive).

## Autocompletion

(The underscore character in the examples below is the cursor)

When the user types

`p_` the first autocompletion list with all possible commands appears.

`play al` Autocompletion for all tag values (aritst, album...) is printed.

`play artist=` The list of all artist is printed. When the user chooses a value from the list, the name of the artist is printed between ⟨⟩ parenthesis. This means that it is an exact value.

`play artist=⟨Jean-Michel Jarre⟩ album=` All the albums for that artist are listed.

