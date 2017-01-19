##### quicksave list
usage: quicksave list [-h] [-a] [-t TARGET] [filekey]

Lists all file keys in this database, or all state keys under a provided file
key (or alias)

positional arguments:
  - filekey               If provided, list all state keys under this file key
                        or alias

optional arguments:
  - -h, --help:            show this help message and exit
  - -a, --aliases:         Display key aliases in addition to just keys
  - -t TARGET, --target TARGET:
                        Only display aliases for the provided target key.
                        Implies the -a option. If filekey is provided, then
                        this must be a state key or alias. Otherwise, this
                        must be a file key or alias


