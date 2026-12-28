# jugularr: plan

One app that replaces Seerr, Sonarr, Radarr and Prowlarr. You search for a movie or show and request it; the app finds a release on NZBGeek, has SABnzbd download it, and files it where Jellyfin, Emby or Plex will find it. SABnzbd and the media server stay.

How the app is built and works is in [ARCHITECTURE.md](../ARCHITECTURE.md).

## Status

| Step | Done when | State |
|---|---|---|
| 1. Release parser and ranking | It passes a large table of real release names | Done |
| 2. Config, database and API clients | Each client passes stubbed tests and one live call | Written; NZBGeek works for real, TMDB waits for a token (see below) |
| 3. One movie from the command line | It appears in Jellyfin, even if the app is killed midway | Done with stand-ins for TMDB, NZBGeek and Usenet; not yet with the real ones |
| 4. TV | Single episodes, season packs and newly aired episodes work | Done with the same stand-ins; not yet with the real ones |
| 5. Web UI | You can search, request, see status, retry and pick a release by hand | Done with the same stand-ins |
| 6. Migration | The Sonarr and Radarr libraries are imported and nothing downloads twice | Done with real Radarr and Sonarr and a stand-in TMDB; not yet with your libraries |
| 7. Releases | A version tag makes GitHub build, test and publish programs for each platform | Done: 0.1.0 was published on 2026-12-27 |

The app uses its own SABnzbd category, so it can run beside the current stack until step 6.

## Unfinished: trying it with real accounts

Put off on 2026-12-27; development goes on with stand-ins. Until these are done, nothing has been downloaded for real, and titles can't be searched for.

- [x] NZBGeek: paid plan, and `NZBGEEK_KEY` in `.envrc`
- [ ] TMDB: a free account, then `TMDB_TOKEN`. It is the long "API Read Access Token" under Settings > API, not the short key.
- [ ] SABnzbd: a category called `jugularr`, then `SABNZBD_URL` and `SABNZBD_KEY`
- [ ] A media server: `JELLYFIN_URL` and `JELLYFIN_KEY`, or the same for Emby or Plex
- [ ] The library folders: `MOVIES_DIR` and `SHOWS_DIR`
- [ ] `jugularr check` passes
- [ ] One movie and one show arrive in the media server
- [ ] See how often TMDB numbers episodes differently from release names. The Office, season 4, is a likely case.
- [ ] See that posters load on the web page
- [ ] Radarr and Sonarr: `RADARR_URL`, `RADARR_KEY`, `SONARR_URL` and `SONARR_KEY`; then read what `jugularr migrate` prints before running it with `--yes`
- [ ] Clicking through the web page failed in the demo of 2026-12-27, cause unknown. It worked in Chromium, and the demo's log showed no search from the browser that failed.

## Step 7: releases built by GitHub

`.github/workflows/release.yml` runs only when a version tag such as `v0.1.0` is pushed. It checks, builds and packs the program for Linux x86-64, Linux arm64 and macOS arm64. Each is tried before it is packed: it has to give its version, reach TMDB over HTTPS and serve its web page. Then it publishes them with a `SHA256SUMS.txt`. Ordinary pushes only run the checks, on Linux and macOS (`ci.yml`).

- [x] Publish the first release: 0.1.0, on 2026-12-27
- [x] 0.2.0, on 2026-12-28: Emby and Plex, and the new home page
- [x] A license: AGPL-3.0-only, chosen on 2026-12-27
- [ ] Decide whether to publish a container image too, since jugularr is meant to run in Docker.

**No Windows.** Blood's support for it is experimental. Of our 98 tests 3 failed there on 2026-12-27: moving a file into the library, paths with backslashes, and one database connection not seeing what another had written. The last could lose track of downloads.

The Linux programs are built on Ubuntu 22.04, so that they run on glibc 2.34 and newer, and for any processor of their kind. Blood's default needs AVX2 or Armv8.2, which many small servers and the Raspberry Pi 4 lack.

## Scope

For one household on a private network, with no user accounts. It runs in Docker on Linux beside SABnzbd.

Not in the first version: anime numbering, daily shows, torrents, more than one indexer, automatic quality upgrades.

## Risks

- **Blood's TLS is unaudited**, and the TMDB and NZBGeek keys pass through it. Accepted for home use. All requests go through the `http.Client` service, so the transport can be swapped.
- **Episode numbering.** TMDB sometimes numbers episodes differently from release names, which follow TVDB or the original broadcast. A release picked by hand for an episode is filed as that episode, whatever its name says.
- **Size limits are estimates.** A two-hour 1080p movie must be roughly 0.7–19 GB. Tune them against real results.
- **Linux builds** have to happen on Linux, because cross-building from macOS fails at the link step. GitHub does it for each release. The program needs only glibc and `ca-certificates` to run.

## Known gaps

- Some shows are numbered differently on TMDB and in release names, for example when a double episode counts as one or two. Nothing corrects for that by itself yet, so the wrong episode could be filed. What is already in the library can't be replaced from the web page either.
- An episode whose name gives its own year instead of the show's, such as `Breaking.Bad.2010.S03E13`, is refused. There were always others.
- Shows without a TVDB id on TMDB are searched for by name, which has not been tried.
- Files in a pack named by episode only, such as `E03.mkv` or `203.mkv`, are not recognised. Those episodes are then looked for one by one.
- SABnzbd is asked for its last 500 jobs. If more than that finish while jugularr is off, the rest look lost and are downloaded again.
- The web page answers one request at a time, so it waits while TMDB or NZBGeek is slow to answer another.
- A web site that points its own name at this machine's address (DNS rebinding) could use the page from the browser of someone at home. Forms from other sites are refused, but this isn't caught.
- What a finished download holds besides the film, such as a sample, stays in SABnzbd's folder.
- `migrate` takes over from one Radarr and one Sonarr, each with one library folder. Files in a second folder count as missing, so their movies are left out and their episodes skipped.
- Requests still waiting for approval in Seerr aren't taken over.
- Subtitles that come as separate files aren't imported.

## How the media servers were tested

On 2026-12-27 the app ran against real Jellyfin 12.4.0, Emby 4.9.3 and Plex 1.43.6, with a stand-in for SABnzbd that handed over a test clip. Movies and episodes reached all three, into empty libraries and filled ones. A server that was off and a wrong Emby key held nothing up. That Plex had no account linked, so it took any token; one that is refused has only been tried with a made-up answer.

## How step 1 was tested

1,986 names from a public release index were parsed and compared with guessit, another parser; the differences were skimmed by hand, not all checked. That found two serious bugs, both fixed: a French dub passed as English, and `EP04` was read as a movie. The parser also survives 20,000 random names without a crash.

## How step 2 was tested

SABnzbd 5.2.0 and Jellyfin 12.4.0 were run for real, on their own, with throwaway keys. The app added jobs to SABnzbd, read back queued and failed ones, and announced a path to Jellyfin. A job that SABnzbd *completes* has only been tested with a made-up reply. TMDB and NZBGeek were reached with wrong keys, which they refused as expected; their successful replies are stubbed, from TMDB's published API description and the Newznab documentation.

## How step 3 was tested

The real SABnzbd and Jellyfin ran with a fake TMDB, NZBGeek and Usenet server. NZBGeek's best-ranked release had all its articles missing, so the app had to give up on it and take the next.

The app was killed with `kill -9` at random moments, 40 to 200 times per movie, until the movie was in. 27 such runs, 26 of them with the library on a separate disk, each ended with one download per release and one intact film. That showed one fault, now fixed: a kill in the middle of a copy left the hidden partial file behind.

## What the real NZBGeek taught us

Four movies and four shows were searched for, and one NZB was fetched to check its address. Nothing was downloaded from Usenet.

- Grabs and password flags are only sent when asked for with `extended=1`. A password of `-1` means not known.
- A season can have over a thousand results, with the few packs scattered among the episodes, so all pages are read. It claims to send at most 100 at a time, but sends the 500 we ask for.
- Its limit codes (429, 500 and 501) are still unconfirmed.

## How step 4 was tested

The same setup as step 3, with a show: a season pack that lacked an episode, that episode first as a dead release and then a good one with a scrambled file name, a file holding two episodes, and an episode airing the next day. The app was killed 24 times on the way. Every episode ended up in Jellyfin under its own number, each file matched its original, and no release was fetched twice.

The clock was then moved on: the last episode aired and a new season appeared on TMDB. Both were found and filed without asking again.

That showed one fault, now fixed: SABnzbd reports a job as completed a moment before it says where the files are.

## How step 5 was tested

The same stand-ins, with the page used over HTTP and in a headless browser: every page in light, dark and at phone width, and the page keeping itself up to date during a download.

After the redesign of 2026-12-27, which is dark only, the same was done again in headless Chromium: every page viewed, eleven widths from 320 to 2400 px measured for sideways scrolling, and a click through asking for a season, folding seasons and removing a movie. Posters came from the stand-in.

Then the page was loaded and asked for things as fast as it would go, about 2,600 requests, while the app was killed at random moments. Everything arrived whole and no release was fetched twice. A few requests failed, which led to a fault: on a brand new database the page and the worker could both try to create the tables. After the fix, 196,000 loads over 40 new databases had no errors.

With 1,000 shows of 40 episodes, the front page takes 50 ms.

## How step 6 was tested

Radarr 7.1.2 and Sonarr 4.0.20 ran for real, with real details of three movies and two shows and made-up video files. TMDB was a stand-in that counted one show's hour-long episodes once, 14 in season 4 where Sonarr has 19, and gave the other's dates a day earlier. Every file was matched to its own episode. A file with two episodes counted for both, and what was missing or left out on purpose came out so.

The migration was killed 80 times at random moments. Each title was saved whole or not at all, and running it again always gave the same result. Wrong keys, wrong folders, a missing file and a running `jugularr` were each refused or reported, with nothing saved wrongly.

A library of 3,000 movies showed one fault, now fixed: Radarr's answer was larger than the HTTP client accepts by default.
