# Mini-Entreprises — Prototype 0.1

Prototype frontend statique pour la plateforme de gestion des mini-entreprises du collège.

## Lancer le prototype
Ouvrir `index.html` dans un navigateur. Aucun serveur n'est nécessaire pour cette maquette.

## Publier l'interface sur GitHub Pages
1. Créer un dépôt GitHub.
2. Ajouter `index.html` et le dossier `assets/`.
3. Dans les paramètres du dépôt, ouvrir **Pages**.
4. Choisir la branche principale et le dossier `/ (root)`.
5. Enregistrer et attendre la publication.

## Important : ce prototype n'est PAS encore un système sécurisé
- Les profils et entreprises du sélecteur sont des données fictives.
- Il n'y a pas de vraie connexion, de base de données ni de comptes.
- Le changement d'espace sert uniquement à montrer les différentes interfaces.
- Les permissions visuelles côté navigateur ne protègent pas les données.
- Ne pas y saisir de vrais noms, mots de passe ou informations scolaires.

## Architecture de production à construire
GitHub Pages héberge uniquement le frontend statique. Il faudra un backend séparé pour :
- authentifier les utilisateurs ;
- appliquer les rôles et permissions côté serveur ;
- vérifier l'appartenance de chaque utilisateur à son entreprise ;
- isoler les données de chaque entreprise dans la base de données ;
- stocker les mots de passe sous forme de hachages adaptés ;
- utiliser des requêtes SQL paramétrées ;
- conserver les secrets uniquement dans l'environnement serveur.

Les identifiants de base de données, clés privées et secrets ne doivent jamais être placés dans le dépôt frontend ou dans le JavaScript livré au navigateur.

## Fichiers
- `index.html` : structure de l'application.
- `assets/styles.css` : design responsive.
- `assets/app.js` : navigation et données fictives de démonstration.
