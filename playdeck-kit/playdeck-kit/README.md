# PlayDeck website kit

A ready-to-upload game website: 340 free browser games in 9 categories. Every game opens on Poki in a new tab.

## What's inside

| File | What it does |
|---|---|
| `index.html` | The website: search, category tabs, featured row, favorites, recently played, sorting |
| `poki-games.json` | The games list (340 games with title, link, category, tags) |
| `favicon.svg` | Site icon (shows in the browser tab) |
| `site.webmanifest` | Lets phones add the site to the home screen |
| `netlify.toml` | Netlify settings (caching and safety headers) |
| `README.md` | This guide |

Keep all files in the same folder. `index.html` loads `poki-games.json` from next to it.

## Put it online

### Netlify (easiest)
1. Go to https://app.netlify.com and sign in.
2. Choose **Add new site → Deploy manually**.
3. Drag the whole `playdeck-kit` folder onto the page.
4. Netlify gives you a link like `https://your-name.netlify.app`. Done.

To update the site later, open the site in Netlify, go to **Deploys**, and drag the folder in again.

### GitHub Pages
1. Create a new repository and upload all the files.
2. Go to **Settings → Pages**, pick the `main` branch and the root folder, and save.
3. Your site appears at `https://your-username.github.io/repo-name/`.

## Preview on your computer

Double-clicking `index.html` won't load the games, because browsers block local files from reading each other. Either use the **Choose poki-games.json** button the page shows, or run a tiny local server in this folder:

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Rename the site

In `index.html`:
- change `site: 'PlayDeck'` near the top of the `<script>` section
- change the word `PlayDeck` in the logo, the `<title>` and the footer

In `site.webmanifest`, change `name` and `short_name`.

## Add, remove or edit games

Open `poki-games.json` and edit the `games` list. Each game looks like this:

```json
{
  "id": "subway-surfers",
  "title": "Subway Surfers",
  "url": "https://poki.com/en/g/subway-surfers",
  "category": "action",
  "tags": ["running"],
  "featured": true
}
```

- `id`: a unique name with no spaces (use the last part of the game's Poki link)
- `url`: the game's page, `https://poki.com/en/g/` + the id
- `category`: one of `action`, `soccer`, `sports`, `racing`, `io`, `two-player`, `puzzle`, `board`, `simulation`
- `tags`: extra words for search and filtering (optional)
- `featured`: `true` puts the game in the Featured row at the top

Put a comma between games, and none after the last one. To check the file for mistakes, paste it into https://jsonlint.com.

The category tab counts update by themselves. The `count` numbers in the `categories` list are only for reference.

## Good to know
- Games are played on poki.com. Poki doesn't let its games run inside other websites, so PlayDeck links to them instead of embedding them.
- Favorites and Recently played are saved in each visitor's own browser.
- Game names and pages belong to Poki and the game developers.
