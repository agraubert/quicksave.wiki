#####quicksave config
usage: quicksave config [-h] [--global] [--clear] key [value]

Sets or checks the current configuration of quicksave

positional arguments:
  - key         The name of the setting to check or set
  - value       The value to set. If not specified, read the current setting

optional arguments:
  - -h, --help:  show this help message and exit
  - --global:    Saves the setting to the global configuration instead of the
              current database's configuration. This does not apply when
              reading configuration (when reading configuration, both global
              and database values are displayed).
  - --clear:     Clear the provided key from the database configuration. This
              does not apply when setting configuration
