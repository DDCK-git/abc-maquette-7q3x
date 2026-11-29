# Site de L'ABC des réflexes

Site statique construit avec [Astro](https://astro.build) : pas de base de données, pas de serveur, rien à mettre à jour côté sécurité. Les parties dynamiques restent chez des services externes (rendez-vous sur Perfactive).

## Ce qu'il y a dans ce dossier

| Dossier ou fichier | Rôle |
|---|---|
| `src/content/blog/` | Les articles du blog, un fichier Markdown par article |
| `src/pages/` | Les pages : accueil, formations, blog, mentions légales, cookies |
| `src/layouts/Base.astro` | En-tête, pied de page, balises pour Google et les assistants |
| `src/styles/global.css` | Toute la mise en forme |
| `public/img/` | Les images (celles des articles sont dans `public/img/blog/`) |
| `public/_redirects` | Redirections des anciennes adresses Wix (lues par Netlify et Cloudflare Pages) |
| `.pages.yml` | Configuration de l'éditeur en ligne du blog |
| `.github/workflows/deploy.yml` | Publication automatique à chaque modification |

## Travailler dessus

```bash
npm install
```

```bash
npm run dev
```

```bash
npm run build
```

`npm run dev` ouvre le site en local, `npm run build` le compile dans `dist/`.

## Publier un article

**Avec l'éditeur en ligne (pour Sandy)** : voir `GUIDE-BLOG.md`. Mise en route, une seule fois, par le propriétaire du dépôt : aller sur https://app.pagescms.org, se connecter avec GitHub, installer l'application GitHub de Pages CMS sur ce dépôt, ouvrir le dépôt, puis inviter Sandy par e-mail dans la partie « Collaborators ». Sandy n'a pas besoin de compte GitHub. Un article enregistré est en ligne environ une minute plus tard ; un article coché « Brouillon » n'apparaît pas.

**À la main ou avec Claude** : ajouter un fichier dans `src/content/blog/` avec cet en-tête, puis pousser sur `main`.

```markdown
---
title: "Le titre de l'article"
date: 2026-12-01
description: "Deux lignes de résumé."
cover: /img/blog/couvertures/mon-image.jpg
tags:
  - "sommeil enfant"
---

Le texte de l'article…
```

## Référencement : ce qui est déjà en place

- Les 18 articles gardent **exactement la même adresse** que sur Wix (`/post/...`), y compris les accents.
- `/about-1` (ancienne page Formations) et l'ancienne page cookies renvoient vers les nouvelles pages.
- Le flux RSS garde la même adresse (`/blog-feed.xml`).
- Plan du site (`/sitemap-index.xml`), titres et descriptions par page, données structurées (cabinet, articles, questions pratiques, formation).
- `/llms.txt` : résumé du site en texte simple pour les assistants.
- Aucun cookie, aucun traceur, polices hébergées sur le site.

## Passer de l'adresse provisoire à la production

Aujourd'hui le site est publié sur une adresse provisoire GitHub Pages, **non indexée** (balise `noindex` et `robots.txt` fermé).

Hébergeur retenu (2026-11-29) : **Cloudflare Pages**, offre gratuite. Il lit `public/_redirects` (redirections 301 des anciennes adresses Wix) et `public/_headers` (cache et en-têtes de sécurité), ce que GitHub Pages ne fait pas. Le site compilé en configuration de production a été vérifié en local avec ces en-têtes le 2026-11-29 : aucune ressource bloquée.

**Fait le 2026-11-29** : le projet Cloudflare Pages `abcdesreflexes` est créé et relié à ce dépôt (commande `npm run build`, dossier `dist`, Node fixé par `.node-version`). Chaque modification y est publiée sur **https://abcdesreflexes.pages.dev**, en plus de l'adresse GitHub Pages. Vérifié sur cette adresse : pages, article à accent, redirections 301 des anciennes adresses Wix (`/about-1`, `/blog/tags/…`, `/blog/categories/…`, `/blog/page/…`, `/politique-en-matière-de-cookies`), page 404, en-têtes de sécurité, démo dans `/programme`, aucune ressource bloquée.

Pour l'instant ce projet est réglé en **non indexé** : `SITE_URL=https://abcdesreflexes.pages.dev`, `BASE_PATH=/`, `PREVIEW=1`. Le nom de domaine n'a pas été touché.

**Le jour de la bascule**, dans l'ordre :

1. Dans Cloudflare (Workers & Pages > abcdesreflexes > Settings > Variables and Secrets) : passer `SITE_URL` à `https://www.abcdesreflexes.com` et `PREVIEW` à `0`, puis relancer un déploiement. Le site devient indexable.
2. **Domaine** : dans le projet, Custom domains > ajouter `www.abcdesreflexes.com` puis `abcdesreflexes.com`. Le domaine est chez Squarespace Domains, la messagerie chez Google : créer chez Squarespace les enregistrements que Cloudflare indique (un CNAME pour `www`). **Ne pas toucher aux enregistrements MX**, sinon les e-mails s'arrêtent. Le domaine nu doit rediriger vers `www`.
3. **Après la bascule** : déclarer le plan du site dans Google Search Console, vérifier quelques anciennes adresses, puis résilier l'abonnement Wix à son échéance. L'adresse provisoire GitHub Pages continue de fonctionner, non indexée.

## La page de prévente des parcours

- Page : `src/pages/programme.astro`, à l'adresse `/programme` (l'ancienne adresse `/programme-du-soir` y renvoie). Elle n'est pas dans le menu et reste non indexée tant que la prévente n'est pas ouverte (retirer `noindex` à la fin de la balise `<Base …>` le jour J).
- Prix et lien de paiement : `PREVENTE_PRIX` et `PREVENTE_URL` dans `src/lib/site.ts`. Tant que `PREVENTE_URL` est vide, le bouton ouvre un e-mail de réservation adressé à Sandy.
- La démo affichée dans le téléphone est une copie : `public/demo-programme/index.html`. Pour la mettre à jour, recopier `products/demo/programme-soir.html` de l'atelier Instagram en remplaçant le lien Google Fonts par les polices locales (voir l'historique du dépôt).
- Les encadrés en pointillés listent ce qui reste à décider avec Sandy ; les supprimer avant l'ouverture.

## Sécurité

- Le site n'a ni serveur, ni base de données, ni page d'administration : il n'y a rien à pirater côté site.
- Le compte GitHub propriétaire du dépôt est la clé de tout : y activer la double authentification.
- L'éditeur du blog (Pages CMS) ne doit être installé que sur ce dépôt, pas sur tous les dépôts du compte.
- `public/_headers` contient les en-têtes de sécurité, actifs dès que le site est chez Netlify ou Cloudflare Pages (GitHub Pages ne les lit pas).
- Chaque modification est historisée : on peut toujours revenir à la version d'avant.

## Ce qu'il reste à compléter avant la mise en production

- `src/pages/mentions-legales.astro` : statut, numéro SIRET et hébergeur (entre crochets).
- Bloc Marjorie sur l'accueil : sa photo et quelques mots sur son parcours.
- Relecture par Sandy des textes de l'accueil (condensés à partir de son site actuel).

## Outils de migration

Dans le dossier parent `outils/` : `migrer_articles.py` (reprise des articles Wix en Markdown) et `verifier_liens.py` (contrôle des liens du site compilé).
