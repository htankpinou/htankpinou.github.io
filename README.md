# Site de Harold Tankpinou Zoumenou — htankpinou.com

Site Jekyll publié automatiquement par GitHub Pages à chaque modification. Tout se fait depuis le navigateur, sans rien installer.

## Écrire un billet de blog

1. Sur GitHub, ouvre le dossier `_drafts/` et copie le contenu de `MODELE.md`.
2. Ouvre le dossier `_posts/` → **Add file → Create new file**.
3. Nomme le fichier `AAAA-MM-JJ-titre-court.md` (ex. `2026-12-20-pourquoi-je-blogue.md`).
4. Colle le modèle, écris, puis **Commit changes**. Le billet est en ligne en 1 à 2 minutes.

Le **premier paragraphe** sert de résumé sur l'accueil et dans la liste du blog.

Pour garder un brouillon non publié : laisse-le dans `_drafts/`. Il n'apparaît pas sur le site.

## Mettre un billet « À la une »

Dans l'en-tête du billet, mets `featured: true`. Il s'affiche sur l'accueil, rubrique « À lire », avec son résumé.
S'il y en a plusieurs, c'est le plus récent qui est à la une. Remets `featured: false` pour l'enlever.

## Étiquettes

`tags: [réflexion, Afrique]` dans l'en-tête. Sur la page Blog, des boutons permettent de filtrer par étiquette.

## Ce qui se met à jour tout seul

- **Accueil** : billet à la une, 3 derniers billets, actualités.
- **Blog** : liste par année, filtre par étiquette, temps de lecture, boutons de partage (LinkedIn, WhatsApp, e-mail).
- **Flux RSS** : `/feed.xml`, pour ceux qui veulent suivre le blog.

## Site bilingue (français / anglais)

Chaque page existe en deux versions, reliées par le bouton **FR | EN** en haut à droite :

| Page | Français | Anglais |
|---|---|---|
| Accueil (biographie) | `index.html` | `en/index.html` |
| Recherche | `recherche.md` | `en/research.md` |
| Enseignement | `enseignement.md` | `en/teaching.md` |
| Blog (introduction) | `blog.html` | `en/blog.html` |
| Actualités | `_data/actualites.yml` : champs `date` / `texte` | mêmes lignes : `date_en` / `text_en` |
| Menus et boutons | `_data/i18n.yml` (partie `fr`) | `_data/i18n.yml` (partie `en`) |

**Quand tu modifies une page, pense à modifier sa jumelle.**

**Billets de blog :**
- en français → dans `_posts/` (comme avant) ;
- en anglais → dans `_posts/en/`.
Chaque blog n'affiche que les billets de sa langue. Pour relier un billet à sa traduction (le bouton FR | EN mène alors directement à l'autre version), mets le même mot dans `ref:` des deux billets, par exemple `ref: entrepots`.
Un billet sans traduction est normal : le bouton renvoie alors vers l'accueil de l'autre langue.

## Modifier le reste

| Je veux changer…                  | Fichier                    |
|-----------------------------------|----------------------------|
| Actualités de l'accueil           | `_data/actualites.yml`     |
| Biographie                        | `index.html`               |
| Publications, thèse               | `recherche.md`             |
| Enseignement                      | `enseignement.md`          |
| Photo                             | `assets/img/photo.jpg`     |
| E-mail, LinkedIn, GitHub          | `_config.yml`              |
| Couleurs                          | `assets/css/style.css` (en haut) |

## Écrire des équations

Mets `math: true` dans l'en-tête, puis `$$ ... $$` pour une équation.
