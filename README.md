# Tianxingjian Ding — Final Academic Homepage

This is the final local-assets version of the dark academic homepage.

## What is included

- `index.html`
- local profile headshot:
  - `assets/profile/tianxingjian-ding-headshot.png`
- local school logos:
  - `assets/logos/ucf-logo.png`
  - `assets/logos/uiuc-block-i.png`
  - `assets/logos/zju-logo.png`
- local publication thumbnails:
  - `assets/publications/clarity-figure-1.png`
  - `assets/publications/medical-sam3-figure-1.png`
  - `assets/publications/comet-bench-cover.png`
  - `assets/publications/reprior-figure-1.png`

All image tags in `index.html` now point to local files under `assets/`.

## Run locally

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

You can also double-click `index.html` directly.

## Deploy on GitHub Pages

Create a repository named:

```text
DingTianxingjian.github.io
```

Put the full contents of this folder at the repository root:

```text
index.html
assets/
README.md
```

Then visit:

```text
https://DingTianxingjian.github.io/
```
