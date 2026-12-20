# Workflow
1. `main` always builds and runs.

2. Before you start, download the latest version:

   ```bash
   git pull
   ```

3. Commit and push to `main`:

   ```bash
   git add <files>
   git commit -m "<what changed>"
   git push
   ```

   Write the message like a title: what changed, in a few words.

4. Before pushing, check that the Debug and Release builds both compile and run without errors. Every push also builds all three platforms on GitHub (see `docs/setup.md`).

5. Exported OBJ files and `assets/materials/palette.json` are not in git: run the Blender export after any model or palette change (see `docs/setup.md`).

6. `main` can't be deleted or force-pushed; a repository ruleset blocks both.

For a larger experiment, a branch is still useful: `git switch -c <branch-name>`, then merge it into `main` when it works.
