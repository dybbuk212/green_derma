# Cabinet du Dr Yassir Chaibi

Site responsive en français, React 19 + Vite. Compatible avec un dépôt GitHub et Cloudflare Pages (hébergement statique). Aucun backend ni service externe requis. Illustrations CSS et icônes embarquées, sans police ni image distante.

## En local

Node.js 22 recommandé.

```sh
npm ci
npm run dev
```

```sh
npm run build
npm run preview
```

## GitHub

Créez un dépôt vide, puis depuis ce dossier :

```sh
git init
git add .
git commit -m "Initial React website"
git branch -M main
git remote add origin https://github.com/VOTRE-COMPTE/VOTRE-DEPOT.git
git push -u origin main
```

Remplacez l’URL par celle de votre propre dépôt. Le workflow `.github/workflows/ci.yml` installe les dépendances et vérifie le build à chaque push et pull request. Il ne déploie pas le site : le déploiement est assuré par l’intégration Cloudflare Pages ci-dessous.

## Cloudflare Pages avec GitHub

1. Dans Cloudflare, créez un projet **Pages** et importez le dépôt GitHub.
2. Branche de production : `main`.
3. Framework : **Vite** (React).
4. Commande de build : `npm run build`.
5. Répertoire de sortie : `dist`.
6. Racine : le dossier contenant `package.json` (vide si les fichiers de ce projet sont à la racine du dépôt).
7. Variable de build conseillée : `NODE_VERSION=22`.
8. Déployez. Les prochains push sur `main` déclenchent une reconstruction.

Pour un déploiement manuel, exécutez `npm run build` et importez le dossier `dist` dans un projet Pages à chargement direct. Aucun Worker, secret ni base de données n’est nécessaire.

## Fonctionnalités

- Navigation responsive, liens d’ancrage et menu mobile.
- Fiches d’information dans une fenêtre native accessible (fermeture Échap et retour du focus).
- Formulaire en trois étapes : validation native, choix d’un créneau fictif, récapitulatif.
- Créneaux de démonstration adaptés aux jours d’ouverture, dimanche exclu.
- FAQ, coordonnées, liens téléphone, WhatsApp et Google Maps.
- Vidéos affichées comme prochainement disponibles, sans lecture fictive.
- Feuille de styles responsive, réduction des mouvements et en-têtes HTTP de sécurité de base.

## Important avant publication

Le site est une démonstration. Les coordonnées, horaires, qualifications et contenus doivent être validés par le cabinet. Les informations générales ne remplacent pas une consultation médicale. Aucun portrait, témoignage, résultat de traitement ni vidéo réel n’est inventé.

Le formulaire conserve uniquement les champs dans l’état React de la page : aucune transmission, aucun stockage persistant et aucune réservation. Le bouton final indique explicitement qu’il s’agit d’une démo. Ne pas y saisir de données médicales sensibles. Les liens téléphone et WhatsApp ouvrent des services externes réels.

Pour un service de rendez-vous réel : intégrer une solution validée, gérer côté serveur les disponibilités, la validation, les accès concurrents et les notifications, ajouter des protections antispam et fournir les mentions légales et informations de confidentialité appropriées. Ne jamais placer de secrets dans du code client Vite.

## Organisation

- `src/main.jsx` : composants React, contenus et logique de démonstration.
- `src/styles.css` : styles et illustrations CSS.
- `public/_headers` : en-têtes servis par Cloudflare Pages.
- `vite.config.js` : configuration Vite.
- `.github/workflows/ci.yml` : vérification du build GitHub Actions.

Le contenu éditorial peut être modifié dans les tableaux `treatments` et `guides`. Les liens du cabinet sont définis en tête de `src/main.jsx`.
