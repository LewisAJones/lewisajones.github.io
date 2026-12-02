# Personal Website

Source for [lewisajones.com](https://www.lewisajones.com), built with [Quarto](https://quarto.org) and deployed to GitHub Pages by `.github/workflows/render-and-publish.yml`.

- **Styling:** colours and fonts are in `_brand.yml`; layout and components are in `theme.scss`.
- **CV and publications:** both pages are generated at render time from [cv-markdown](https://github.com/LewisAJones/cv-markdown). The site rebuilds on a schedule, or on demand from the Actions tab.
- **Images:** keep photos at or under ~2000px on the long edge and logos at ~400px.

Preview locally with `quarto preview`.
