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

Notes:
 - For simplicity, the absolute filepath and the base filename (including extension) are used as aliases for the newly created file key.  When using the save or revert commands, these aliases are used to infer a file key based on the path or name of the target file for the commands (see examples for a specific walkthrough).  The filepath is *always* checked first when inferring a key, so files with the same name but different paths would link to the same key if one one was registered, but different keys if both were registered.
 - If you wish to disable the default behavior of creating the filename and filepath aliases, you can do so by changing the configuration.  `$ quicksave config inference.norecord 1` will prevent quicksave from recording aliases if inference is disabled.  To disable path-based inference use `$ quicksave config inference.path 0`; for name-based inference use `$ quicksave config inference.name 0`. Note that `inference.norecord` will still record filename aliases if name-based inference is enabled but path-based inference is disabled (the reverse is also true).

Examples:
 - `$ quicksave register foo.txt bar baz -a blorp -a blarg`
  - Registers a new file key for foo.txt, assigning `foo.txt` and `/aboslute/path/to/foo.txt` as aliases.
  - Adds blorp and blarg as aliases to the file key
  - Automatically saves an initial state of the file and assigns bar and baz as aliases to the state key (as well as the automatically assigned hash aliases)