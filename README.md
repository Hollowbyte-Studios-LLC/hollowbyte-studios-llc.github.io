# HollowByte Studios LLC Website

Source repository for the official **HollowByte Studios LLC** website, built with [Jekyll](https://jekyllrb.com/) (based on the [al-folio](https://github.com/alshedivat/al-folio) theme) and deployed to GitHub Pages.

- **Live URL:** https://hollowbyte-studios-llc.github.io
- **Support / Contact:** [hollowbytestudiosllc.help@gmail.com](mailto:hollowbytestudiosllc.help@gmail.com)

## Site Structure

| Path                                | Description                                                    |
| ----------------------------------- | -------------------------------------------------------------- |
| `_config.yml`                       | Global Jekyll site settings, plugins, and theme configuration. |
| `_pages/about.md`                   | Home / About page (`/`).                                       |
| `_pages/privacy_policy.md`          | Privacy Policy for WordFlurry (`/privacy-policy/`).            |
| `_pages/terms_of_service.md`        | Terms of Service for WordFlurry (`/terms-of-service/`).        |
| `_pages/projects.md`                | Projects index (`/projects/`).                                 |
| `_pages/contact.md`                 | Contact page (`/contact/`), rendered from `_data/cv.yml`.      |
| `_pages/profiles.md`                | Team page (`/people/`), using `about_*.md` snippets.           |
| `_pages/news.md`                    | Announcements archive (`/news/`).                              |
| `_projects/`                        | Project detail pages (currently `wordflurry_project.md`).      |
| `_news/`                            | News and announcement entries shown on the home page.          |
| `_data/`                            | Structured site data (`cv.yml`, `socials.yml`).                |
| `_layouts/`, `_includes/`, `_sass/` | Jekyll templates and styles.                                   |
| `assets/`                           | Images, fonts, CSS, JS, and JSON data.                         |

## Local Development

### Prerequisites

- Ruby `3.3` and Bundler (`bundle install`)
- Node.js and npm (`npm install`) for Prettier formatting checks
- ImageMagick (optional, used in CI to generate responsive WebP images)

### Serve locally

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`.

### Build for production

```bash
JEKYLL_ENV=production bundle exec jekyll build
```

Output is written to `_site/`.

### Formatting

CI runs Prettier on pushes and pull requests to `main`:

```bash
npm install
npx prettier . --check
```

To auto-format:

```bash
npx prettier . --write
```

## Deployment

Pushes to `main` trigger `.github/workflows/deploy.yml`, which builds the site with Jekyll, runs PurgeCSS, and deploys `_site/` to GitHub Pages.

## License

This site is based on the [al-folio](https://github.com/alshedivat/al-folio) theme, licensed under the [MIT License](LICENSE).
