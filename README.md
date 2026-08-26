# ahmedbm068.github.io

Personal site — [ahmedbm068.github.io](https://ahmedbm068.github.io)

Static HTML and CSS, no build step. GitHub Pages serves `main` directly.

## Editing

- `index.html` — all content
- `styles.css` — design tokens live at the top of the file (`:root`), with the
  dark palette in the `prefers-color-scheme` block below it

To preview locally:

```bash
python -m http.server 8000
```

## A note on content

Every claim on this page traces back to a fact in `profile.yaml` in the
[job-finder](https://github.com/ahmedbm068/job-finder) repo, which is the
canonical source for CV and portfolio content. If something changes there,
change it here too.
