# Comic Vine

**ComicTagger support:** Included (Default comic source)

[Comic Vine](http://comicvine.com) provides a public interface that ComicTagger can use to acquire tagging information for both "comics" and "manga" down to the issue level. Each user of ComicTagger is recommended to create an account at Comic Vine, and get an "API Key" of their own (at http://comicvine.com/api). The personal key can be added to ComicTagger settings through either the settings dialog, or via the command-line interface.

Though not strictly necessary, if a personal key is not configured, ComicTagger will severely limit the number of connection within a certain time. This is because Comic Vine implements a per-key limit on API access rates. Since the default application key is shared, it may already be exhausted by other users. Therefore, it is highly recommended that a Comic Vine account is created and a person API key used.

# Metron

**ComicTagger support:** Addon ([alpha](https://github.com/mizaki/comictagger-metron-talker))

[Metron](http://metron.cloud) provides a public interface that ComicTagger can use to acquire tagging information for "comics" down to the issue level (no "manga" and certain other restrictions, notably 2000 AD). To use the database a user name and password is required. One can be created at https://metron.cloud/accounts/signup/ Once created, enter the details into the settings of the GUI or use the --met-username <username> --metron-key <password> on the command-line.

# MangaDex

**ComicTagger support:** Addon ([alpha](https://github.com/mizaki/comictagger-mangadex-talker))

While [MangaDex](https://mangadex.org) is primarily a provider of manga, it also has one of the most in depth databases of manga information (down to the chapter level).

**WARNING**: *MangaDex is missing certain chapters from well known series (One Piece etc.)*


# Grand Comics Database

**ComicTagger support:** Addon ([alpha](https://github.com/mizaki/comictagger-gcd-talker))

From their about page: The [Grand Comics Database™](https://www.comics.org) (GCD) is an ongoing international project to build a detailed comic-book database that will be easy to use and understand, and also easy for contributors to add information to it. The official Vision Statement is: "The Grand Comics Database™ Project intends to be the most comprehensive online comics database for comic readers, collectors, scholars and professionals." This fully searchable and sortable database includes information on creator credits, story details, and other information useful to the comic-book reader, fan, collector, and scholar.

While the GCD does not offer an online API, it does offer a MySQL dump of their database to users with an account.

# Manga Updates

**ComicTagger support:** Included (soon)

As the name [Manga Updates](http://mangaupdates.com) provides a public interface that ComicTagger can use to acquire tagging information for "manga". It requires no credentials for CT to use. It may be the largest information source for manga. It contains information on "adult" manga and although the cover should be censored, it should not be relied on. There are options to filter out "adult" and "doujin" from CT's results.

# Kitsu

**ComicTagger support:** TBC (To Be Coded)

[Kitsu](https://kitsu.io) is a content discovery platform that helps anime and manga fans track, share and discover more of what they love.

# My Anime List

**ComicTagger support:** TBC (To Be Coded via [jikan](https://jikan.moe/))

[My Anime List](https://myanimelist.net/) despite the name also has information on manga titles. It allows you to track the anime you have watched and manga you have read.

# AniList

**ComicTagger support:** TBC (To Be Coded)

[AniList](https://anilist.co/) bills itself as "The next-generation anime platform" where you can "Track, share, and discover your favorite anime and manga with AniList."

# Marvel

**ComicTagger support:** TBC (To Be Coded)

