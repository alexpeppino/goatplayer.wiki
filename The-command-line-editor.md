When entering a command, there are:
* a command, plus
* some arguments, each with one or more values.

## Queries

Queries are a kind of command for selecting audiofiles. Examples:

`play artist="the beatles"` Select all files where artist contains "the beatles" (case insensitive). Double quotes are necessary when there is a space inside the value.

`play artist=⟨Jean-Michel Jarre⟩ album=⟨Equinoxe⟩` Exact values for artist and album are given (using autocompletion).

`play composer=⟨Edvard Grieg⟩ album=⟨Piano Concerto no. 1⟩`

`play album=⟨Pulse (Disc 1)⟩` Exact value for the album (using autocompletion).

`play year=1955` Search all files where year is 1955.

`play year=1960:1969` Play all files where year is between 1960 and 1969.

`play artist=dav` Play all files where artist contains "dav" (case insensitive).

`play album=pulse` Play all files where album contains "pulse" (case insensitive).

`play artist=⟨Pink Floyd⟩ album=⟨Meddle⟩,⟨More⟩,⟨The Wall⟩` Three albums have been choosen using the autocompletion list.

## Autocompletion

(The underscore means the cursor.)

When the user types

`p_` the first autocompletion list with all commands starting with "p" is printed. 

`play _` Autocompletion list for all tag values (artist, album, genre, composer, year...) is printed.

`play a_` Autocompletion list if filtered, only tag fields starting with "a" are printed.

`play al_` Tag field "album" is selected in the autocompletion list.

`play artist=_` The list of all artists is printed. When the user chooses a value from the list, the name of the artist is printed between ⟨⟩ parenthesis. This means that it is an exact value.

`play artist=b_` Autocompletion list is filtered by the pattern ("b").

`play artist=⟨Jean-Michel Jarre⟩ album=_` All the albums for that artist are printed in the autocompletion list.

<img alt="Screenshot From 2026-11-27 05-35-18" src="https://github.com/user-attachments/assets/e2649422-be40-4b21-bd50-999cd096b349" />
