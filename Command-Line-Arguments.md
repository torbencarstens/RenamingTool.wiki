You can use following command line arguments:

***

**-d, -directory : Directory**

_Default:_ .

Here you can enter the directory you want to have loaded.
Enter a '.'(DOT) to stay in the current directory.
You don't need to escape any characters.

_Example:_
RenamingTool.exe -d C:\Users\Chabare\Desktop\Music
RenamingTool.exe -d C:\Users\Chabare\Desktop\Music\
RenamingTool.exe -d .

***

**-def, -default : Default filename**

_Default:_ RenamedByRenamingTool

This will set a default filename in case the prefix is the name of a file(e.g. Prefix: SV_ Filename: SV_ Output: RenamedByRenamingTool)

_Example:_
RenamingTool.exe -def TODO_RENAME

***

**-delim, -delimiter : Delimiter**

_Default:_ ;

Here you can enter a delimiter for your input for prefixes and suffixes.

_Example:_
RenamingTool.exe -delim ,

***

**-help, --help, -?, ?**

This will output an overview over the arguments.

_Example:_
RenamingTool.exe --help

***

**-nc, -nonechar: None characters**

_Default: False_

This will remove leading none alphanumeric characters from the filename.
e.g. 01 - ASD.mp3
-> ASD.mp3

_Example:_
RenamingTool.exe -nc

***

**-o, -output: Output**

_Default:_ false

You can say whether you want the program to output anything while it's doing the work.
If you don't set certain parameters in the arguments you will have some outputs which will ask you to enter your configuration.
You can just write -o without an argument(This will equal -o true)

_Example:_
RenamingTool.exe -o
=> RenamingTool.exe -o true
RenamingTool.exe -o false

***

**-p, -prefix : Prefix**

_Default:_ There is no default value

Here you can enter a list of prefixes which you want to be removed.
**Caution:** You can't enter prefixes in the console if you use this feature.
You can enter multiple prefixes with a delimiter between them.

_Example:_
RenamingTool.exe -p SV_;SD_;SA_
RenamingTool.exe -delim , -p SV_,SD_,SA_

***

**-s, -suffix : Suffix**

_Default:_ any

Here you can enter a list of suffixes which you want to be removed.
**Caution:** You can't enter suffixes in the console if you use this feature.
You can enter multiple suffixes with a delimiter between them.

_Example:_
RenamingTool.exe -s mp3;jpg
RenamingTool.exe -s .mp3;.jpg
RenamingTool.exe -delim , -s mp3,jpg