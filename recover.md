##### quicksave recover
usage: quicksave recover [-h] [aliases [aliases ...]]

Recovers the most recently deleted file key. The recovered data will be saved
under a uniquely generated key, but a list of aliases may also be provided.
Old aliases of the deleted key are not recovered, and must be set manually.
Aliases applied to the ~trash key *WILL* be migrated over to the recovered
key. Returns the new file key and list of aliases for the key

positional arguments:
  - aliases:     A list of user-defined aliases for the recovered key. Quotes
              must be used to surround any aliases containing spaces. Aliases
              must be unique within the database. Non-unique aliases are
              ignored, but if any aliases are provided, at least one must be
              unique or the operation will be canceled.

optional arguments:
  - -h, --help:  show this help message and exit
