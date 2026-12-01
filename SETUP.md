# Putting this site online (GitHub Pages, free)

1. **Create a repository** on GitHub named exactly `USERNAME.github.io`
   (replace USERNAME with your GitHub username). Make it public.
2. **Edit one line** in `_config.yml`: `url: https://USERNAME.github.io`
   (use your username).
3. **Upload these files** to the repository (drag-and-drop on github.com,
   or `git init && git add . && git commit -m "Initial site" && git branch -M main && git remote add origin https://github.com/USERNAME/USERNAME.github.io.git && git push -u origin main`).
4. **Allow the build to publish**: repository → Settings → Actions → General →
   Workflow permissions → "Read and write permissions" → Save.
5. Wait for the "Deploy site" action to finish (Actions tab, about 3–5 min).
   It creates a `gh-pages` branch.
6. **Turn on Pages**: Settings → Pages → Source: "Deploy from a branch" →
   Branch: `gh-pages` / `(root)` → Save.
7. After a minute or two your site is live at `https://USERNAME.github.io`.

## Where to edit things

| What | File |
|---|---|
| Bio, homepage | `_pages/about.md` |
| Photo | replace `assets/img/prof_pic.jpg` (square photo works best) |
| Publications | `_bibliography/papers.bib` (plain BibTeX) |
| In-progress manuscripts | bottom of `_pages/publications.md` |
| Talks / service | `_pages/activities.md` |
| Awards | `_pages/awards.md` |
| Teaching | `_pages/teaching.md` |
| News items on homepage | one small file per item in `_news/` |
| Email, GitHub, LinkedIn, Scholar, ORCID icons | `_data/socials.yml` (uncomment and fill in) |
| CV PDF | `assets/pdf/Parvin_Ghaffarzadeh_CV.pdf` |

## Publication extras (in `papers.bib`)

- `selected = {true}` shows the paper on the homepage.
- `preview = {myfig.png}` adds a thumbnail; put the image in `assets/img/publication_preview/`.
- `pdf = {paper.pdf}` (file in `assets/pdf/`), `code = {https://github.com/...}`,
  `arxiv = {2501.01234}`, `html = {url}` and `website = {url}` add buttons.
- `bibtex_show = {true}` adds the "Bib" toggle.

Every push to `main` rebuilds the site automatically.
