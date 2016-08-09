##### quicksave register
usage: quicksave register [-h] [--ignore-filepath] [-a FILE_ALIAS] filename [aliases [aliases ...]]

Registers a new file for versioning. Different versions of a single file are grouped together by a few file keys which distinguish the set from other files. A new unique file key will be automatically generated, but this key can also be aliased by the original absolute filepath of the file, the original filename, and any user provided aliases. Note that the following file keys are reserved for special use: ['~trash', '~last']. Returns the file key and list of aliases for the new set of versions, and the initial state key for the starting version

positional arguments:
  - filename:            The file to save. The filename and path will be used as aliases for the new file key if they are not already aliases for a different file key
  - aliases:               A list of user-defined aliases for the automatically generated state key. Quotes must be used to surround any aliases containing spaces. Aliases must be unique within the database. Non-unique aliases are ignored, but if any aliases are provided, at least one must be unique or the operation will be canceled.

optional arguments:
  - -h, --help:            show this help message and exit
  - --ignore-filepath:     Normally, register will halt if the file being registered matches the filepath of an existing file key. If --ignore-filepath is set, it will allow the file to be registered anyways
  - -a FILE_ALIAS, --file-alias FILE_ALIAS:
                        Set an alias for the automatically generated file key.
                        This option may be provided multiple times to define
                        multiple aliases. Aliases must be unique within the
                        database. Non-unique aliases are ignored, but if any
                        aliases are provided, at least one must be unique or
                        the operation will be canceled.