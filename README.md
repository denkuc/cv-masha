# Mariia Pohorielova — portfolio

Senior QA Engineer portfolio, adapted from [Denys Karakuts’s portfolio](https://github.com/denkuc/denkuc.github.io), with Git history retained.

Published at https://denkuc.github.io/cv-masha/.

## Edit and preview

- Content: `dist/index.html`
- Styles: `dist/styles.css`
- Portrait and downloadable CV: `dist/assets/`

Run `python3 -m http.server 8080 --directory dist` and open http://localhost:8080.

## Deployment

Pushes to `main` deploy `dist/` through GitHub Actions. Set the repository’s Pages publishing source to GitHub Actions. Relative asset paths support the `/cv-masha/` URL.

Content and portrait come from the supplied CV. No build dependencies or client-side JavaScript.
