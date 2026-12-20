# Speckworks grotto

A single-file landing page for the portfolio. `index.html` holds everything. Three.js and the two fonts load from jsDelivr at pinned versions, so there is no build step.

## Put it on GitHub Pages

1. Create a repo. Naming it `speckworks.github.io` puts the page at https://speckworks.github.io/. Any other name puts it at https://speckworks.github.io/REPO-NAME/.
2. Add `index.html` and `README.md` to the repo's main branch.
3. In the repo, open Settings, then Pages, and set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Wait a minute or two, then open the address above.

## Hatching an egg later

When Crate Dig or the Subway Visualizer has a live address:

1. In `index.html`, find the `PROJECTS` object in the script and set that project's `url`.
2. In the nav near the top of the body, change that project's `<button>` into an `<a href="..." target="_blank" rel="noopener">` like the three live ones, and change its small label from "still in the egg" to "live".
3. In the script, that organism will keep its egg look. Swapping the egg for a hatched creature is a separate piece of work.

## Notes

- Links open in a new tab so the grotto stays open behind them.
- Every project is also a real link in the row along the bottom, so keyboard users, screen readers, and anyone whose browser cannot run 3D can still reach everything.
- Sound is off until the visitor turns it on.
- Adding `?still=9` to the address renders one fixed frame without animating. It exists for screenshots and testing.
