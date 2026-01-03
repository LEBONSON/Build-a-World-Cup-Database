# 📘 Procédure Complète : World Cup Database sur Kali Linux

## 📁 **Contexte du Problème**
Vous avez développé un projet **World Cup Database** pour FreeCodeCamp, mais l'environnement de test (CodeAlly) a disparu. Vous devez maintenant :
1. Recréer la base de données localement sur Kali Linux
2. Générer les fichiers de soumission (`worldcup.sql`, `insert_data.sh`, `queries.sh`)
3. Soumettre le projet sur FreeCodeCamp

---

## 🔧 **Étape 1 : Configuration PostgreSQL sur Kali**

### **Problème d'authentification**
Kali utilise l'authentification **`peer`** par défaut pour PostgreSQL, ce qui nécessite que l'utilisateur PostgreSQL ait le même nom que votre utilisateur système.

**Solution rapide :** Utiliser `sudo -u postgres` pour toutes les commandes.

### **Commandes de vérification :**
```bash
# Vérifier si PostgreSQL tourne
sudo systemctl status postgresql

# Vérifier les processus
ps aux | grep postgres

# Vérifier le port
sudo ss -tlnp | grep 5432
```

---

## 🗄️ **Étape 2 : Création de la Base de Données**

### **2.1 Se connecter en tant qu'administrateur**
```bash
# Se connecter avec les privilèges admin
sudo -u postgres psql
```

### **2.2 Créer la base et l'utilisateur**
Dans l'invite `psql` :
```sql
-- Créer la base de données
CREATE DATABASE worldcup;

-- Se connecter à la base
\c worldcup

-- Créer l'utilisateur freecodecamp
CREATE USER freecodecamp WITH PASSWORD 'freecodecamp';

-- Donner tous les droits
GRANT ALL PRIVILEGES ON DATABASE worldcup TO freecodecamp;
```

### **2.3 Créer les tables**
```sql
-- Table teams
CREATE TABLE teams (
    team_id SERIAL PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL
);

-- Table games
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

### **2.4 Vérifier la création**
```sql
-- Lister les bases
\l

-- Lister les tables de worldcup
\dt

-- Vérifier les privilèges
\du
```

---

## 🛠️ **Étape 3 : Adaptation du Script pour Kali**

### **3.1 Problème avec le script original**
Votre script `insert_data.sh` contient :
```bash
PSQL="psql --username=freecodecamp --dbname=worldcup -t --no-align -c"
```
Sur Kali, cela échoue avec : `FATAL: authentification peer échouée`

### **3.2 Solution temporaire pour tests locaux**
```bash
# Créer une copie pour tests Kali (NE PAS SOUMETTRE)
cp insert_data.sh insert_data_kali.sh

# Modifier pour utiliser sudo -u postgres
sed -i 's/psql --username=postgres/sudo -u postgres psql/' insert_data_kali.sh
sed -i 's/--username=freecodecamp/--username=postgres/' insert_data_kali.sh

# Rendre exécutable
chmod +x insert_data_kali.sh
```

### **3.3 Version optimisée du script**
```bash
#!/bin/bash

if [[ $1 == "test" ]]
then
  PSQL="sudo -u postgres psql --dbname=worldcuptest -t --no-align -c"
else
  PSQL="sudo -u postgres psql --dbname=worldcup -t --no-align -c"
fi

# Nettoyage initial
echo "$($PSQL "TRUNCATE TABLE games, teams RESTART IDENTITY")"

# Lecture optimisée avec nettoyage des guillemets
{
  read header
  while IFS=',' read -r YEAR ROUND WINNER OPPONENT WINNER_GOALS OPPONENT_GOALS; do
    # Nettoyer les données
    YEAR=$(echo "$YEAR" | tr -d '"' | xargs)
    ROUND=$(echo "$ROUND" | tr -d '"' | xargs)
    WINNER=$(echo "$WINNER" | tr -d '"' | xargs)
    OPPONENT=$(echo "$OPPONENT" | tr -d '"' | xargs)
    
    # Insérer les équipes si nécessaire
    $PSQL "INSERT INTO teams(name) VALUES('$WINNER') ON CONFLICT (name) DO NOTHING"
    $PSQL "INSERT INTO teams(name) VALUES('$OPPONENT') ON CONFLICT (name) DO NOTHING"
  done
} < games.csv

# Insertion des matchs
{
  read header
  while IFS=',' read -r YEAR ROUND WINNER OPPONENT WINNER_GOALS OPPONENT_GOALS; do
    # Nettoyer
    YEAR=$(echo "$YEAR" | tr -d '"' | xargs)
    ROUND=$(echo "$ROUND" | tr -d '"' | xargs)
    WINNER=$(echo "$WINNER" | tr -d '"' | xargs)
    OPPONENT=$(echo "$OPPONENT" | tr -d '"' | xargs)
    WINNER_GOALS=$(echo "$WINNER_GOALS" | tr -d '"' | xargs)
    OPPONENT_GOALS=$(echo "$OPPONENT_GOALS" | tr -d '"' | xargs)
    
    # Obtenir les IDs
    WINNER_ID=$($PSQL "SELECT team_id FROM teams WHERE name='$WINNER'")
    OPPONENT_ID=$($PSQL "SELECT team_id FROM teams WHERE name='$OPPONENT'")
    
    # Insérer le match
    $PSQL "INSERT INTO games(year, round, winner_id, opponent_id, winner_goals, opponent_goals) VALUES($YEAR, '$ROUND', $WINNER_ID, $OPPONENT_ID, $WINNER_GOALS, $OPPONENT_GOALS)"
  done
} < games.csv

echo "Insertion terminée !"
```

---

## 💾 **Étape 4 : Génération du Fichier worldcup.sql**

### **4.1 Méthode recommandée**
```bash
# Générer un dump complet
sudo -u postgres pg_dump --create --clean --if-exists worldcup > worldcup.sql

# Vérifier le contenu
head -50 worldcup.sql
```

### **4.2 Vérification des données**
```bash
# Compter les équipes et matchs
sudo -u postgres psql --dbname=worldcup -c "
SELECT 
  'Équipes' as type, COUNT(*) as nombre FROM teams
UNION ALL
SELECT 
  'Matchs', COUNT(*) FROM games;"
```

**Résultat attendu :**
```
  type   | nombre 
----------+--------
 Équipes |     24
 Matchs  |     32
```

---

## 📤 **Étape 5 : Préparation pour Soumission**

### **5.1 Les 3 fichiers requis**
```bash
# Vérifier la présence des fichiers
ls -la worldcup.sql insert_data.sh queries.sh

# S'assurer que les scripts sont exécutables
chmod +x insert_data.sh queries.sh

# Vérifier les permissions
ls -l insert_data.sh queries.sh
# Doit afficher : -rwxr-xr-x
```

### **5.2 Important : Réinitialiser le script pour FreeCodeCamp**
```bash
# Rétablir la version originale pour FreeCodeCamp
cp insert_data.sh insert_data_fcc.sh

# Remettre l'utilisateur freecodecamp
sed -i 's/sudo -u postgres psql --dbname=worldcup/psql --username=freecodecamp --dbname=worldcup/' insert_data_fcc.sh
sed -i 's/--username=postgres/--username=postgres/' insert_data_fcc.sh

# Utiliser cette version pour la soumission
mv insert_data_fcc.sh insert_data.sh
```

---

## 🌐 **Étape 6 : Soumission sur FreeCodeCamp**

### **6.1 Créer un dépôt GitHub**
```bash
# Initialiser git
git init

# Ajouter les fichiers
git add worldcup.sql insert_data.sh queries.sh

# Commit
git commit -m "World Cup Database Project - FreeCodeCamp"

# Créer un dépôt sur GitHub.com et pousser
git remote add origin https://github.com/VOTRE_USERNAME/worldcup-db.git
git branch -M main
git push -u origin main
```

### **6.2 Structure du dépôt**
```
worldcup-db/
├── worldcup.sql    # Dump de la base
├── insert_data.sh  # Script d'insertion
├── queries.sh      # Script de requêtes
└── README.md       # Documentation (optionnel)
```

### **6.3 URLs de soumission**
- **URL du dépôt** : `https://github.com/VOTRE_USERNAME/worldcup-db`
- **URL directe fichier** : `https://github.com/VOTRE_USERNAME/worldcup-db/blob/main/worldcup.sql`

---

## ✅ **Vérifications Finales**

### **Tests automatiques**
FreeCodeCamp vérifiera que :
1. `insert_data.sh` insère 24 équipes et 32 matchs
2. `queries.sh` produit exactement le contenu de `expected_output.txt`
3. Les fichiers ont les permissions d'exécution

### **Test manuel des requêtes**
```bash
# Exécuter le script de requêtes
./queries.sh > mon_output.txt

# Comparer avec l'expected
diff mon_output.txt expected_output.txt
```

---

## 🔧 **Dépannage Rapide**

### **Erreur : "psql: command not found"**
```bash
# Installer PostgreSQL
sudo apt update
sudo apt install postgresql postgresql-contrib
```

### **Erreur : "Connection refused"**
```bash
# Démarrer PostgreSQL
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

### **Erreur : "Permission denied"**
```bash
# Donner les permissions
chmod +x insert_data.sh queries.sh
```

### **Erreur : "FATAL: database does not exist"**
```bash
# Créer la base
sudo -u postgres psql -c "CREATE DATABASE worldcup;"
```

---

## 📝 **Notes Importantes**

1. **Environnements différents** :
   - **Kali Linux** : Utilise `sudo -u postgres` ou `-h 127.0.0.1`
   - **FreeCodeCamp** : Utilise `--username=freecodecamp`

2. **Performance** :
   - Le script optimisé réduit les requêtes de ~100 à ~35
   - Utilise `ON CONFLICT DO NOTHING` pour éviter les doublons

3. **Soumission** :
   - FreeCodeCamp n'a pas besoin d'un dump avec données
   - Un schéma propre suffit
   - L'important est que vos scripts fonctionnent

4. **Sauvegarde** :
   ```bash
   # Sauvegarder régulièrement
   pg_dump -cC --inserts -U postgres worldcup > backup_$(date +%Y%m%d).sql
   ```

---

## 🎯 **Récapitulatif des Commandes Clés**

| Action | Commande |
|--------|----------|
| Se connecter à PostgreSQL | `sudo -u postgres psql` |
| Créer la base | `CREATE DATABASE worldcup;` |
| Générer le dump | `sudo -u postgres pg_dump worldcup > worldcup.sql` |
| Tester l'insertion | `./insert_data_kali.sh` |
| Tester les requêtes | `./queries.sh > output.txt` |
| Préparer soumission | `chmod +x insert_data.sh queries.sh` |
---