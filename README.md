# 🌍 GeoBet — Conquiers le monde

**GeoBet** est un jeu web multijoueur de conquête mondiale et de gestion économique sur un globe en 3D. Achetez des pays, encaissez des revenus quotidiens, tentez votre chance à la roue de la fortune et dominez le classement mondial !

🔗 **Jouer en ligne :** [https://github.io](https://github.io)

---

## ✨ Fonctionnalités du jeu

* **🌐 Globe interactif :** Explorez la carte en 3D (rotation à la souris/au doigt, zoom via molette ou boutons `+/-`) et cliquez sur un pays pour l'acquérir.
* **💰 Économie & Revenus :**
  * Gain quotidien automatique de **+100 €**.
  * Revenus passifs générés chaque jour par vos pays.
  * **Bonus de continent :** Possédez tous les pays d'un continent pour **doubler (×2)** leurs revenus.
* **🎡 Roue de la fortune :** Misez vos gains (`½`, `×2`, `Tout`) avec des multiplicateurs allant de **×0 à ×4**.
* **🏆 Classement & Journal en direct :** Suivez l'évolution des joueurs et le fil des conquêtes en temps réel.
* **👤 Comptes :** Connexion **Google** (synchronisée sur tous vos appareils) ou mode **Invité** (sauvegardé localement dans le navigateur).

---

## 📂 Architecture du projet

Le jeu fonctionne en site statique autonome (HTML/JS). Les comptes et les données partagées (pays, soldes, journal, événements) passent par **Firebase** (offre gratuite Spark).

* `index.html` — Le jeu complet (interface et logique client).
* `firebase-config.js` — Configuration Firebase *(à remplir)*.
* `firestore.rules` — Règles de sécurité de la base de données *(à coller dans Firebase)*.
* `README.md` — Documentation du projet.

---

## 🚀 Installation et déploiement

### 1. Créer le projet Firebase (5 min)
1. Rendez-vous sur la [Console Firebase](https://console.firebase.google.com) → **Ajouter un projet** *(Analytics inutile)*.
2. **Build → Firestore Database** → **Créer une base de données** *(mode production, région Europe)*.
3. **Build → Authentication → Commencer → Sign-in method** : activez **Google** et **Anonyme**.
4. **Paramètres du projet (⚙) → Vos applications → icône Web `</>`** : enregistrez l'app et copiez l'objet `firebaseConfig` dans `firebase-config.js`.
5. **Firestore → Règles** : collez le contenu de `firestore.rules`, puis cliquez sur **Publier**.

### 2. Tester en local dans VS Code
> ⚠️ **Attention :** Ne double-cliquez pas directement sur `index.html` (la connexion Google ne fonctionne pas en `file://`).

* **Option A (VS Code) :** Installez l'extension **Live Server**, faites un clic droit sur `index.html` → *Open with Live Server* (`http://127.0.0.1:5500`).
* **Option B (Python) :** Lancez `python -m http.server` dans le dossier du projet puis ouvrez `http://localhost:8000`.

*(Note : `localhost` est déjà autorisé par défaut par Firebase).*

### 3. Mettre en ligne sur GitHub Pages
1. Créez un dépôt GitHub et envoyez les 4 fichiers (`index.html`, `firebase-config.js`, `firestore.rules`, `README.md`) à la racine.
2. Allez dans **Settings → Pages → Deploy from a branch** → sélectionnez `main` / `(root)`.
3. **Autoriser le domaine dans Firebase :** Allez dans *Authentication → Settings → Authorized domains → Add domain* et ajoutez `maelroques2011-rgb.github.io` *(indispensable pour que la connexion Google fonctionne en ligne)*.

---

## 🛠 Administration

### Obtenir les droits administrateur
1. Connectez-vous une première fois sur le jeu.
2. Allez dans **Firebase → Authentication → Users** et copiez votre **UID**.
3. Allez dans **Firebase → Firestore → Démarrer une collection** :
   * **Nom de la collection :** `admins`
   * **ID du document :** `<votre UID>`
   * **Champ :** ajoutez un champ quelconque (ex. `ok = true`).
4. Rechargez le jeu : le bouton **🔒 Administration** apparaît. Au premier clic, créez votre mot de passe admin (seconde protection par-dessus vos droits).

### Mot de passe admin oublié
Dans **Firestore**, supprimez le document `data / users / <votre UID> / adminauth`, rechargez le jeu, puis recréez un nouveau mot de passe.

---

## ℹ️ Bon à savoir

* **Sécurité :** Comme tout jeu 100 % navigateur, les soldes sont gérés côté client. En revanche, les règles `firestore.rules` bloquent strictement les actions admin non autorisées, le changement de pseudo/couleur définitif et la modification des pays des autres joueurs.
* **Comptes invités :** Un compte « invité » est lié au navigateur. Si l'utilisateur vide son cache/ses données de navigation, il perd sa progression. La connexion Google permet d'éviter ce problème.
* **Quotas :** L'offre gratuite (Spark) de Firebase suffit largement pour héberger une partie entre amis.
