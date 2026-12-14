# Site de Harold Tankpinou Zoumenou — htankpinou.com

Site Jekyll publié automatiquement par GitHub Pages à chaque modification. Tout se fait depuis le navigateur, sans rien installer.

## Modifier le site sans toucher au code (espace d'écriture)

1. Va sur **https://app.pagescms.org** et connecte-toi avec ton compte GitHub.
2. Choisis le dépôt `htankpinou/htankpinou.github.io`.
3. Dans le menu de gauche : **Carnet** (écrire un texte), **Actualités**, **Publications**, **Pages** (À propos, Recherche…), **Textes de l'accueil**, **Coordonnées**.
4. Pour un nouveau texte : **Carnet → Add an entry**, écris, puis **Save**. Tant que **« Publier »** est décoché, c'est un brouillon : invisible sur le site et jamais envoyé aux abonnés. Coche-le quand le texte est prêt, puis **Save** : il est en ligne en 1 à 2 minutes, et part aux abonnés au prochain passage du service de newsletter.

La configuration de cet espace est dans `.pages.yml`.

## Newsletter

Chaque texte publié est repris dans le flux `/newsletter/fr.xml` (et `/newsletter/en.xml` pour l'anglais). Le service d'envoi lit ce flux et envoie automatiquement un e-mail aux abonnés. Les brouillons n'y figurent jamais.
Réglages (adresse du formulaire d'inscription, nom du service) : `_data/newsletter.yml`, ou **Newsletter (réglages)** dans l'espace d'écriture. Page RGPD : `confidentialite.md` / `en/privacy.md`.

## Structure du site (charte graphique)

- **Accueil** : présentation, parcours en 3 étapes, deux façons de lire (réflexions / technique), derniers textes, « En clair », actualités, thèmes de recherche, contact.
- **Actualités** (`actualites.html`, `en/news.html`) : toutes les actualités de `_data/actualites.yml`, classées par année.
- **Carnet** (`blog.html`, `en/blog.html`, adresse `/blog/` conservée) : réflexions pro et perso, série La Minute Stat.
- **Recherche** (`recherche.md`, `en/research.md`).
- **À propos** (`a-propos.md`, `en/about.md`) : biographie, enseignement, contact. L'ancienne page Enseignement redirige ici.

Couleurs et typographie : en haut de `assets/css/style.css` (menthe #8dc899, bleu #1d6f84, bleu clair #eaf6fc, bleu nuit #1c3743, Montserrat hébergée dans `assets/fonts/`).

## Ne publier que le finalisé

- **Billet** : tant qu'il n'est pas prêt, laisse-le dans `_drafts/` (ou mets `published: false` dans son en-tête).
- **Actualité** : ajoute `brouillon: true` à la ligne ; elle reste cachée.

## Champs d'un billet

`niveau: accessible` (réflexion pour tous) ou `niveau: technique`, `serie: La Minute Stat` (facultatif), `description:` (résumé facultatif). Le carnet propose des filtres Réflexions, Technique, séries et étiquettes ; l'accueil a deux portes d'entrée (« Deux façons de me lire ») qui ouvrent le carnet déjà filtré. Chaque billet se termine par « À lire ensuite ».

Les textes de l'accueil (présentation, parcours en 3 étapes, « En clair ») sont dans `_data/accueil.yml`.

## Champs d'une actualité

`type:` publication, communication, evenement, distinction, enseignement ou autre (affiché en pastille) ; `annee:` pour le classement par année.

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
| Accueil | `index.html` + `_includes/accueil.html` | `en/index.html` |
| À propos (biographie) | `a-propos.md` | `en/about.md` |
| Publications | `_data/publications.yml` (commun) | idem, champs `text_en` / `note_en` |
| Coordonnées | `_data/contact.yml` | idem |
| Actualités (page) | `actualites.html` | `en/news.html` |
| Recherche | `recherche.md` | `en/research.md` |
| Carnet (introduction) | `blog.html` | `en/blog.html` |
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
