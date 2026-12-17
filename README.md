# Fairfruit TV

This repo builds the personal site at [fairfruit.tv](https://fairfruit.tv) and the copy at [fairfruit.nekoweb.org](https://fairfruit.nekoweb.org). SvelteKit renders the static site, and the posts page loads the `fairfruit.tv` Bluesky feed in the browser.

## Work on the site

Install Bun, then run these commands from the repo root. Edit pages in `src/routes/` and put static files in `static/`.

| Command | What it does |
|---|---|
| `bun install --frozen-lockfile` | Installs dependencies using `bun.lock`. |
| `bun run dev` | Starts the local dev server. |
| `bun test` | Runs the tests, including archive and filter tests. |
| `bun run check` | Runs the Svelte checks. |
| `bun run build` | Builds the site into `./build/`. |
| `bun run preview` | Serves the result after a build. |

If `/posts/` fails to load, check the browser's request to the public Bluesky API. The rest of the site does not need that feed. The archive can show posts before the total page count is known. [bsky.js](src/lib/features/bsky.js) holds the archive limits and cache settings.

## Publish the site

The [Forgejo deployment workflow](.forgejo/workflows/deploy.yml) runs on pushes to `main` and can also be started manually. It tests and builds the site, updates `gh-pages` for the GitHub mirror and uploads the same output to Nekoweb. The Pages domain comes from [static/CNAME](static/CNAME). Both sites receive only `./build/`, which does not include the source README.

A failed publish step shows which destination to check in the workflow log. The Nekoweb upload uses `NEKOWEB_API_KEY` and `NEKOWEB_ENCRYPTION_KEY` from the Forgejo Actions secrets.

The site started from the [Minimal Pastel](https://github.com/MichaelBarney/LinkFree/tree/master/Templates/Minimal%20Pastel) template.
