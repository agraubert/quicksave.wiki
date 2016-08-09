##### quicksave lookup
usage: quicksave lookup [-h] [filekey] target

Returns the authoritative file or state key for a given alias

positional arguments:
  - filekey:     If provided, lookup the state alias <target> from within this
              file key (or alias)
  - target:      The target file or state alias to lookup. Iff <filekey> is
              provided, then <target> is taken to be a state alias, otherwise
              it is taken to be a file alias.

optional arguments:
  - -h, --help:  show this help message and exit

Note:
- The provided target may be a key instead of an alias, in which case lookup will show the mapping of target to itself.