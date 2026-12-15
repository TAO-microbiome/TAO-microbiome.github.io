# TAO project website

A lightweight Jekyll site adapted from the supplied Kangsoo-Homepage archive. The custom `researcher.html` layout, navigation data structure, stylesheet pattern and `papers.yml`/`papers.html` pattern are retained and redesigned. No personal CV, publication data, sample papers, tracking scripts or unrelated Academic Pages assets are included. Original MIT license retained.

## Deploy on GitHub Pages

1. Create a public repository (for example `tao-research.github.io` under an organization, or `TAO` under an existing account).
2. Extract this ZIP and upload the **contents** of the archive directly to the repository root (including `_config.yml`, `_data`, `_pages`, `_includes`, `_layouts`, `assets` and `index.html`). Do not place the files in an extra parent directory.
3. Edit `_config.yml`:
   - Organization/user site: `url: "https://YOUR-ORG.github.io"`, `baseurl: ""`.
   - Project site: `url: "https://YOUR-ACCOUNT.github.io"`, `baseurl: "/TAO"` (replace TAO with the exact repository name, including case).
4. In Settings → Pages, select **Deploy from a branch**, `main`, `/ (root)`, and Save. Check the Actions tab for the build result. Do not add a `.nojekyll` file; this source requires Jekyll.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Edit content

| File | Purpose |
|---|---|
| `index.html` | Home text and section order |
| `_data/navigation.yml` | Six main navigation labels/URLs |
| `_data/project.yml` | Partner/funder names and links |
| `_data/objectives.yml` | Three scientific objectives |
| `_data/work_packages.yml` | WP0–WP4 |
| `_data/team.yml` | Researcher cards and coordinator contacts |
| `_data/papers.yml` | Project publications only |
| `_data/resources.yml` | Datasets, code and software |
| `_data/news.yml` | News and events |
| `_data/positions.yml` | Job advertisements |
| `_pages/*.html` | Page content and layout |
| `assets/css/researcher.css` | Visual design, colors and responsive layout |

Publication example (replace the empty `[]` with entries when available):

```yaml
- Title: "Paper title"
  Authors: "Author 1, Author 2"
  Publication: "Conference or journal"
  Year: 2027
  link: "https://doi.org/..."
  code: "https://github.com/..."
```

Team photos: add an approved image to `assets/images/team/`, then add `image: "/assets/images/team/name.jpg"` to the relevant team entry. Otherwise initials display automatically. Add `coordinator: true` only for scientific co-coordinators. To add news, use a unique `id`, quoted ISO `date`, `display_date`, category `News` or `Events`, `title`, `summary` and `status` (`Past` or `Planned`). Optional `url` points to a public announcement. Home shows three entries ordered by date, including planned events.

Position example (replace empty `[]`):

```yaml
- title: "Research engineer — Gut Digital Twin"
  type: "Research engineer"
  status: "Open"
  location: "Strasbourg, France"
  duration: "12 months"
  description: "Approved description of the role."
  url: "https://official-recruitment-link.example/"
```

## Local Jekyll preview

Install Ruby, Bundler and the required gems, then run `bundle install` and `bundle exec jekyll serve`. Visit the local URL printed by Jekyll. For a project-subpath configuration, use the displayed subpath or run `bundle exec jekyll serve --baseurl ""` locally.

## Before publishing

- Confirm the official project title/acronym, the current consortium roster and name romanizations. The work package titles and leads reflect the original English proposal; confirm updated responsibilities before public release. The French team has additional members whose names were not established in the provided materials.
- Confirm public release of contact details, kickoff and planned visit announcements. Coordinator emails come from public institutional profiles: https://www.lix.polytechnique.fr/~catuscia/ and https://snu.elsevierpure.com/en/persons/hyun-ju-you/ .
- Official logos/photos are not included; the TAO mark and network graphic are original illustrative drafts. Replace with approved branding if desired.
- The publications and vacancies lists are intentionally empty. The HMP2 reference is external, not a TAO dataset. Verify external access conditions and links before release.
- Keep sensitive participant data, internal meeting notes, private proposals and unreleased research in non-public repositories. Do not publish patient-level data here.
- Design reference: https://elsa-ai.eu/ (section-based academic project layout; not a copy of the ELSA theme, fonts, or assets).

## Validation notes

A static preview was rendered from the templates using an equivalent local template renderer. All six pages were checked in Chromium at 1440 px and 390 px widths for layout overflow, page headings, navigation state, internal link targets and the news filter. The Jekyll gem was not installed in the working environment, so a native Jekyll build and real GitHub deployment have not yet been verified. Check the first Pages build in GitHub Actions before announcing the site.
