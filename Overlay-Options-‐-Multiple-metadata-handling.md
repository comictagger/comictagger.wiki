# Overlay Options
Comic Tagger has the ability to read multiple tagging schemas (and even more possible through plugins) as well as fetching new additional metadata from outside sources (Comic Vine, Metron, Grand Comics Database(tm), etc.). Comic Tagger handles the collision of these various metadata sources with its "overlay" options.

## Order of Overlay
The order of the read style is adjusted via the "Read Styles" dropbox menu on the main page. There the styles to be read and the order the metadata will be "overlayed". The style at the top of the list will have the highest priority within the overlay mode.

![image](https://github.com/comictagger/comictagger/assets/1141189/d5faf772-6892-4c5d-b6da-b478d217a4a8)

In the above example with "overlay" mode; CBI is first read, then any data that is not a list and "collisions" (both have a "publisher" for example), CR overwrites CBI, and finally the same again for CoMeT.

## Overlay Modes
The overlay options can be found in the Settings->Metadata Options tab.

![image](https://github.com/comictagger/comictagger/assets/1141189/8eee344d-ed02-424a-ab27-0e8613fc7c13)

### Overlay
Overlays all the (non-list) non-empty values of the new metadata (e.g. Comic Vine) on top of the current metadata.

Example:
(Series=batman, Issue=1, Tags=[batman,joker,robin])
+ (Series=Batman, Publisher=DC Comics, Tags=[mystery,action])
= (Series=Batman, Issue=1, Publisher=DC Comics, Tags=[mystery,action])

### Add Missing
Adds any (non-list) metadata that is present in the new metadata (e.g. Comic Vine) but is missing in the current metadata.

Example:
(Series=batman, Issue=1)
+ (Series=Superman, Issue=10, Publisher=DC Comics)
= (Series=batman, Issue=1, Publisher=DC Comics)

### Merge Lists
All lists (tags, characters, genres, credits, etc.) are merged or replaced via the "Merge Lists" check box. Merge will replace duplicates within the list with the "new" data.

Example Merge:
(Tags=[batman,joker,robin])
+ (Tags=[mystery,action])
= (Tags=[batman,joker,robin,mystery,action])

Example Replace:
(Tags=[batman,joker,robin])
+ (Tags=[mystery,action])
= (Tags=[mystery,action])