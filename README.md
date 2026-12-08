# Projet IPS
```
le main.py lit les 2 fichiers data calcule pour les collèges et les lycées du Rhône: le nombre d'étableiisements, l'IPS moyen, median, mini et maxi
```

## Les données
```
Les données sont copiées dans data.
Le fichier ips-colleges-rhone.csv recence tous les collèges du Rhône
Le fichier ips-lycees-rhone.csv recence tous les lycées du Rhône
Chaque ligne représent un établissement.
La source (DEPP, data.education.gouv.fr), la licence (Licence Ouverte 2.0)
```

## Installer
```
Dans C créer le dossier projets
Créer le sous-dossier projet_ips
Créer l'environnement virtuel avec uv venv
Activer l'environnement virtuel avec: .venv\Scripts\activate
installer Pandes en utilisant requirements.txt : uv pip install -r requirements.txt
```

## Lancer
```
lire le main avec uv run python main.py
la sortie attendue est un tableau à 3 lignes (entetes, colleges, lyncées) et 6 colonnes (index, niveau, nb etablissements, ips_moyen, ips_median, ips_min, ips_max)
```

## Résultats
| niveau | etablissements | ips_moyen | ips_median | ips_min | ips_max |
| :--- | :---: | :---: | :---: | :---: | :---: |
| collèges | 173 | 110.8 | 110.5 | 69.1 | 154.1 |
| lycées | 115 | 112.1 | 114.7 | 69.6 | 153.3 |
```
Il y a plus de collèges que de lycées. L'IPS est équivalent entre les 2 types d'établissements.
```