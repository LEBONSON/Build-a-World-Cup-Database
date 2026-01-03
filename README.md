# World Cup Database

Ce projet fait partie du **curriculum freeCodeCamp – Relational Database**.  
L’objectif est de créer une base de données PostgreSQL contenant les matchs des phases finales de la Coupe du Monde 2014 et 2018, d’y insérer les données depuis un fichier CSV, puis d’exécuter des requêtes SQL précises.

---

## Instructions

### Prérequis

- PostgreSQL installé
- Accès au terminal Bash
- Utilisateur PostgreSQL `freecodecamp`
- Environnement de travail freeCodeCamp (VM ou local)

---

### Étape 1 : Créer la base de données

Les tests freeCodeCamp **supposent que la base existe déjà**.  
Elle **ne doit pas** être créée par les scripts.

1. Se connecter à PostgreSQL :
```bash
psql --username=freecodecamp --dbname=postgres
```

2. Créer la base de données :
```bash

CREATE DATABASE worldcup;
```

Se connecter à la base :
```bash

\c worldcup
```
### Étape 2 : Créer les tables

Créer les tables teams et games avec les contraintes demandées :
```bash

CREATE TABLE teams (
  team_id SERIAL PRIMARY KEY,
  name VARCHAR(50) UNIQUE NOT NULL
);
```
```bash

CREATE TABLE games (
  game_id SERIAL PRIMARY KEY,
  year INT NOT NULL,
  round VARCHAR(50) NOT NULL,
  winner_id INT NOT NULL REFERENCES teams(team_id),
  opponent_id INT NOT NULL REFERENCES teams(team_id),
  winner_goals INT NOT NULL,
  opponent_goals INT NOT NULL
);

```
Vérifier que les tables existent :
```bash

\d teams
\d games
```
### Étape 3 : Rendre les scripts exécutables

Avant d’exécuter les scripts, vérifier les permissions :
```bash

chmod +x insert_data.sh
chmod +x queries.sh
```
### Étape 4 : Insérer les données

Le script insert_data.sh :

lit le fichier games.csv

insère 24 équipes uniques

insère 32 matchs

ne crée pas la base de données

Exécution :
```bash

./insert_data.sh
```
### Étape 5 : Exécuter les requêtes

Le script queries.sh exécute les requêtes demandées par freeCodeCamp et affiche les résultats.
```bash

./queries.sh
```

Les résultats doivent correspondre exactement au fichier expected_output.txt.

Notes importantes

Si vous quittez la VM freeCodeCamp, la base de données peut être perdue

Il est recommandé de sauvegarder la base :
```bash

pg_dump -cC --inserts -U freecodecamp worldcup > worldcup.sql
```

Pour restaurer la base :
```bash

psql -U postgres < worldcup.sql
```
---
Erreur fréquente

Erreur :

```SUBTASKS 1.1 "before all" hook for ":1 worldcup database should exist```


Cause :
La base worldcup n’existe pas avant le lancement des tests.

Solution :
Créer la base manuellement (voir Étape 1).

Structure du projet
```bash
.
├── games.csv
├── insert_data.sh
├── queries.sh
├── expected_output.txt
└── worldcup.sql (optionnel)
```
---

**Objectifs du projet**

Manipuler PostgreSQL

Utiliser des clés primaires et étrangères

Automatiser l’insertion de données avec Bash

Écrire des requêtes SQL complexes

Respecter strictement un format de sortie attendu

✨ Projet validé lorsque tous les tests freeCodeCamp passent avec succès.
