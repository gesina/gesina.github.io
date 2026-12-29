# Homepage Sources

These are the sources to generate the homepage of Gesina Schwalbe at
[gesina.github.io](https://gesina.github.io) using [Jekyll][jekyll],
the [al-folio][al-folio] theme, and [Github Pages][gh-pages].

## Structure

- `_pages/`: page contents
- `_bibliography/papers.bib`: publications, exported from Zotero (do not edit by hand)
- `_data/socials.yml`: social media links
- `_config.yml`: site settings
- `_layouts/bib.liquid`: layout of one publication; overrides the version from the theme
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
[gh-pages]: https://pages.github.com/ "Github Pages for user websites hosted by Github"
