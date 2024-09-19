# Plugin Installation
As of ComicTagger version 1.6.0-alpha.23 plugins created "for distribution" can be placed inside of the default plugin location. This can either be in the form of a zip file (`.zip`) or a wheel file (`.whl`).

## Default Plugin locations
These are the "typical" paths where the configuration files and thus the `plugins` directory is expected.

### Windows
`%AppData%\ComicTagger\plugins` (usually `C:\Users\<username>\AppData\ComicTagger\plugins`)

### MacOS
`~/Library/Preferences` (usually `/home/<username/Library/Preferences/ComicTagger/.config/plugins`)

### Linux
`~/.config/ComicTagger/plugins` (usually `/home/<username>/.config/ComicTagger/plugins`)

## Order of loading
Plugins are loaded in the order they are found, **NOT** by version so make sure older version are deleted when replacing them with newer versions.