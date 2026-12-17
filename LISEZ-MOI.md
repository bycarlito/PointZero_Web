# Tir de précision – version web installable (iPhone et Android)

## Mettre l'appli en ligne (gratuit, ~10 minutes)
1. Crée un compte gratuit sur github.com, puis un nouveau dépôt **public** (bouton « New »).
   Une page gratuite exige un dépôt public ; il ne contient que le code, jamais les séances de personne.
2. « Add file » > « Upload files » : glisse tous les fichiers de ce dossier (à la racine du dépôt, pas dans un sous-dossier), puis « Commit changes ».
3. « Settings » > « Pages » > « Source : Deploy from a branch » > branche `main` (ou `master`), dossier `/ (root)` > « Save ».
4. Après 1 à 2 minutes, l'adresse apparaît en haut de la page Pages : `https://TON-PSEUDO.github.io/NOM-DU-DEPOT/`.
   C'est ce lien que tu envoies à tes copains.

## Installer sur iPhone
1. Ouvrir le lien dans **Safari**.
2. Bouton Partager > « Sur l'écran d'accueil » > Ajouter.
3. Utiliser ensuite **uniquement l'icône de l'écran d'accueil** : ses données sont séparées de celles de Safari.

## Installer sur Android
Chrome > menu ⋮ > « Ajouter à l'écran d'accueil » (ou « Installer l'application »).

## Mettre à jour
Remplace `index.html` dans le dépôt (« Add file » > « Upload files », même nom). Les téléphones récupèrent
la nouvelle version à la prochaine ouverture avec du réseau.
Si tu modifies aussi d'autres fichiers, change le numéro dans `sw.js` (`tir-v1` devient `tir-v2`).

## Sauvegarde
Historique > Exporter, régulièrement. Les séances sont stockées dans le téléphone, pas en ligne.
