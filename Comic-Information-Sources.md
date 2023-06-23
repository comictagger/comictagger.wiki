# Comic Vine

Comic Vine (http://comicvine.com) provides a public interface that ComicTagger can use to acquire tagging information for both "comics" and "manga" down to the issue level. Each user of ComicTagger is recommended to create an account at Comic Vine, and get an "API Key" of their own (at http://comicvine.com/api). The personal key can be added to ComicTagger settings through either the settings dialog, or via the command-line interface.

Though not strictly necessary, if a personal key is not configured, ComicTagger will severely limit the number of connection within a certain time. This is because Comic Vine implements a per-key limit on API access rates. Since the default application key is shared, it may already be exhausted by other users. Therefore, it is highly recommended that a Comic Vine account is created and a person API key used.

# Metron

Metron (http://metron.cloud) provides a public interface that ComicTagger can use to acquire tagging information for "comics" down to the issue level (no "manga" and certain other restrictions, notably 2000 AD). To use the database a user name and password is required. One can be created at https://metron.cloud/accounts/signup/ Once created, enter the details into the settings of the GUI or use the --met-username <username> --metron-key <password> on the command-line.

# Manga Updates

As the name Manga Updates (http://mangaupdates.com) provides a public interface that ComicTagger can use to acquire tagging information for "manga". It requires no credentials for CT to use. It may be the largest information source for manga. It contains information on "adult" manga and although the cover should be censored, it should not be relied on. There are options to filter out "adult" and "doujin" from CT's results.

# Grand Comics Database

# kitsu

# AniList

# MangaDex