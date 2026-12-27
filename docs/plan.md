# jugularr: plan

One app that replaces Seerr, Sonarr, Radarr and Prowlarr. You search for a movie or show and request it; the app finds a release on NZBGeek, has SABnzbd download it, and files it where Jellyfin will find it. SABnzbd and Jellyfin stay.

## Status

| Step | Done when | State |
|---|---|---|
| 1. Release parser and ranking | It passes a large table of real release names | Done |
| 2. Config, database and API clients | Each client passes stubbed tests and one live call | Written; TMDB and NZBGeek still need a live call with real keys (`jugularr check`) |
| 3. One movie from the command line | It appears in Jellyfin, even if the app is killed midway | Done with stand-ins for TMDB, NZBGeek and Usenet; not yet with the real ones |
| 4. TV | Single episodes, season packs and newly aired episodes work | |
| 5. Web UI | You can search, request, see status, retry and pick a release by hand | |
| 6. Migration | The Sonarr and Radarr libraries are imported and nothing downloads twice | |

The app uses its own SABnzbd category, so it can run beside the current stack until step 6.

## Scope

For one household on a private network, with no user accounts. It runs in Docker on Linux beside SABnzbd.

Not in the first version: anime numbering, daily shows, torrents, more than one indexer, automatic quality upgrades.

## How it works

Movies and episodes are both *items* and share one pipeline:

```
waiting for release → wanted → grabbed → downloading → importing → in library
```

1. **Request.** Search TMDB and pick a movie, or a show and its seasons.
2. **Search.** Check NZBGeek's newest posts regularly, and search for older items with growing delays, to save API calls. Movies are searched by `imdbid`, episodes by `tvdbid`, `season` and `ep`.
3. **Choose.** Parse the release names, refuse bad matches, and rank the rest.
4. **Download.** Send the best release to SABnzbd. If it fails, never try that release again and take the next one.
5. **Import.** Move the file to its place in the library, then tell Jellyfin.

A season pack is one download that covers many items. Any episodes missing from it go back to *wanted*.

### Choosing a release

`release.blood` turns a name into facts and `rank.blood` judges them against the request.

- 1080p first, then 720p. 4K is never grabbed automatically.
- Refused: wrong title, year or episode; cinema copies; disc images; 3D; burned-in subtitles; password-protected archives; Dolby Vision with no HDR10 fallback; sizes that don't suit the running time.
- A dub is refused unless the original audio is there too, and even then it ranks below a plain release of the same resolution.
- A movie release must name its year, because remakes share titles.

Refused releases keep their reason, so they can still be picked by hand.

### Library layout

```
Movies/Wings (1927) [tmdbid-28966]/Wings (1927) [tmdbid-28966].mkv
Shows/Man with a Camera (1958) [tmdbid-5908]/Season 02/Man with a Camera (1958) S02E03.mkv
```

## Rules the code keeps

- **A restart is always safe.** A download is saved before it is sent, then matched against SABnzbd's queue and history at startup. This matters more than usual here, because a Blood runtime trap ends the whole process.
- **An import never overwrites or loses a file.** Rename when source and library share a filesystem; otherwise copy under a hidden name, sync to disk, give it its real name, then delete the source. The source and target are saved first, so a restart knows how far it got. If the target is taken, the file is filed beside it as ` - 2`.
- **Keys never reach logs or the database.** NZBGeek and SABnzbd take their key in the URL, and `http.ClientError` carries the URL, so client errors are translated before they leave the client. NZB links contain the key too, so only the release's id is stored.
- **An HTTP 200 can be an error.** NZBGeek reports errors that way, so clients check the body.
- **Text from outside is hostile.** Release names, API replies and file names go through operations that fail rather than trap.
- **The server and the worker live and die together**, under `std.tasks` `all { }`.

## External services

| Service | Used for | Key travels in |
|---|---|---|
| TMDB | Search, titles and aliases, years, release and air dates, IMDb and TVDB ids | `Authorization` header |
| NZBGeek | Finding releases | URL |
| SABnzbd | Downloading; `storage` in its history is the finished path | URL |
| Jellyfin | `POST /Library/Media/Updated` after an import, or `/Library/Refresh` if that library is still empty | `Authorization` header |

Two SABnzbd settings matter. It needs a `jugularr` category, because it files jobs under the default one without a word when a category is missing. And it answers 403 to host names it doesn't know, so `http://sabnzbd:8080` has to be added to `host_whitelist` under Config > Special.

SABnzbd reports paths as it sees them. When it runs in a container those differ from ours, so the config maps one folder to the other.

Jellyfin answers 204 to news about a folder it doesn't know, and does nothing. It doesn't know the folder of a library that is still empty, hence the full scan for the first film. If it sees the library under other paths, `JELLYFIN_MOVIES_DIR` and `JELLYFIN_SHOWS_DIR` give them. News takes it about a minute to act on.

Keys live in a git-ignored `.env`; `.env.example` lists them.

## Risks

- **Blood's TLS is unaudited**, and the TMDB and NZBGeek keys pass through it. Accepted for home use. All requests go through the `http.Client` service, so the transport can be swapped.
- **Episode numbering.** TMDB sometimes numbers episodes differently from release names, which follow TVDB or the original broadcast. Picking a release by hand is the fallback.
- **Size limits are estimates.** A two-hour 1080p movie must be roughly 0.7–19 GB. Tune them against real results.
- **Linux builds** have to happen inside a Linux container, because cross-building from macOS fails at the link step. Tried on arm64 with Ubuntu 24.04: the tests pass, and the program needs only glibc and `ca-certificates` to run.

## Known gaps

- A movie with no release date, or whose date changes, isn't looked up again. Step 4 needs the same for new episodes.
- What a finished download holds besides the film, such as a sample, stays in SABnzbd's folder.
- Subtitles that come as separate files aren't imported.

## How step 1 was tested

1,986 names from a public release index were parsed and compared with guessit, another parser; the differences were skimmed by hand, not all checked. That found two serious bugs, both fixed: a French dub passed as English, and `EP04` was read as a movie. The parser also survives 20,000 random names without a crash.

## How step 2 was tested

SABnzbd 5.2.0 and Jellyfin 12.4.0 were run for real, on their own, with throwaway keys. The app added jobs to SABnzbd, read back queued and failed ones, and announced a path to Jellyfin. A job that SABnzbd *completes* has only been tested with a made-up reply. TMDB and NZBGeek were reached with wrong keys, which they refused as expected; their successful replies are stubbed, from TMDB's published API description and the Newznab documentation.

## How step 3 was tested

The real SABnzbd and Jellyfin ran with a fake TMDB, NZBGeek and Usenet server. NZBGeek's best-ranked release had all its articles missing, so the app had to give up on it and take the next.

The app was killed with `kill -9` at random moments, 40 to 200 times per movie, until the movie was in. 27 such runs, 26 of them with the library on a separate disk, each ended with one download per release and one intact film. That showed one fault, now fixed: a kill in the middle of a copy left the hidden partial file behind.
