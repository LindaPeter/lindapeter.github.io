# belindapeter.github.io

Personal academic website for Belinda Peter, built with [Quarto](https://quarto.org).

## Structure

```
_quarto.yml         Site config (nav, theme, fonts)
index.qmd           Home — headshot, bio, research interests, education
research.qmd        Working papers with expandable abstracts + dashboard link
teaching.qmd        Courses taught + evaluation highlights, links to full teaching record
styles.scss          Color/type tokens layered on the Bootstrap "cosmo" theme
extra.css            Custom layout for the hero, tag chips, paper cards, course cards
files/               Headshot, CV PDF, Teaching Record PDF (linked from the pages)
```

## Editing content

- **Bio, research interests, education** → `index.qmd`
- **Working papers / abstracts / dashboard link** → `research.qmd`
- **Courses and evaluation highlights** → `teaching.qmd`
- **Colors / fonts** → the token comment block at the top of `styles.scss`
- **Swap the CV or teaching record** → replace the file in `files/` (keep the same filename, or update the link in `_quarto.yml` / `teaching.qmd`)

## Preview locally in RStudio

1. Install [Quarto](https://quarto.org/docs/get-started/) (RStudio 2022.07+ bundles it, but grab the latest CLI separately for best results).
2. Unzip this folder anywhere on your machine.
3. Double-click **`belinda-site.Rproj`** — RStudio opens with this folder as the project root.
4. Open the **Build** pane (top right) — because this is a Quarto *website* project, RStudio shows a **Render Website** button there instead of a plain Render button. Click it, or run in the R console:
   ```r
   quarto::quarto_render()
   ```
5. For live-reloading preview while you edit, use the **Terminal** tab in RStudio:
   ```bash
   quarto preview
   ```
   This opens the site in a browser tab and rebuilds automatically as you save changes to any `.qmd`, `.scss`, or `.css` file.
6. Edit `index.qmd`, `research.qmd`, or `teaching.qmd` like any text file — RStudio's source editor handles `.qmd` natively (syntax highlighting, spell check, and inline chunk running if you add R/Python code chunks later).

## Publish to GitHub Pages

**Option A — GitHub Actions (recommended, already set up):**

1. Create a new GitHub repo named `belindapeter.github.io` (or any name — adjust `site-url` in `_quarto.yml` if it's a project page rather than a user page).
2. Push this folder's contents to the `main` branch of that repo.
3. In the repo's **Settings → Pages**, set the source to **Deploy from a branch**, branch `gh-pages`, folder `/ (root)`.
4. The included workflow at `.github/workflows/publish.yml` will render the site and push it to `gh-pages` automatically on every push to `main`. The first run creates the `gh-pages` branch for you.
5. Your site will be live at `https://<username>.github.io` (or `https://<username>.github.io/<repo-name>` for a project page).

**Option B — publish manually from RStudio's Terminal tab:**

```bash
quarto publish gh-pages
```

This renders the site and pushes the output to a `gh-pages` branch directly — no GitHub Actions required. Run it again any time you update content. The first time, it'll ask you to authorize against your GitHub account (opens a browser window).

**Getting this project onto GitHub in the first place**, from RStudio's Terminal tab (or Git pane once initialized):

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<your-username>/belindapeter.github.io.git
git push -u origin main
```

Or, in RStudio: **Tools → Version Control → Project Setup** to initialize Git, then use the **Git** tab (top right) to commit and push once you've created the empty repo on GitHub and added it as a remote.

## Notes

- Fonts (Fraunces, Source Sans 3, IBM Plex Mono) load from Google Fonts at runtime — no local font files to manage.
- The Research page's dashboard link points to the existing Shiny app (`https://belindapeter.shinyapps.io/dashboard/`); swap in new dashboard/plot links as they're built.
- The teaching page's stat callouts (score range, response rate, respondent count) are pulled from the current Teaching Record — update them by hand if a new evaluation cycle changes the numbers.
