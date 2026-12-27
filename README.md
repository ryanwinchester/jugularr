<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo/wordmark-dark.svg">
    <img alt="jugularr" src="docs/logo/wordmark-light.svg" width="400">
  </picture>

One app in place of Seerr, Sonarr, Radarr and Prowlarr, written in [Blood](https://github.com/anomalyco/blood).

</div>

> [!WARNING]
> Early and unfinished. It has been tested with stand-ins for TMDB and Usenet, not yet with the real ones. See the [plan](docs/plan.md).

Request a movie or show, and jugularr finds a release on NZBGeek, has SABnzbd download it, and files it where Jellyfin finds it.

## Set up

You need [Blood](https://github.com/anomalyco/blood) 0.0.25, SABnzbd, Jellyfin, a TMDB token and an NZBGeek key.

1. In SABnzbd, add a category called `jugularr`. If you reach SABnzbd by a host name, add that name to `host_whitelist` under Config > Special.
2. Copy `.env.example` to `.env` and fill it in.
3. Build it, and let it try everything it depends on:

```sh
blood build jugularr.main -o jugularr
./jugularr check
```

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

`./scripts/check` runs every check. [ARCHITECTURE.md](ARCHITECTURE.md) explains the code, and [AGENTS.md](AGENTS.md) has the rules.
