# celinepagnier.github.io

Personal website, built by GitHub Pages with Jekyll. Pushing to `main` publishes it.

## Editing the content

All the text lives in `_data/`. No HTML needed.

| File | Content |
| --- | --- |
| `_data/profile.yml` | Left column: title, introduction, links, CV, photo |
| `_data/projects.yml` | Projects. `recent: true` also gives one a card on the home page |
| `_data/experience.yml` | Jobs and degrees |
| `_data/skills.yml` | Skills |
| `_data/publications.yml` | Publications and talks |
| `_data/service.yml` | Supervision and reviewing |
| `assets/img/` | Project figures and card banners |
| `assets/publications.bib` | BibTeX file offered for download |
| `_config.yml` | Name and the description used by search engines |

To add a CV or a photo, put the file in `assets/` and write its path in `_data/profile.yml`.

Keep the quotes around any text that contains a colon.

## Changing the look

`assets/css/main.css`. Colours and fonts are at the top of the file.
