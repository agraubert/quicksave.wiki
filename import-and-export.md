##### quicksave export
usage: quicksave export [-h] [-e] output [exclude [exclude ...]]

Exports the current database and global configuration to a single file
which can be imported by another instance of quicksave

positional arguments:
  - output:                The output file to write to. Compression method will
                        be inferred from the file extension. Supported formats
                        are: '.tar.gz', '.tar.bz2', and '.zip'
  - exclude:               File keys to exclude from the archive. You may provide
                        aliases to file keys, which will exclude the file key
                        for those aliases

optional arguments:
  - -h, --help:  show this help message and exit
  - -e, --exclude-global:  Exclude global configuration keys from the export


---

##### quicksave import
usage: quicksave import [-h] [-m {overwrite,merge,rename,copy,keep,fail}]
                        input [database_path

Imports a database from a .tar.gz, .tar.bz2, or .zip file

positional arguments:
  - input:          The archive file to import. Must be .tar.gz, .tar.bz2,
                    or .zip
  - database_path:  Initializes the database at this path, then imports
                    the archive to that database

optional arguments:
  - -h, --help:  show this help message and exit
  -m <MODE>, --mode <MODE>:
    - 'overwrite' or 'merge' : imported keys
    and aliases will overwrite merge with and overwrite
    existing entries. This is the default
    - 'rename' or 'copy' : imported keys
    and aliases will be renamed if they conflict with
    existing keys or aliases. 
    - 'keep' or 'fail' : skip keys
    or aliases which conflict with existing keys or
    aliases.

