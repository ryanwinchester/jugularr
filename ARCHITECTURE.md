# Architecture

One program. `jugularr run` is a worker and a web page side by side. The worker loops: it settles open downloads, looks up titles whose turn it is on TMDB, searches for what is due, and sleeps. The page and the other commands read or add to the same SQLite database.

## Layers

`src/` is one package in four layers. Each may use only itself and the layers to its left:

```
core  <  clients  <  library  <  app
```

| Layer | Holds |
|---|---|
| `src/core/` | What needs no other program: `Title`, the release-name parser, the ranking, and settings |
| `src/clients/` | One file per service, and `api.blood`, which turns every failure into an error without keys |
| `src/library/` | `store.blood`, the database, `files.blood`, the library on disk, and `numbering.blood`, which finds Sonarr's episodes among TMDB's |
| `src/app/` | `pipeline.blood`, which moves items along, `refresh.blood`, which keeps up with TMDB, `migrate.blood`, which takes over from Radarr and Sonarr, the other commands, and the web page: `web.blood` (addresses), `pages.blood` (HTML), `assets.blood` (style, script, icon and logo) and `figtree.blood` (the font) |

`blood check` lets a layer use a later one, so `scripts/check` looks at the order itself. Tests sit beside what they test as `*_tests.blood`; they are a batch of their own, may use any layer, and share `src/fixtures.blood`.

## How it works

Movies and episodes are both *items* and share one pipeline.

```
waiting for release → wanted → grabbed → downloading → importing → in library
```

1. **Request.** Search TMDB and pick a movie, or a show and its seasons. A show asked for in full gets its later seasons too, but never the specials unless they are named. Shows, and movies that aren't out, are looked up again every day.
2. **Search.** Ask NZBGeek for each wanted item, with growing delays between tries to save API calls. Movies are searched by `imdbid`, episodes by `tvdbid`, `season` and `ep`.
3. **Choose.** Parse the release names, refuse bad matches, and rank the rest.
4. **Download.** Send the best release to SABnzbd. If it fails, never try that release again and take the next one.
5. **Import.** Move the file to its place in the library, then tell each media server.

### Seasons and episodes

- A season is searched for as a pack first if all of it has aired and we lack at least half. Otherwise, or if there is no pack, each episode is searched for by itself. A pack is also considered once an episode has gone unfound three times.
- One download can cover many items: a pack, or a file with two episodes. All are claimed together.
- On import each video is matched to its episode by its name, or by its folder's. A scrambled name is accepted only when the download was for a single episode. What a pack lacks goes back to *wanted*.
- An episode is searched for hourly until four days after its date, because dates give neither the hour nor the time zone. After that the wait doubles, up to a day.

### Choosing a release

`release.blood` turns a name into facts and `rank.blood` judges them against the request.

- 1080p first, then 720p. 4K is never grabbed automatically.
- Refused: wrong title, year or episode; cinema copies; disc images; 3D; burned-in subtitles; password-protected archives; Dolby Vision with no HDR10 fallback; sizes that don't suit the running time.
- A dub is refused unless the original audio is there too, and even then it ranks below a plain release of the same resolution.
- A movie release must name its year, because remakes share titles.

Refused releases keep their reason, so they can still be picked by hand.

### The web page

- Plain HTML made on the server. The script only keeps the page up to date; everything works without it.
- It is dark only, and has a layout for phones and small tablets, up to 900 px wide. The script keeps seasons folded or unfolded as you left them.
- Blood can't pack files into a program, so the font is Base64 text in `figtree.blood`.
- `pkg/html` silently leaves out markup put inside an `<svg>`. Values in attributes are fine, so draw with one `<path>`. Inline `style` is blocked by the page's own policy.
- **Only the worker talks to SABnzbd.** Picking a release saves a download, which the worker sends within seconds. If both sent, a release could go twice.
- What keeps the worker from its work, such as SABnzbd being down or a refused key, is saved as *trouble* and shown on the page until it is over.
- "Search again now" gives failed releases another chance. "Remove" forgets a title but leaves its files.
- There are no accounts, so forms sent from other sites are refused by their `Origin`. Names from outside are escaped by `pkg/html`, and the page may only load its own script.
- If the worker or the page ends, so does the other, and the process with them.

### Taking over from Radarr and Sonarr

- **The danger is downloading what is already there.** Sonarr numbers episodes by TVDB and we by TMDB, so the same number can mean another episode. Where a season's numbers and dates disagree, `numbering.blood` goes by air date, allowing for a day's difference and for double episodes counted as one or two.
- What stays unclear is *skipped* and printed, never looked for. So is what Sonarr had but wasn't looking for, and anything whose file is missing.
- A skipped item waits until someone asks for its season or picks a release for it.
- It needs the lock that `run` holds, and each title is saved in one transaction with all its marks. Otherwise the worker could start on a season before we knew which of it was there.
- It refuses to save while Radarr or Sonarr is downloading, or if none of their files are where our settings say.

### Library layout

```
Movies/Wings (1927) [tmdbid-28966]/Wings (1927) [tmdbid-28966].mkv
Shows/Man with a Camera (1958) [tmdbid-5908]/Season 02/Man with a Camera (1958) S02E03.mkv
Shows/Man with a Camera (1958) [tmdbid-5908]/Season 02/Man with a Camera (1958) S02E09-E10.mkv
```

A show that already has files keeps its folder, and a season its own, whatever they are called. A media server would show a second folder as a second show.

With a Plex set up, new folders end in `{tmdb-28966}`, because Plex ignores the other tag. Jellyfin and Emby read both. If a title's folder is there with the other tag, that one is used.

## Rules the code keeps

- **A restart is always safe.** A download is saved before it is sent, then matched against SABnzbd's queue and history at startup. This matters more than usual here, because a Blood runtime trap ends the whole process.
- **An import never overwrites or loses a file.** Rename when source and library share a filesystem; otherwise copy under a hidden name, sync to disk, give it its real name, then delete the source. The source and target are saved first, so a restart knows how far it got. If the target is taken, the file is filed beside it as ` - 2`.
- **Keys never reach logs or the database.** NZBGeek and SABnzbd take their key in the URL, and `http.ClientError` carries the URL, so client errors are translated before they leave the client. NZB links contain the key too, so only the release's id is stored.
- **An HTTP 200 can be an error.** NZBGeek reports errors that way, so clients check the body.
- **Text from outside is hostile.** Release names, API replies and file names go through operations that fail rather than trap.

## External services

| Service | Used for | Key travels in |
|---|---|---|
| TMDB | Search, titles and aliases, years, release and air dates, IMDb and TVDB ids | `Authorization` header |
| NZBGeek | Finding releases | URL |
| SABnzbd | Downloading; `storage` in its history is the finished path | URL |
| Radarr, Sonarr | Reading what they hold, for `migrate` only | `X-Api-Key` header |
| Jellyfin, Emby | `POST /Library/Media/Updated` after an import, or `/Library/Refresh` if that library is still empty | `Authorization` header |
| Plex | `GET /library/sections/ID/refresh?path=` after an import | `X-Plex-Token` header |

Two SABnzbd settings matter. It needs a `jugularr` category, because it files jobs under the default one without a word when a category is missing. And it answers 403 to host names it doesn't know, so `http://sabnzbd:8080` has to be added to `host_whitelist` under Config > Special.

SABnzbd reports paths as it sees them. When it runs in a container those differ from ours, so the config maps one folder to the other.

Any mix of the media servers can be set up. If one is down, that is shown as trouble and holds nothing up. If one sees the library under other paths, settings such as `PLEX_MOVIES_DIR` give them.

They answer success to news they then ignore, so these rules come from trying them:

- **Folders only.** Plex does nothing for the path of a file.
- **An empty library.** Jellyfin and Plex ignore news of any folder in it, hence a full scan for the first film. Emby takes the news.
- **Plex drops a full scan while another is running**, but lets one of a folder wait its turn. So an empty library gets both.
- Plex acts within seconds, Jellyfin and Emby in one to two minutes.

Keys live in a git-ignored `.env`; `.env.example` lists them.
