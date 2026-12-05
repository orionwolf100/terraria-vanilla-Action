# Apply these changes to nyxthor-dev/terraria

The GitHub integration has no write access to this repository yet (see
"Authorization" at the end), so these files are provided here to be copied into
your repo manually, or pushed by the assistant once access is granted.

## Files

| File in this bundle                              | Destination in the repo                    | Status    |
| ------------------------------------------------ | ------------------------------------------- | --------- |
| `.github/workflows/terraria-server.yml`          | same path                                   | new       |
| `bin/04-run-on-actions`                          | same path (make executable: `chmod +x`)     | new       |
| `docs/run-on-github-actions.md`                 | same path                                   | new       |
| `README.md`                                     | replaces repo root `README.md`              | modified  |
| `AGENTS.md`                                      | replaces repo root `AGENTS.md`              | modified  |
| `template-readme.section.md`                     | insert into `template/readme.template`      | patch     |

The `server-data/` folder does not need to be created by hand: it is created on
the first server run and committed automatically from then on.

## Apply manually (one-time)

From the root of your clone of the repo:

```bash
# copy the new files
mkdir -p .github/workflows docs
cp <path-to-bundle>/.github/workflows/terraria-server.yml .github/workflows/
cp <path-to-bundle>/bin/04-run-on-actions bin/ && chmod +x bin/04-run-on-actions
cp <path-to-bundle>/docs/run-on-github-actions.md docs/
cp <path-to-bundle>/README.md .
cp <path-to-bundle>/AGENTS.md .

# add the section to the readme template so it survives regeneration
# (paste the contents of template-readme.section.md after the
#  "Example Docker Compose file" block, before "### beardedio/terraria:tshock-latest")
$EDITOR template/readme.template

git checkout -b actions-run-server
git add .github bin docs README.md AGENTS.md template/readme.template
git commit -m "Run the Vanilla server on GitHub Actions, data in server-data/"
git push -u origin actions-run-server
```

Then open the PR on GitHub (or push to `main` directly), and enable the
workflow: on GitHub the file appears under **Actions** tab after being on a
branch you merge to `main`. It only starts manually (**Run workflow**).

## Use it

1. Repo → **Actions** → **Terraria Server** → **Run workflow**.
2. Pick minutes to stay online (max 240 = 4 hours), world name, size (1/2/3),
   difficulty (0-3), max players, port, optional seed and runner label
   (`ubuntu-latest` for testing, or a self-hosted runner label so players can
   connect).
3. When the run finishes, all data (worlds, players, banlist,
   `serverconfig.txt`, logs) is committed to the `server-data/` folder of the
   repo, plus uploaded as an artifact backup.

## Authorization (so the assistant can push for you)

The GitHub tool currently gets `403 Resource not accessible by integration`
when writing to `nyxthor-dev/terraria`. To fix it:

1. Open GitHub → **Settings → Applications** (of the account/organization).
2. Find the app used by this assistant's GitHub connection and open its
   **Configure** page.
3. Under **Repository access**, add `nyxthor-dev/terraria` and save.

Once that is done, ask again in this chat and the assistant can push the branch
`actions-run-server` and open the PR for you.
