# Run the server on GitHub Actions

The **Terraria Server** workflow (`.github/workflows/terraria-server.yml`) runs the latest Vanilla
Terraria server (the first version listed in `template/vanilla-versions`, kept up to date by the
daily release check) directly on a GitHub Actions runner. It needs no Docker and no extra secrets.

## Start the server

1. Open the **Actions** tab of the repository, select **Terraria Server** and click
   **Run workflow**.
2. Choose the run options:

   | Option             | Meaning                                            | Default  |
   | ------------------ | -------------------------------------------------- | -------- |
   | `duration_minutes` | Minutes to keep the server online (max 240 = 4 h) | `240`    |
   | `world_name`       | World name, created if it does not exist           | `World`  |
   | `world_size`       | `1` small, `2` medium, `3` large                   | `1`      |
   | `difficulty`       | `0` classic, `1` expert, `2` master, `3` journey   | `0`      |
   | `max_players`      | Maximum number of players                          | `8`      |
   | `port`             | Server port                                        | `7777`   |
   | `seed`             | World seed (empty = random)                        |          |
   | `runner`           | Runner label: `ubuntu-latest` or self-hosted label | `ubuntu-latest` |

3. Click **Run workflow**.

The script (`bin/04-run-on-actions`) sends `save` to the server console every 10 minutes, so at
most 10 minutes of progress are lost even if the run is cancelled. A normal stop always ends with
`save` + `exit`, which writes the world to disk before the server quits.

## Where the data lives

Everything the server produces is kept in the **`server-data/` folder of this repository**:

```
server-data/
├── worlds/           # <world>.wld (+ .wld.bak copies)
├── players/         # player files, if any
├── logs/            # one console log per run
├── banlist.txt
└── serverconfig.txt # regenerated from the run options on every run
```

When the run ends — normally, with an error, or by cancellation — the workflow commits the whole
folder back to the repository (`server: save data from run #N`) and uploads a copy as a build
artifact kept for 90 days, so the next run continues exactly where the last one stopped. Only one
server run is allowed at a time (concurrency group `terraria-server`).

## Server files cache

The unpacked server binaries live in `~/.cache/terraria-server` and are kept between runs with
`actions/cache`, keyed by the version listed in `template/vanilla-versions`. The server zip is
therefore downloaded **once per version**, not once per run. Worst case, GitHub evicts caches
that have not been used for 7 days, and the next run downloads once more. On a self-hosted
runner the directory simply stays on disk, so no download happens at all.

The binaries are deliberately **not** stored inside `server-data/`: that folder is committed to
the repository, and the unpacked Linux server is well over 100 MB — every clone and every
checkout would have to download it, and each new version would add another full copy to the
repo. The cache reaches the same no-re-download goal without bloating the repository.

## Limits

- A GitHub-hosted runner cannot be reached from the internet, so players cannot connect to the
  server while it runs on it. The run is still useful to generate and evolve worlds, validate
  configs and keep data flowing through `server-data/`. To let players connect, run the workflow
  on a **self-hosted** runner with the chosen `port` open on its firewall.
- Long game-server sessions on GitHub-hosted runners are outside what Actions is for (build,
  test, deploy of the project). Keep runs on `ubuntu-latest` short and occasional: use them to
  test that the server boots, that a world generates and saves, and to update `server-data/`.
  For real play sessions, use a self-hosted runner (see below).
- Jobs are killed after 6 hours, so the run time is capped at 240 minutes (4 hours) to leave
  room for the final world save. The cap does not apply to a self-hosted runner, but 4 hours
  remains the default.
- `server-data/` is part of a public repository: anyone can read (and clone) your world.

## Playing on the server (self-hosted runner)

A self-hosted runner runs on your own machine, so players can connect to it:

1. Install the runner on a machine you control (Settings → Actions → Runners → New self-hosted
   runner) and give it a label, e.g. `terraria`.
2. Open the server `port` (default `7777`) in that machine's firewall/router.
3. Run the workflow with `runner` set to `terraria` and share `your-ip:port` with the players.

Everything else (latest version, `server-data/` persistence, saves, final commit) works exactly
the same, and your own hardware has no GitHub-hosted limits.
