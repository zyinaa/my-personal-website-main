# Enoch Yin - academic website

The active Hugo site is at the repository root. The nested `my-personal-website-main/` directory is a historical copy and is not used for the build.

Build with Hugo Extended 0.113.0, matching `netlify.toml`:

```sh
hugo
```

The live base URL is set in `config/_default/config.yaml`. Netlify deploy previews override it for their own domains.

- Homepage and news: `content/_index.md`
- Biography: `content/authors/admin/_index.md`
- Research: `content/research/`
- Personal files: `static/uploads/`
- Editable CV: `cv/resume.html`; printing instructions in `cv/README.md`

Template examples remain as drafts. The previous `/publication/` URLs redirect to `/research/` on Netlify.
