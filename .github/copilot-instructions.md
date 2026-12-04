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

- Imite `_posts/2026-02-23-gatherer-en-java.md`. Structure :
  1. Intro sans titre : 1 paragraphe, fonctionnalité en gras, version Java d'introduction/finalisation.
  2. `## Utilisation` : le principe général et comment l'invoquer.
  3. `## <Concept central>` (ex. `Integrator`) avec `### Exemples` en sous-section.
  4. `## <Catalogue>` : un `###` par élément, nommé par sa signature courte (ex. `### fold()`), avec description puis exemple de code.
  5. `## Sources:` en fin de post : liens vers la documentation officielle/JEP.
- Blocs de code annotés avec le langage (```java).
- Ne copie pas `example2-archive.md` (exemple du thème, non utilisé).

## Review des posts (usage principal)

- Relis les posts pour vérifier l'exactitude technique des affirmations.
- Consulte toujours les sources officielles du sujet (documentation, JEP, spécifications, release notes).
- Cite la source (URL) pour chaque erreur remontée.
- Signale les erreurs avec rigueur scientifique et technique : affirmation fausse, imprécise, obsolète ou non vérifiable.
- Distingue clairement fait vérifié, doute et opinion.
- Reste en mode review : propose les corrections, ne réécris pas le post sans demande.

### Sources officielles par sujet

- Java : JEP (openjdk.org/jeps), Javadoc (docs.oracle.com/en/java/javase/<version>/docs/api), JLS/JVMS, release notes OpenJDK.
- C# / .NET : learn.microsoft.com (docs, spécification C#, « What's new »).
- AWS : docs.aws.amazon.com et pages « What's New ».
- Autres : documentation officielle du projet ou RFC/spécification de référence ; évite les blogs et Stack Overflow comme source unique.
- Vérifie la version : indique la version (Java, .NET...) à laquelle chaque affirmation s'applique, et signale ce qui a changé depuis (preview → final, déprécié, supprimé).

### Format de sortie

Présente la review sous forme de tableau, un tableau par post :

| Ligne | Affirmation | Verdict | Source | Correction proposée |
|-------|-------------|---------|--------|---------------------|

- Verdict : ✅ vérifié, ❌ erreur, ⚠️ imprécis/obsolète/doute, 💬 opinion (non vérifiable).
- Source : URL obligatoire pour ❌ et ⚠️.
- Termine par un résumé de 2-3 lignes (nombre d'erreurs, points prioritaires).
- Hors tableau, signale séparément les fautes de langue ou de typographie.

## Zones à ne jamais modifier

- `.jektex-cache/`, `_site/`, `.idea/`.
- `documents/*.pdf`, `LICENSE.txt`, `no-style-please.gemspec`.
