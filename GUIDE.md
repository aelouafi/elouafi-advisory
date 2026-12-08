# Mettre le site en ligne avec GitHub Pages (gratuit)

Le site tient dans **deux fichiers** : `index.html` (français) et `en.html` (anglais). Pas besoin d'installer quoi que ce soit.

## Méthode simple (sans VS Code)

1. Créez un compte sur https://github.com si ce n'est pas fait.
2. En haut à droite, cliquez sur **+** puis **New repository**.
3. Nom du dépôt : par exemple `site-cabinet`. Cochez **Public**, puis **Create repository**.
4. Sur la page du dépôt, cliquez sur **uploading an existing file**, glissez `index.html` et `en.html`, puis **Commit changes**.
5. Allez dans **Settings** puis **Pages** (menu de gauche).
6. Sous **Branch**, choisissez `main` et le dossier `/ (root)`, puis **Save**.
7. Attendez une à deux minutes et rafraîchissez : l'adresse du site apparaît, du type
   `https://votre-nom.github.io/site-cabinet/`.

## Avec VS Code

1. Ouvrez le dossier qui contient `index.html` dans VS Code.
2. Icône **Source Control** (à gauche) puis **Publish to GitHub**, choisissez **public**.
3. Faites ensuite les étapes 5 à 7 ci-dessus sur le site de GitHub.
4. Après chaque modification : écrivez un message dans Source Control, cliquez **Commit**, puis **Sync Changes**. Le site se met à jour en une minute environ.

## Personnaliser

- Cherchez « Nom du Cabinet » et « exemple » dans `index.html` et remplacez par vos informations.
- Les couleurs sont en haut du fichier (`--main` pour la couleur principale).
- Les services se modifient dans la liste `services` en bas du fichier.

## Recevoir les messages du formulaire

Pour l'instant le formulaire est une démonstration. Pour recevoir les messages par e-mail, on pourra le relier gratuitement à un service comme Formspree.

## Nom de domaine (plus tard)

Vous pourrez acheter un domaine (par exemple `moncabinet.ma`) et le relier dans **Settings > Pages > Custom domain**.
