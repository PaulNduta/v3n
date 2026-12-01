# PaulNduta · portfolio

Personal portfolio and writeups site for **Paul Nduta**: Cyber Security & Forensics, Networking and Systems Automation.

Built with [Jekyll](https://jekyllrb.com/) and the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) remote theme, restyled with a custom dark, terminal-inspired look.

## Run locally

```bash
bundle install
bundle exec jekyll serve
# → http://localhost:4000
```

## Structure

| Path | Purpose |
| --- | --- |
| `_config.yml` | Site settings, author sidebar, defaults |
| `_data/navigation.yml` | Top navigation |
| `_pages/` | About, CV, Projects, Writeups, 404 |
| `_posts/` | Published writeups (`YYYY-MM-DD-title.md`) |
| `_drafts/` | Unpublished drafts and the writeup template |
| `_sass/_v3n-custom.scss` | Custom styling |
| `assets/css/main.scss` | Palette and fonts, imports theme + custom styles |

## Adding a writeup

Copy `_drafts/writeup-template.md` to `_posts/YYYY-MM-DD-your-title.md`, fill it in, and push.

## Deploy

Pushes to the default branch are built by GitHub Pages.
