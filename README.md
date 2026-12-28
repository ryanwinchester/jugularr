<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/logo/wordmark-dark.svg">
  <img alt="jugularr" src="docs/logo/wordmark-light.svg" width="400">
</picture>

One app in place of Seerr, Sonarr, Radarr and Prowlarr, written in [Blood](https://github.com/anomalyco/blood).

> [!WARNING]
> Early and unfinished. It has been tested with stand-ins for TMDB and Usenet, not yet with the real ones. See the [plan](docs/plan.md).

Request a movie or show, and jugularr finds a release on NZBGeek, has SABnzbd download it, and files it where Jellyfin, Emby or Plex finds it.

## Set up

You need SABnzbd, a TMDB token, an NZBGeek key, and Jellyfin, Emby or Plex. You can use more than one of those at once.

1. In SABnzbd, add a category called `jugularr`. If you reach SABnzbd by a host name, add that name to `host_whitelist` under Config > Special.
2. Copy `.env.example` to `.env` and fill it in.
3. Put the program beside it. Either unpack one from [Releases](https://github.com/ryanwinchester/jugularr/releases), or build it with [Blood](https://github.com/anomalyco/blood) 0.0.25: `blood build jugularr.main -o jugularr`.
4. Let it try everything it depends on: `./jugularr check`

The released programs run on:

- Linux with glibc 2.34 or newer, such as Debian 12 or Ubuntu 22.04, on x86-64 or arm64. A minimal system also needs the `ca-certificates` package.
- macOS 15 or newer on Apple silicon. They aren't signed, so after a download with a browser, run `xattr -d com.apple.quarantine jugularr` once.

There is none for Windows. The Linux one runs there in Docker or WSL.

## Use

```sh
./jugularr run
```

Then open http://localhost:7979 to search, ask for things and see how they are doing. `PORT` changes the address. `run` also does the searching, downloading and importing, so leave it on.

The same from the command line:

```sh
./jugularr search wings          # find a title and its id
./jugularr request movie 28966   # add a movie
./jugularr request show 5908     # add a show, with the seasons still to come
./jugularr request show 5908 2   # or only some seasons
./jugularr status                # see how each request is doing
```

There are no user accounts: anyone who can reach the port can use it. Keep it on a private network.

### Coming from Radarr and Sonarr

`migrate` takes over what they hold: the files you have, what is still missing, and what you left out on purpose. It only reads from them and never touches a file.

1. Set `MOVIES_DIR` and `SHOWS_DIR` to the folders they use as root folders, and fill in `RADARR_URL`, `RADARR_KEY`, `SONARR_URL` and `SONARR_KEY`.
2. `./jugularr migrate` shows what each title would become. Nothing is saved.
3. `./jugularr migrate --yes` saves it. It can be stopped and run again.
4. Turn off Radarr and Sonarr, then start `./jugularr run`. With both on, everything missing is downloaded twice.

## Work on it

`./scripts/check` runs every check, and GitHub runs it on every push. [ARCHITECTURE.md](ARCHITECTURE.md) explains the code, and [AGENTS.md](AGENTS.md) has the rules.

To release, put the new version in `src/package.blood` and in `src/app/main.blood`, commit, and push a tag for it, such as `v0.1.0`. GitHub builds, tries and publishes the programs. `./scripts/package` does the same here for one platform, without publishing.

## License

Copyright (C) 2026 Ryan Winchester

jugularr is free software under the [GNU Affero General Public License, version 3](LICENSE) (AGPL-3.0-only). It comes with no warranty. If you share a changed version, or let others use one over a network, you have to offer them its source too.

The source is at <https://github.com/ryanwinchester/jugularr>. The released programs also hold code from [Blood](https://github.com/anomalyco/blood); its license and notices are in `blood-notices`. The web page is set in [Figtree](https://github.com/erikdkennedy/figtree), under the [SIL Open Font License](docs/licenses/figtree.txt).
