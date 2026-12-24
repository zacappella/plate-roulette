# Plate Roulette

A meal idea randomizer. Pick breakfast, lunch, dinner or snacks, press **Shuffle**, and get a high-protein, high-fiber meal with a full recipe and shopping list.

Each meal combines a base recipe, a flavor pack, a protein and a serving style. Keep the parts you like and reshuffle the rest, filter out proteins or flavors, or add your own meals to the rotation.

Press **Add to this week** to save a meal you've chosen. The This week list reopens each recipe and copies one shopping list for all of them, grouped by meal.

## Run it

Everything is in `index.html`. There is nothing to install or build: open the file in a browser.

## Inside Claude and outside it

This was built as a Claude artifact, and two features depend on running there:

| Feature | In Claude | Standalone |
| --- | --- | --- |
| Your own meals and This week | Saved to your Claude account | Saved in the browser (`localStorage`) |
| "Fill in the rest with Claude" | Available | Hidden; enter recipes by hand |

The artifact uses the `db`, `user` and `sample` capabilities.

## Allergies

The built-in recipes are written without tree nuts or coconut, but several use peanuts, and packaged ingredients may contain traces of nuts. Always check labels. Nutrition and cost figures are rough estimates.
