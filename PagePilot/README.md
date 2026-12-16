# PagePilot — Jekyll on GitHub Pages

## Deploy

1. Create a public GitHub repository with `main` as the default branch. Unzip the project and put the **contents** in the repository root, including the hidden `.github` directory. Use Git rather than dragging files into a browser, which can omit hidden folders.
2. In **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**. If you need an initial commit first, enable Pages after pushing, then run the workflow manually.
3. Push to `main`, or open **Actions → Deploy Jekyll to GitHub Pages → Run workflow** and select `main`.
4. Open the deployment URL shown by the deploy job. Click **Run checks** to verify the build timestamp against `health.json`, CSS, artwork, and display font. The green badge just indicates the page rendered; the checks run on demand.
5. Change `Hello, Pages!` in `index.html` and push. Verify the new heading, commit link, and UTC build time. If you rename `main`, update the workflow branch filter.

The workflow builds `_site` with Ruby 3.3 and Bundler, injects branch and commit information, and uses the Pages base path for both project and account sites. No custom secrets are needed. Do not commit `_site`.

## Local development

With Ruby 3.3 and Bundler installed:

```sh
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000/. Local builds intentionally show **Local preview** and **Unpublished**. To simulate a project path, use `bundle exec jekyll serve --baseurl /demo` and open http://localhost:4000/demo/.

The layout lives in `_layouts/default.html`, page content and checks in `index.html`, and local fonts, licenses, CSS and pixel art in `assets/`.
