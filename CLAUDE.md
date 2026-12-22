# Gunnarguy (the GitHub profile README)

## Verify

There is no build and no test here. `README.md` is the product, shown on github.com/Gunnarguy.

- After an edit: every `assets/` path the README names exists, each `<picture>` has a light and a dark source,
  and every link answers.
- GitHub strips CSS and most attributes. Judge the result on github.com in both themes and at phone width, not
  in a local markdown preview.
- Do not invent a verify command for this folder.

## What this is

One `README.md` (165 lines), `assets/` (two banners, four app icons, light and dark screenshot strips, the
App Store badges) and `scripts/`:

- `scripts/icons.py`: makes `assets/<slug>-icon.png` from each app's own 1024 px icon. Run from this root with
  the sibling app checkouts present: `python3 scripts/icons.py`. It needs Pillow (`PIL`).
- `scripts/banner.mjs`: makes the two banners. It needs packages that live in the portfolio checkout, so it runs
  from there; the exact command is in the file's header.

## Rules

- This repository is public and is his profile page. Every commit is visible on it.
- The four apps shown are OpenIntelligence, OpenManual, OpenResponses and OpenCone. OpenAssistant came off on
  2026-12-11 (off the App Store, its API shut down). Do not add it back.
- Versions, taglines and screenshots follow the App Store listings and gunnarguy.me. The `site-release` skill has
  the steps and the sources for each.
- Text here is his voice: `gunnar-voice` and its `lint.py` before he sees a draft.
- Commit subjects start with what changed for the reader ("Profile: ...").

## Ship

Commit on `main`; a push publishes at once. Push only at his word.
