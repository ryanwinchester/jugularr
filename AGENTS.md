# jugularr: rules for agents

Finds, downloads and files movies and shows for Jellyfin, in place of Seerr, Sonarr, Radarr and Prowlarr. Written in Blood `0.0.25`, pinned in `workspace.blood`.

- **Map:** [ARCHITECTURE.md](ARCHITECTURE.md). Read it before moving code between folders, or touching the pipeline or an import.
- **Status and known gaps:** [docs/plan.md](docs/plan.md).
- **Language:** `blood guide` for syntax and laws, `blood guide std` for typed stdlib signatures, `blood guide list` for all topics.

## The gate

`./scripts/check` must exit 0 before work is done. While iterating, `blood test` is enough. Both sync files from disk. Build with `blood build jugularr.main -o jugularr`, or run with `blood run jugularr.main -- status`.

- **Layers.** `core < clients < library < app`. Code that a lower layer needs moves down; nothing imports up.
- **Lint is clean.** Only `unwired_export` is let through, for a client function whose caller isn't written yet.
- **Tests use no network.** Services are stubbed with `http.Client.Stub`. Files go in `std.sys.MemFs` or a `TempDir`.

## Layout

- Folders group by capability. No `util/`, `misc/`, `helpers/` or `common/`, and no `foo/foo.blood`.
- Every file starts with a `///` line saying what it is for.
- Tests are named `*_tests.blood`, sit beside the file they test in the same namespace, and export nothing. What several folders share goes in `src/fixtures.blood`.
- Every item says `pub` or `priv`, and so does every field of a `pub` type.

## Rules that are easy to break

- **Keys.** NZBGeek and SABnzbd take theirs in the URL. Never print, store or put in an error a URL or an `http.ClientError`.
- **Restarts.** The app may be killed between any two lines of `pipeline.blood`. Save what is about to happen before doing it, and add a test that stops there.
- **Files.** Never overwrite one in the library, and never delete a source before its copy has reached the disk.
