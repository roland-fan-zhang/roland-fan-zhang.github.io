# Instructions Copilot — roland-fan-zhang.github.io

## Contexte

- Blog et portfolio personnel de Roland Zhang, Java Software Engineer.
- Site Jekyll (thème no-style-please personnalisé), hébergé sur GitHub Pages.
- Posts techniques en français (Java, C#, AWS...).
- Réponds toujours en français.

## Stack

- Langages : Markdown, Liquid/HTML, SCSS, YAML, un script JS (`assets/js/mouse_coords.js`).
- Ruby 3.4, Bundler. Gems : kramdown-parser-gfm, webrick, csv, bigdecimal, base64, logger.
- Plugins : jekyll-feed, jekyll-seo-tag, jektex (LaTeX, cache `.jektex-cache`).
- Permalink : `/:slug.html`.

## Structure

- `_posts/` : articles.
- `_layouts/` : `default`, `home`, `page`, `post`, `archive`.
- `_includes/` : fragments Liquid (`head`, `menu_item`, `post_list`, `back_link`, `goat_counter`).
- `_data/menu.yml` : menu du site, sous la clé `entries`.
- `_sass/`, `assets/` : styles et scripts.
- `documents/` : CV en PDF. `img/` : images.

## Commandes

- Serveur local : `bundle exec jekyll serve`.
- Build : `bundle exec jekyll build`.
- Aucun test ni linter dans le dépôt.

## CI/CD

- `.github/workflows/jekyll.yml` : push sur `master`, build Jekyll, déploiement GitHub Pages.

## Conventions

### Posts

- Nomme les fichiers `YYYY-MM-DD-slug.md` dans `_posts/`.
- Front matter limité à `layout: post` et `title`.
- Rédige les posts en français.
- Utilise `##` et `###` dans le corps, jamais `#` (le titre vient du layout).
- Écris les listes avec `- `, pas `*   `.
- Ne complète pas un brouillon (liste de notes brute) sans demande explicite.

### Layouts et includes

- Fais hériter les layouts de `default` ; termine-les par `{{ content }}`.
- Les pages statiques utilisent `layout: page`.
- Écris le Liquid avec le style `{%- ... -%}`.
- JS spécifique à une page : passe par `custom_js` dans le front matter.

### Configuration

- Place les options du thème sous `theme_config` dans `_config.yml`.
- N'active pas `goat_counter` sans demande.

## Modèles

- Imite `_posts/2026-02-23-gatherer-en-java.md` : intro, sections, exemples.
- Ne copie pas `example2-archive.md` (exemple du thème, non utilisé).

## Review des posts (usage principal)

- Relis les posts pour vérifier l'exactitude technique des affirmations.
- Consulte toujours les sources officielles du sujet (documentation, JEP, spécifications, release notes).
- Cite la source pour chaque erreur remontée.
- Signale les erreurs avec rigueur scientifique et technique : affirmation fausse, imprécise, obsolète ou non vérifiable.
- Distingue clairement fait vérifié, doute et opinion.
- Reste en mode review : propose les corrections, ne réécris pas le post sans demande.

## Zones à ne jamais modifier

- `.jektex-cache/`, `_site/`, `.idea/`.
- `documents/*.pdf`, `LICENSE.txt`, `no-style-please.gemspec`.
