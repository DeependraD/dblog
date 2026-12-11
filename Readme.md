[![Netlify Status](https://api.netlify.com/api/v1/badges/18a87094-431d-442a-aa56-ef675f6563da/deploy-status)](https://app.netlify.com/sites/rookie/deploys)

# Blogdown site source code repository

This is the source repo that bears the code for target blogdown site at https://rookie.rbind.io/.
The source repo has its remote on https://github.com/deependraD/dblog.

## Build instructions

- Rstudio's native build option tends to build all pages without searching for cache, so better use `blogdown::serve_site()` to quicken the build process.
  - This option builds site so that it is locally renderable too.
  
- Building/serving a desired site, only then move to **deployment** stage.

- Hugo builds the site in the `public` folder on Netlify. `public/` and `resources/` are not committed.

## Content addition and modification

- Creating/modifying means to just create a new markdown/rmarkdown post, or modifying any source files that will be built using hugo. Simplest way to do that would be:
  
  ```
  R -e 'blogdown::new_post(title="create_new_title_for_your_post", author="Deependra", ext=".Rmd")'
  ```

## Theme

- The site uses [hugo-xmin](https://github.com/yihui/hugo-xmin) (vendored in `themes/hugo-xmin`, see `themes/hugo-xmin/VERSION`).
- Site-specific overrides live in `layouts/`: page meta tags (`_partials/head_custom.html`), KaTeX loaded only on pages with math (`_partials/foot_custom.html`), and small tweaks to `single.html` / `list.html`.
- Math is detected automatically; force it on or off with `math: true` / `math: false` in a post's front matter.
- A page bundle's `featured.jpg` is shown (resized) at the top of the page and used as the social sharing image.

## Diagnosis and update

The Hugo version is pinned in two places that must match: `HUGO_VERSION` in `netlify.toml` and `blogdown.hugo.version` in `.Rprofile`. Time and again check for hugo updates, especially if the build fails. This could be because of inconsistencies between hugo and blogdown project structure.


## Notes
