# Les langues autochtones

Page Web interactive (scrollytelling) sur les 11 langues et les 55 communautés des Premiers Peuples au Québec.

Projet : Catherine A. Gagnon et Isabel Cayer (Atelier Love & Code)
Unité propriétaire : Le Collaboratoire, chaire de recherche avec les Premiers Peuples en sciences de la mer UQAR-ISMER, en collaboration avec l'équipe de l'Agora.

## Tester en local

Ouvrir le dossier dans VS Code et lancer un serveur local (extension Live Server). Les modules JavaScript ne fonctionnent pas en ouvrant index.html directement.

## Mettre à jour les données

1. Remplacer les CSV de `outils/sources/` en gardant exactement leurs noms de fichiers (avec les traits bas).
2. Lancer `python outils/nettoyage.py`. Le script n'utilise que la bibliothèque standard de Python 3 : rien à installer. Si `python` n'est pas reconnu, utiliser le chemin complet de Python 3.
3. Lire la sortie du script : vérifications par nation, total des membres, communautés dont la langue seconde est à confirmer.

Le script écrit `public/data/` (`donnees.json`, `nations.csv`, `communautes.csv`). Il ne modifie jamais les sources et s'arrête, sans rien écrire, si une valeur de langue seconde n'est pas permise.

Colonnes attendues dans la source des communautés : `id_communaute`, `id_nation`, `nation`, `nom_communaute`, `longitude`, `latitude`, `population_communaute`, `province`, `langue_seconde` (français, anglais ou bilingue), `langue_seconde_source`. Les communautés sont reliées à leur nation par `id_nation`, jamais par le nom.

## Données

- **Population** : nombre total de membres de chaque communauté (résident·es et non-résident·es), selon les données 2025 du gouvernement du Québec ([Populations autochtones du Québec](https://www.quebec.ca/gouvernement/portrait-quebec/premieres-nations-inuits/profil-des-nations/populations-autochtones-du-quebec)). Ces chiffres comptent les membres des nations, pas les personnes qui parlent la langue.
- **Langue seconde** des communautés : lexique des salutations préparé par Catherine A. Gagnon (2024). Les valeurs marquées « à confirmer » dans la colonne `langue_seconde_source` sont en attente de validation.
- **Noms** des nations, des communautés et des langues : référence de la carte « 11 nations autochtones » d'Amnistie internationale et de Mikana (2021). Graphies en cours de validation.
- **Contour du Québec** : [Natural Earth](https://www.naturalearthdata.com/) (Admin 1 – States, Provinces, 1:50 m), domaine public. Pour le régénérer : `python outils/carteQuebec.py` (écrit `public/data/quebec.geojson`).
- **Territoires** (zone D) : en préparation. Les sources seront indiquées ici une fois les territoires validés.

## Licence

Code : MIT (voir LICENSE). Textes et graphisme : CC BY-NC-ND 4.0. Données : licence de chaque source (voir Données).
