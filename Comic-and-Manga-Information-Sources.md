# Comic Vine

**ComicTagger support:** Included (Default comic source)

[Comic Vine](http://comicvine.com) provides one of the largest information repositories for both "comics" and "manga". 

**NOTE:** It is highly recommended that each user of ComicTagger create an account at Comic Vine, and generate an "API Key" of their own (at http://comicvine.com/api). The personal key can be added to ComicTagger settings through either the settings dialog, or via the command-line interface.

Though not strictly necessary, if a personal key is not configured, ComicTagger will severely limit the number of connection within a certain time. This is because Comic Vine implements a per-key limit on API access rates. Since the default application key is shared, it may already be exhausted by other users.

# Metron

**ComicTagger support:** Addon

Plugin: [Metron plugin repo](https://github.com/comictagger/metron_talker)

[Metron](http://metron.cloud) provides a public interface that ComicTagger can use to acquire tagging information for "comics" down to the issue level (no "manga" and certain other restrictions, notably 2000 AD). 

**NOTE:** To use the database a user name and password is required. One can be created at https://metron.cloud/accounts/signup/ Once created, enter the details into the settings of the GUI or use the `--met-username <username>` `--metron-key <password>` on the command-line.

# Grand Comics Database

**ComicTagger support:** Addon

Plugin: [GCD plugin repo](https://github.com/mizaki/gcd_talker)

The [Grand Comics Database™](https://www.comics.org) (GCD) is an ongoing international project to build a detailed comic-book database that will be easy to use and understand, and also easy for contributors to add information to it. The official Vision Statement is: "The Grand Comics Database™ Project intends to be the most comprehensive online comics database for comic readers, collectors, scholars and professionals." This fully searchable and sortable database includes information on creator credits, story details, and other information useful to the comic-book reader, fan, collector, and scholar.

While the GCD does not offer an online API, it does offer a MySQL dump of their database to users with an account.

# MangaBaka

**ComicTagger support:** Addon*

Plugin: [MangaBaka plugin repo](https://github.com/mizaki/mangabaka_talker)

[MangaBaka](http://mangabaka.dev) collates and cleanses the data from multiple sources: AniList, Kitsu, MangaDex, MangaUpdates, MyAnimeList and Anime News Network.

\* ONLY SERIES INFORMATION AVAILABLE (currently)

# Kitsu

**ComicTagger support:** Addon

Plugin: [Kitsu plugin repo](https://github.com/mizaki/kitsu_talker)

Discover and share manga you love on [Kitsu](https://kitsu.io), the largest social anime and manga tracker! Find new and interesting manga, discuss chapters you’ve watched or read, and keep track of your progress and history.

# MangaDex

**ComicTagger support:** Addon

Plugin: [MangaDex plugin repo](https://github.com/mizaki/mangadex_talker)

While [MangaDex](https://mangadex.org) is primarily a provider of manga, it also has one of the most in depth databases of manga information (down to the chapter level).

**WARNING**: *MangaDex is missing information from chapters of well known series (Naruto, One Piece, etc.)*

# Manga Updates

**ComicTagger support:** Addon*

Plugin: [MangaUpdates plugin repo](https://github.com/mizaki/mangaupdates_talker)

[Manga Updates](http://mangaupdates.com) (also known as [Baka-Updates](http://www.baka-updates.com/) Manga) is a site dedicated to bringing the manga community (and by extension the manhwa, manhua, etc, communities) the latest scanlation and series information. It was founded in July 2004 and is the sister site of Baka-Updates.

\* ONLY SERIES INFORMATION AVAILABLE

# My Anime List

**ComicTagger support:** TBD

[My Anime List](https://myanimelist.net/) despite the name also has information on manga titles. It allows you to track the anime you have watched and manga you have read.

# AniList

**ComicTagger support:** TBD

[AniList](https://anilist.co/) bills itself as "The next-generation anime platform" where you can "Track, share, and discover your favorite anime and manga with AniList."

# Marvel

**ComicTagger support:** TBD

[Marvel Entertainment, LLC](https://www.marvel.com), a wholly-owned subsidiary of The Walt Disney Company, is one of the world's most prominent character-based entertainment companies, built on a proven library of more than 8,000 characters featured in a variety of media over seventy-five years. Marvel utilizes its character franchises in entertainment, licensing and publishing. For more information visit marvel.com. © 2023 MARVEL

# Anime News Network 

**ComicTagger support:** TBD (Offers a partial API only)

[Anime News Network](https://www.animenewsnetwork.com) was created as a news source that focuses on the medium of Japanese Animation(anime) and Japanese Comics (manga). ANN was founded by [Justin Sevakis](https://www.animenewsnetwork.com/encyclopedia/people.php?id=6794) in July of 1998, and has since lead the online anime news medium with a tradition of strong unbiased coverage of major breaking news. With in-depth coverage, analysis and commentary to provide insight into the world of anime and manga, ANN has been and continues to be the #1 English language source for anime and manga news on the Internet. ANN's goal is to make the latest, most comprehensive Anime news available to new fans and veteran [Otaku](https://www.animenewsnetwork.com/encyclopedia/lexicon.php?id=22) alike.

# Others

If you would like to suggest any other information source, add your request in [Information Sources](https://github.com/comictagger/comictagger/discussions/549)