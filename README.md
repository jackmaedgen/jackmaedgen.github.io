# Academic website

Open academic-site.Rproj in RStudio. From its Files pane, open website.qmd. If RStudio asks whether to reload the changed file, reload it from disk. The Desktop shortcut points to the same text, but rendering from outside this project can skip the navigation and styles.

## Personalize

- Edit your bio and email in website.qmd. Replace `Jack Maedgen.jpg` or `Maedgen_CV.pdf` in the project folder to update the photo or CV, then rebuild.
- Edit research.qmd to list your work.
- The site name is in _quarto.yml. The homepage heading is in website.qmd. Adjust fonts and spacing in styles.css.

## Preview

Use Build Website in RStudio's Build pane, or run `quarto preview` from the RStudio Terminal in this folder. Stop preview with Ctrl+C. Run `quarto render` to rebuild all pages before publishing. Check docs/index.html. Quarto regenerates docs, so make edits in the source files.

## Publish to GitHub Pages

1. Create an empty public repository named YOUR-USERNAME.github.io on GitHub. Replace YOUR-USERNAME with your account name. Skip initialization with a README.
2. Review the files with `git status`. The whole repository, including source files, will be public. Keep private files outside this folder.
3. From this project folder in RStudio's Terminal, run the commands below after substituting your username. Git requires a configured author name and email and GitHub authentication.

```sh
quarto render
touch docs/.nojekyll
git add .
git diff --cached --stat
git commit -m "Publish academic website"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
git push -u origin main
```

4. In the repository's Settings → Pages, select Deploy from a branch, main, /docs, then Save. Check https://YOUR-USERNAME.github.io/ after deployment.

For updates, rebuild the site, review changes, then run `git add .`, `git commit -m "Update website"` and `git push`.

[Quarto publishing guide](https://quarto.org/docs/publishing/github-pages.html)
