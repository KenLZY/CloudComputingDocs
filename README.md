# 50.046 Cloud Computing & IoT — Lecture Notes

A Jekyll site (Just the Docs theme) with revision notes for all 20 lectures, a formula sheet and a homework guide.

## Publish on GitHub Pages

1. Create a new GitHub repository (e.g. `50046`) and push these files to the `main` branch:
   ```bash
   git init && git add . && git commit -m "Lecture notes"
   git branch -M main
   git remote add origin https://github.com/<your-username>/50046.git
   git push -u origin main
   ```
2. In `_config.yml`, set `baseurl: "/50046"` (your repository name). Leave it as `""` only if the repository is `<your-username>.github.io`.
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
4. After a minute or two the site is live at `https://<your-username>.github.io/50046/`.

## Preview locally (optional)

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Structure

```
index.md                 Home page and lecture map
formula-sheet.md         Every formula on one page
homework.md              HW1–HW3 question-to-notes guide
embedded/                L1–L4
iot-arch/                L5–L6
containers/              L7–L10
localisation/            L11–L13
wireless/                L14–L15
networking/              L16–L18
ai/                      L19–L20
_includes/head_custom.html   Loads MathJax for formulas
```

## Writing conventions

- Inline math: `$$ x^2 $$` inside a sentence; display math: `$$ ... $$` on its own line.
- Callouts: put `{: .objectives }`, `{: .key }`, `{: .formula }`, `{: .example }`, `{: .exam }` or `{: .warning }` on the line before a `>` blockquote.
- Self-test answers use `<details markdown="block">`.
