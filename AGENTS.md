# Rules for AI tools in this repo

This repo is a public GitHub Pages site. Everything committed here is readable by anyone on GitHub, and whatever reaches `main` is served on the live site.

- The owner's global rules, which your tool loads from the owner's own configuration, apply here. This project has no rules of its own beyond this file.
- Two branches only: `main` is the live site and moves only by a release the owner approves; `under-construction` is the working branch for every commit.
- Never commit anything private: no personal paths, account details, secrets or rules text from elsewhere.
- Any file that is not part of the site (this file, and any `CLAUDE.md`, `README.md` or `docs/`) must be listed under `exclude` in `_config.yml`, so the Pages build does not publish it.

## History

- 2026-11-27: `under-construction` branch created from `main` (672924f); this file and `_config.yml` added.
