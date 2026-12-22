# Recipe site

<!-- FICTIONAL EXAMPLE. Loza, the project, and every detail here are made up to show a filled-in project file. Delete this file when you set up your own memory. -->

- **Slug:** recipe-site
- **Status:** active
- **Last updated:** 2026-01-15 by claude

## Goal

A small website where visitors can browse about 50 family recipes and search them by ingredient. Works well on phones.

## Current state

Home page, recipe page, and layout are done and live on the test link. Search by ingredient is designed but not built.

## Decisions

- 2026-01-12: Plain HTML, CSS, and a little JavaScript, no framework, because the site is small and must load fast.
- 2026-01-14: Recipes stored as one JSON file, because there are fewer than 100 and they rarely change.
- 2026-01-15: Search runs in the browser over the JSON file. No server search needed at this size.

## Next step

Build the ingredient search box on the home page, following the design in the 2026-01-15 summary.

## Open questions

- Should recipes show cooking time? Waiting on Loza.

## Where things are

- Code: private GitHub repo `recipe-site`.
- Recipe data: `data/recipes.json` in that repo.
