# Projet de Base de Données de la Coupe du Monde - Instructions

## 📋 Vue d'ensemble du projet
Ce projet consiste à créer une base de données PostgreSQL pour les données des matchs de la Coupe du Monde des trois derniers tours du tournoi depuis 2014. Vous travaillerez sur trois parties principales : création de la base de données, insertion des données et exécution de requêtes.

## 📁 Fichiers fournis
- **games.csv** : Contient les données séparées par des virgules de tous les matchs des trois derniers tours depuis 2014
- **insert_data.sh** : Modèle de script pour insérer les données dans la base de données
- **queries.sh** : Modèle de script pour interroger la base de données
- **expected_output.txt** : Résultats attendus pour toutes les requêtes

## 🗂️ Structure du projet

### Partie 1 : Créer la base de données
1. **Se connecter à PostgreSQL :**
   ```bash
   psql --username=freecodecamp --dbname=postgres
   ```
2. **Créer la base de données :**
   ```sql
   CREATE DATABASE worldcup;
   ```
3. **Se connecter à la base de données :**
   ```sql
   \c worldcup
   ```

### Schéma de la base de données requis
**Table : teams**
- `team_id` : SERIAL (Clé primaire)
- `name` : VARCHAR (UNIQUE, NOT NULL)

**Table : games**
- `game_id` : SERIAL (Clé primaire)
- `year` : INT (NOT NULL)
- `round` : VARCHAR (NOT NULL)
- `winner_id` : INT (NOT NULL, Clé étrangère référençant teams.team_id)
- `opponent_id` : INT (NOT NULL, Clé étrangère référençant teams.team_id)
- `winner_goals` : INT (NOT NULL)
- `opponent_goals` : INT (NOT NULL)

**Contraintes :**
- Toutes les colonnes doivent avoir la contrainte NOT NULL
- Les clés étrangères doivent référencer la table teams

### Partie 2 : Insérer les données
Complétez le script `insert_data.sh` pour :
- Effacer les données existantes avec : `TRUNCATE TABLE games, teams;`
- Insérer toutes les équipes uniques de games.csv dans la table `teams` (24 lignes attendues)
- Insérer tous les matchs de games.csv (sauf l'en-tête) dans la table `games` (32 lignes attendues)
- Utiliser la variable PSQL pour les requêtes : `$($PSQL "<requête_ici>")`
- **Note sur les performances :** Les tests ont une limite de 20 secondes. Optimisez votre script pour minimiser les requêtes à la base de données.

### Partie 3 : Interroger la base de données
Complétez le script `queries.sh` pour :
- Remplir chaque commande `echo` vide avec la requête SQL appropriée
- Utiliser la variable PSQL : `$($PSQL "<requête_ici>")`
- La sortie doit correspondre exactement à `expected_output.txt` (notez le formatage des décimales)
- Testez d'abord vos requêtes dans psql avant de les ajouter au script

## ✅ Exigences de validation
1. La base de données nommée `worldcup` doit exister
2. Les tables `teams` et `games` doivent avoir la structure correcte avec toutes les contraintes
3. Les fichiers de script doivent avoir les permissions d'exécution :
   ```bash
   chmod +x insert_data.sh queries.sh
   ```
4. La table teams doit contenir 24 équipes uniques
5. La table games doit contenir 32 enregistrements de matchs
6. Toutes les requêtes doivent produire une sortie correspondant à `expected_output.txt`

## 💾 Instructions de sauvegarde
Pour sauvegarder votre base de données en quittant la machine virtuelle :
```bash
pg_dump -cC --inserts -U freecodecamp worldcup > worldcup.sql
```

Pour restaurer votre base de données :
```bash
psql -U postgres < worldcup.sql
```

## 🚀 Exigences de soumission
Après avoir passé tous les tests :
1. Sauvegardez le dump de la base de données : `worldcup.sql`
2. Sauvegardez les versions finales de : `insert_data.sh` et `queries.sh`
3. Téléchargez tous les fichiers dans un dépôt public
4. Soumettez l'URL du dépôt sur freeCodeCamp.org

## 📝 Conseils et notes
- Testez vos requêtes SQL dans le terminal interactif psql avant de les ajouter aux scripts
- Assurez-vous que les relations de clés étrangères sont correctement établies
- Portez attention aux exigences d'arrondi dans les requêtes (2 décimales là où spécifié)
- L'ordre des équipes dans les listes est important - correspondre exactement à la sortie attendue
- Utilisez les clauses `ON CONFLICT` lors de l'insertion des équipes pour gérer les doublons
- Envisagez d'utiliser des tableaux associatifs en bash pour mapper efficacement les noms d'équipes aux IDs

## 🔧 Dépannage des problèmes courants
- **Erreur "before all" hook** : Peut indiquer des problèmes de timeout. Essayez d'augmenter le timeout des tests :
  ```bash
  sed 's/20000/120000/' -i /home/codeally/project/.freeCodeCamp/package.json
  ```
- **Erreurs de permission** : Assurez-vous que les scripts sont exécutables avec `chmod +x`
- **Violations de clé étrangère** : Vérifiez que les équipes sont insérées avant les matchs
- **Incompatibilité de sortie** : Vérifiez l'arrondi et l'ordre dans vos requêtes

**Bonne chance avec votre projet de Base de Données de la Coupe du Monde !** ⚽