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

Note:
* Archives exported by `quicksave export` can then be imported by using `quicksave import`