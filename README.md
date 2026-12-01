# Paul Nduta · v3n portfolio

Personal portfolio for **Paul Nduta**, focused on ICT support, cybersecurity, networking and practical technical work.

Built with [Jekyll](https://jekyllrb.com/) and the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) remote theme, with a custom dark terminal-inspired design.

The GitHub Pages project site is published under the `/v3n` base path.

## Run locally

```bash
bundle install
bundle exec jekyll serve
# http://localhost:4000
```

## Structure

| Path | Purpose |
| --- | --- |
| `_config.yml` | Site settings, author profile, collections and defaults |
| `_data/navigation.yml` | Main navigation |
| `_pages/` | About, CV, Projects, Writeups and utility pages |
| `_projects/` | Individual project and technical-work case studies |
| `_posts/` | Published technical writeups (`YYYY-MM-DD-title.md`) |
| `_drafts/` | Writeup template and unpublished drafts |
| `_sass/_v3n-custom.scss` | Custom terminal styling and responsive refinements |
| `assets/css/main.scss` | Colour palette and theme imports |

## Adding a project

Create a Markdown file in `_projects/` with front matter including a title, excerpt and permalink. The collection is configured to publish each project at `/projects/<name>/`.

## Adding a writeup

Copy `_drafts/writeup-template.md` to `_posts/YYYY-MM-DD-your-title.md`, document only verified work and push the changes.

## Before publishing updates

- Add the current CV PDF to `assets/files/` before enabling a download link.
- Add project-specific GitHub repository links only after confirming the repositories are public and contain the relevant code.
- Add screenshots and diagrams that do not expose private client, institutional or network information.
- Add a LinkedIn link to `_config.yml` when the profile URL is available.

## Deploy

Push to the repository's configured GitHub Pages deployment branch. Check the Actions/build output after pushing and verify the live pages once deployment completes.
