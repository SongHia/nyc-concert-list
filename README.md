# nyc-concert-list
Dynamic tracker of upcoming and nearby shows.

A page of upcoming concerts in New York City and Jersey City. Netlify publishes the `site` folder on every push to `main`; there is no build command.

- `site/index.html`: the page. Edit it here.
- `site/shows.json`: the shows, replaced by each list update. Edits made here by hand are overwritten.
- `netlify.toml`: publish folder and headers, including the one that asks search engines not to list the site.
