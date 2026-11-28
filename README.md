# Le Guide de la Taxe d'Apprentissage

Site d'information sur la taxe d'apprentissage 2026, pour les entreprises : principe, calcul, obligations déclaratives. Pages HTML statiques, sans outil de construction.

## À quoi ça sert

Expliquer la taxe d'apprentissage aux employeurs, avec un guide complet, une page de calcul avec exemples et un calendrier des démarches. Les pages renvoient vers les sites publics de référence (urssaf.fr, service-public.fr, economie.gouv.fr).

## Architecture

```
index.html                          accueil
guide-taxe-apprentissage-2026.html  guide complet
calcul-taxe-apprentissage.html      méthode de calcul et exemples
obligations-employeur.html          calendrier et démarches
a-propos.html                       présentation du site
mentions-legales.html               mentions légales
style.css                           feuille de style commune
robots.txt, sitemap.xml             fichiers pour les moteurs de recherche
CNAME                               nom de domaine du site
```

Chaque page est autonome : même en-tête, même menu, même pied de page, et `style.css` pour l'apparence. Pas de JavaScript applicatif, pas de base de données, pas de formulaire.

## Infra

- Domaine : `leguidedelataxeapprentissage.fr` (fichier `CNAME`).
- Hébergement : site statique. Hébergement réel : pas vérifié.
- Mesure d'audience : les pages contiennent un emplacement Google Analytics avec un identifiant d'exemple (`G-XXXXXXXXXX`), à remplacer pour qu'il mesure quoi que ce soit.
- Aucune tâche planifiée.

## Lancer en local

Rien à installer : ouvrir `index.html` dans un navigateur.

## Mise en ligne

D'après le dépôt : les fichiers de la branche `main` sont le site. Une modification poussée sur `main` est publiée telle quelle. Pas vérifié en ligne.

Après l'ajout ou le retrait d'une page, mettre à jour `sitemap.xml` et le menu de chaque page.

## Ce qu'il faut hors du dépôt

- Le réglage du nom de domaine chez le registraire.
- Un identifiant Google Analytics réel si la mesure d'audience est voulue.
- Aucune variable d'environnement.

## Où lire la suite

Pas de `NOTES.md`, `AGENTS.md` ni `docs/` dans ce dépôt. Le contenu se lit directement dans les pages HTML.
