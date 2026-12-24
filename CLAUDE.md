# Plate Roulette

A single-page app in `index.html`, with no build step or dependencies to install. It lives in two places:

- **This repo** (`main`) is the source of truth.
- **The Claude app** is a claude.ai artifact, slug `60c41126-a2ac-486e-b51b-b3dd9139abf6`: https://claude.ai/artifact/Cx3epWRQyy8aakxkRhTyFT

They are not linked automatically. When asked to change the app, update both using the steps below.

## Changing the app

1. **Compare first.** Pull `main`, then read the live artifact with the `claude-artifacts` tools and note its version. `read_file` with `paths: ["index.html"]` saves an exact copy to diff against the repo's `index.html`.
   - Same: carry on.
   - Different: someone may have edited the app in a Claude chat, or a repo change was never published. Check the git history to see which, show the user the differences, and bring any app-only edits into the repo before going further. Never overwrite them silently.
2. **Edit** `index.html` in the repo and test it in a browser.
3. **Commit and push**, and get the change onto `main`.
4. **Publish** `main`'s `index.html` to the existing artifact with `publish_files`: pass the slug above and the version from step 1 as `base_version`. Leaving out the slug would create a second app. If it reports a version conflict, go back to step 1.
5. **Verify** that the live file matches `main`.

If the artifact tools aren't available, say that the app was not updated.

## Keep working

- **Saved data:** a person's own meals are stored under `data/users/<id>` in the artifact's database, their This week list under `data/users/<id>/lists/week`, and in `localStorage` under `mealShuffle.*` keys. Renaming these, or changing the shape of a saved meal, can lose people's meals. This week entries point to recipes by their short keys (such as `bowl`, `texmex`, `tacos`), so renaming or removing a key drops those meals from people's weeks.
- **Capabilities:** the artifact uses `db`, `user` and `sample`. Keep them declared when publishing.
- **Standalone use:** the page must also work opened directly in a browser, where `window.claude` doesn't exist.
- **Ingredients:** built-in recipes contain no tree nuts or coconut. Keep it that way, along with the matching rule in the recipe prompt and the `NUT` check.
