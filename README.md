# Homepage Sources

These are the sources to generate the homepage of Gesina Schwalbe at
[gesina.github.io](https://gesina.github.io) using [Jekyll][jekyll],
the [al-folio][al-folio] theme, and [Github Pages][gh-pages].

## Structure

- `_pages/`: page contents
- `_bibliography/papers.bib`: publications, exported from Zotero (do not edit by hand)
- `_data/socials.yml`: social media links
- `_data/venues.yml`: logos and links for the publication field `abbr`
- `_config.yml`: site settings
- `_layouts/bib.liquid`: layout of one publication; overrides the version from the theme
- `figures/publication_preview/`: preview images of the publications
- `figures/venue_logos/`: logos used in `_data/venues.yml`
- `figures/icons/`: icons from [Font Awesome Free][fontawesome] (CC BY 4.0)
- `assets/css/icons.css`: assigns the icons to the icon classes used by the theme
- `resources/`: slides and other downloads

## Update the publications

`_bibliography/papers.bib` is an export of the Zotero collection `self/self-publish`
in the format *Better BibTeX* (not Zotero's own *BibTeX*, which also exports private
notes and local file paths). With the export option *Keep updated*, Zotero rewrites the file on changes.
Commit and push the file to update the homepage.

The field `addendum` is shown in italics below the publication.
Papers with the field `favorite` are listed on the start page. Additional fields go to the *Extra* field of the Zotero item, one per line, for example:

    arXiv: 2304.14864
    tex.addendum: Best Industry Paper Award. Authors ordered alphabetically.
    tex.favorite: true
    tex.preview: schwalbe2023comprehensive.svg

The field `preview` names the image shown to the left of the publication.
The image files are in `figures/publication_preview/`, named by citation key.

The field `abbr` (e.g. `tex.abbr: uni-regensburg`) shows a badge above the preview image.
If `_data/venues.yml` defines a `logo` for the abbreviation, the logo is shown instead of the text.

## Build locally

    bundle install
    bundle exec jekyll serve

## Deployment

A push to `master` starts the workflow `.github/workflows/deploy.yml`.
It builds the site and pushes it to the branch `gh-pages`, which Github Pages serves.

## License of the theme

Template files taken from al-folio are under the MIT License, see `LICENSE-al-folio`.

[jekyll]: https://jekyllrb.com/docs/ "Jekyll static web page generator"
[al-folio]: https://github.com/alshedivat/al-folio "al-folio Jekyll theme"
[fontawesome]: https://fontawesome.com/license/free "Font Awesome Free License"
[gh-pages]: https://pages.github.com/ "Github Pages for user websites hosted by Github"
