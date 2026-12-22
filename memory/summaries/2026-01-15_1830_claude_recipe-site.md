# Recipe site - session summary

<!-- FICTIONAL EXAMPLE. Made up to show a filled-in summary. Delete this file when you set up your own memory. -->

- **Date and time:** 2026-01-15 18:30
- **Tool:** claude
- **Project:** recipe-site

## What was done

- Designed the ingredient search: one text box above the recipe list; typing filters the list as you type.
- Matching rule: a recipe matches if every word typed appears in its ingredient list. Case and extra spaces are ignored.
- Wrote the empty-result message: "No recipes with those ingredients yet."

## Decisions made

- Search runs in the browser over `data/recipes.json`, because there are only about 50 recipes.
- No autocomplete for now, to keep the first version simple.

## What didn't work

- Tried matching any one of the typed words. Too many results for common words like "salt", so switched to matching all words.

## Next step

Build the search box in `index.html` and the filter function in `js/search.js`, following the rules above. Test with "egg tomato".

## Open questions

- Show cooking time on recipe cards? Waiting on Loza.
