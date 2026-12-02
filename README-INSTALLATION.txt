# Oni app — installation

## Contenu
PWA mobile de suivi sportif et nutritionnel. Interface en français, thème noir/rouge.
Données locales dans IndexedDB. Export/import JSON disponible dans Paramètres.

## Mise en ligne pour installer sur Android
Une PWA doit être servie en HTTPS (ou localhost en développement). Ne pas ouvrir `index.html` directement depuis le gestionnaire de fichiers.

### Option simple : GitHub Pages
1. Crée un compte sur https://github.com si tu n'en as pas.
2. Crée un dépôt public nommé `oni-app`.
3. Décompresse ce dossier sur ton PC.
4. Envoie tous les fichiers et dossiers du projet à la racine du dépôt (`index.html`, `app.js`, `style.css`, `manifest.webmanifest`, `sw.js`, `icons/`).
5. Dans GitHub : Settings → Pages → Build and deployment → Deploy from a branch.
6. Choisis `main` et `/ (root)`, puis Save.
7. Attends la publication. Ton adresse sera du type `https://TON-PSEUDO.github.io/oni-app/`.

### Installation sur Android
1. Ouvre l'adresse HTTPS de ton Oni app dans Google Chrome.
2. Appuie sur ⋮ (menu).
3. Choisis « Installer l'application » ou « Ajouter à l'écran d'accueil ».
4. Confirme. L'icône Oni app apparaîtra sur ton téléphone.

## Important
- Garde le même navigateur pour retrouver les données locales.
- Ne vide pas les données du site/navigateur sans avoir exporté une sauvegarde.
- Les données alimentaires recherchées utilisent Open Food Facts et nécessitent Internet.
- Le scanner utilise une recherche par code-barres saisie manuellement dans cette V1 ; l'accès caméra pourra être ajouté dans une prochaine version.
- Les photos sont stockées localement dans IndexedDB. Elles peuvent occuper de l'espace.
- La recherche Open Food Facts est en ligne ; les aliments déjà enregistrés restent disponibles hors ligne.
