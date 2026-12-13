# Site de Harold Tankpinou Zoumenou

Site statique Jekyll, hébergé gratuitement sur GitHub Pages. Pas de base de données, pas de thème externe : tout tient dans ce dossier.

## Mettre en ligne (10 minutes, une seule fois)

1. Crée un compte sur github.com si besoin. Note ton pseudo (ex. `haroldtz`).
2. Crée un **nouveau dépôt public** nommé exactement `htankpinou.github.io`.
3. Dans `_config.yml`, remplace les deux `Harold229` par ton pseudo.
4. Envoie les fichiers dans le dépôt :
   - **Sans terminal** : sur la page du dépôt, « Add file » → « Upload files », glisse tout le contenu du dossier (pas le dossier lui-même), puis « Commit changes ».
   - **Avec terminal** :
     ```bash
     cd site-harold
     git init && git add . && git commit -m "Premier jet"
     git branch -M main
     git remote add origin https://github.com/htankpinou/htankpinou.github.io.git
     git push -u origin main
     ```
5. Dans le dépôt : **Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)`**.
6. Après 1 à 2 minutes, le site est en ligne sur `https://htankpinou.github.io`.

## Écrire un billet « La Minute Stat »

Crée un fichier dans `_posts/` nommé `AAAA-MM-JJ-titre-court.md` :

```markdown
---
title: Le titre du billet
lead: Une phrase d'accroche (facultatif).
tags: [survie, R]
math: true        # seulement si le billet contient des équations
---

Ton texte en Markdown.

<div class="takeaway" markdown="1">
Le message à retenir, en une phrase.
</div>
```

- **Équations** : `$$ ... $$` sur des lignes à part pour une équation centrée, ou dans une phrase pour une formule en ligne (avec `math: true`).
- **Code** : bloc ```` ```r ```` ou ```` ```python ````.
- **Images** : dépose-les dans `assets/img/` puis `![Légende](/assets/img/mon-graphique.png)`.
- Un billet daté dans le futur n'apparaît qu'à cette date.

Sur GitHub, tu peux aussi créer le fichier directement depuis le navigateur (« Add file » → « Create new file »).

## Modifier

| Je veux changer…                  | Fichier                          |
|-----------------------------------|----------------------------------|
| Titre, liens, e-mail, ORCID       | `_config.yml`                    |
| Texte d'accueil                   | `index.html`                     |
| Publications, enseignement        | `recherche.md`                   |
| Biographie                        | `a-propos.md`                    |
| Couleurs, polices                 | `assets/css/style.css` (`:root`) |
| En-tête, pied de page             | `_layouts/default.html`          |

## Charte graphique

- Bleu pétrole `#113943`, bleu du logo `#1C3743`, vert menthe `#8EC79A`
- Titres et interface en Montserrat ; texte long en Source Serif 4 ; code en JetBrains Mono
- Monogramme vectorisé : `assets/img/monogramme.svg` (aussi utilisé comme favicon)
- Image de partage sur les réseaux : `assets/img/carte-sociale.png`

## Nom de domaine perso (facultatif)

Achète un domaine (ex. `haroldtankpinou.com`), crée un fichier `CNAME` contenant uniquement ce nom, puis configure le DNS selon la doc GitHub Pages (« Managing a custom domain »).
