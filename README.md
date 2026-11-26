# GeoBet — version autonome (VS Code / GitHub Pages)

Le jeu fonctionne en site statique. Les comptes et les données partagées
(pays, soldes, journal, événements) passent par **Firebase** (gratuit, offre Spark).

## Fichiers
- `index.html` — le jeu
- `firebase-config.js` — ta configuration Firebase (à remplir)
- `firestore.rules` — règles de sécurité (à coller dans Firebase)

## 1. Créer le projet Firebase (5 min)
1. https://console.firebase.google.com → **Ajouter un projet** (Analytics inutile).
2. **Build → Firestore Database → Créer une base de données** (mode production, région Europe).
3. **Build → Authentication → Commencer → Sign-in method** : active **Google** et **Anonyme**.
4. **Paramètres du projet (⚙) → Vos applications → icône Web `</>`** : enregistre l'app,
   copie l'objet `firebaseConfig` dans `firebase-config.js`.
5. **Firestore → Règles** : colle le contenu de `firestore.rules`, puis **Publier**.

## 2. Tester dans VS Code
Ne double-clique pas sur `index.html` (la connexion Google ne marche pas en `file://`).
- Installe l'extension **Live Server**, clic droit sur `index.html` → **Open with Live Server**
  (adresse `http://127.0.0.1:5500`), ou lance `python -m http.server` dans le dossier
  puis ouvre `http://localhost:8000`.
- `localhost` est déjà autorisé par Firebase.

## 3. Te donner les droits administrateur
1. Connecte-toi une fois sur le jeu.
2. Firebase → **Authentication → Users** : copie ton **UID**.
3. Firebase → **Firestore → Démarrer une collection** : nom `admins`,
   ID du document = ton UID, ajoute un champ quelconque (ex. `ok` = `true`).
4. Recharge le jeu : le bouton **🔒 Administration** apparaît. Au premier clic,
   tu crées ton mot de passe admin (seconde protection par-dessus tes droits).

Mot de passe oublié : dans Firestore, supprime le document
`data / users / <ton UID> / adminauth`, puis recrée un mot de passe.

## 4. Mettre en ligne sur GitHub Pages
1. Crée un dépôt, envoie les 4 fichiers (`index.html`, `firebase-config.js`,
   `firestore.rules`, `README.md`) à la racine.
2. **Settings → Pages → Deploy from a branch → main / (root)**.
3. Ajoute le domaine du site dans Firebase :
   **Authentication → Settings → Authorized domains → Add domain** → `tonpseudo.github.io`.
   (Sans ça, la connexion Google est refusée sur le site en ligne.)

## À savoir
- Comme tout jeu 100 % navigateur, les soldes sont gérés côté client : un joueur
  technique pourrait tricher sur son propre argent. Les règles Firestore bloquent
  en revanche les actions admin, le changement de pseudo/couleur et la modification
  des pays des autres.
- Un compte « invité » est lié au navigateur : si l'utilisateur vide ses données,
  il perd son compte. Google évite ce problème.
- L'offre gratuite de Firebase suffit largement pour un jeu entre amis.
