# Plugin Installation
As of ComicTagger version [1.6.0-beta.1](https://github.com/comictagger/comictagger/releases/tag/1.6.0-beta.1) plugins created "for distribution" can be placed inside of the default plugin location. This can either be in the form of a zip file (`.zip`) or a wheel file (`.whl`).

## Default Plugin locations
These are the "typical" paths where the configuration files and thus the `plugins` directory is expected.

### Windows
`%AppData%\ComicTagger\plugins`

### MacOS
`~/Library/Application Support/ComicTagger/plugins`

### Linux
`~/.config/ComicTagger/plugins`

## Order of loading
Plugins are loaded in the order they are found, **NOT** by version so make sure older version are deleted when replacing them with newer versions.