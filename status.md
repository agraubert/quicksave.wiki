##### quicksave status
usage: quicksave status [-h] [-k FILE_KEY] filename

Checks if the given file currently matches a known state

positional arguments:
  - filename:              The file to check

optional arguments:
  - -h, --help:            show this help message and exit
  - -k FILE_KEY, --file-key FILE_KEY:
                        The file key linked to the set of states to save this
                        file in. If the file key is not specified it will be
                        inferred by the full filepath or the filename (in that
                        order). If neither the filepath nor the filename match
                        any file key aliases in this database, quicksave will
                        require the user to provide this option.
