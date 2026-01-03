# World Cup Database Project - Instructions

## 📋 Project Overview
This project involves creating a PostgreSQL database for World Cup match data from the final three rounds of the tournament since 2014. You'll work with three main parts: database creation, data insertion, and query execution.

## 📁 Provided Files
- **games.csv**: Contains comma-separated data of all games from the final three rounds since 2014
- **insert_data.sh**: Script template for inserting data into the database
- **queries.sh**: Script template for querying the database  
- **expected_output.txt**: Expected results for all queries

## 🗂️ Project Structure

### Part 1: Create the Database
1. **Log into PostgreSQL:**
   ```bash
   psql --username=freecodecamp --dbname=postgres
   ```
2. **Create the database:**
   ```sql
   CREATE DATABASE worldcup;
   ```
3. **Connect to the database:**
   ```sql
   \c worldcup
   ```

### Database Schema Requirements
**Table: teams**
- `team_id`: SERIAL (Primary Key)
- `name`: VARCHAR (UNIQUE, NOT NULL)

**Table: games**
- `game_id`: SERIAL (Primary Key)
- `year`: INT (NOT NULL)
- `round`: VARCHAR (NOT NULL)
- `winner_id`: INT (NOT NULL, Foreign Key referencing teams.team_id)
- `opponent_id`: INT (NOT NULL, Foreign Key referencing teams.team_id)
- `winner_goals`: INT (NOT NULL)
- `opponent_goals`: INT (NOT NULL)

**Constraints:**
- All columns must have NOT NULL constraint
- Foreign keys must reference the teams table

### Part 2: Insert the Data
Complete the `insert_data.sh` script to:
- Clear existing data with: `TRUNCATE TABLE games, teams;`
- Insert all unique teams from games.csv into the `teams` table (24 rows expected)
- Insert all games from games.csv (excluding header) into the `games` table (32 rows expected)
- Use the PSQL variable for queries: `$($PSQL "<query_here>")`
- **Performance Note:** Tests have a 20-second limit. Optimize your script to minimize database queries.

### Part 3: Query the Database
Complete the `queries.sh` script to:
- Fill in each empty `echo` command with the appropriate SQL query
- Use the PSQL variable: `$($PSQL "<query_here>")`
- Output must match `expected_output.txt` exactly (note decimal place formatting)
- Test queries in psql first before adding to the script

## ✅ Validation Requirements
1. Database named `worldcup` must exist
2. Tables `teams` and `games` must have correct structure with all constraints
3. Script files must have executable permissions:
   ```bash
   chmod +x insert_data.sh queries.sh
   ```
4. Teams table must contain 24 unique teams
5. Games table must contain 32 game records
6. All queries must produce output matching `expected_output.txt`

## 💾 Backup Instructions
To save your database when leaving the virtual machine:
```bash
pg_dump -cC --inserts -U freecodecamp worldcup > worldcup.sql
```

To restore your database:
```bash
psql -U postgres < worldcup.sql
```

## 🚀 Submission Requirements
After passing all tests:
1. Save the database dump: `worldcup.sql`
2. Save final versions of: `insert_data.sh` and `queries.sh`
3. Upload all files to a public repository
4. Submit the repository URL on freeCodeCamp.org

## 📝 Tips & Notes
- Test your SQL queries in the psql interactive terminal before adding to scripts
- Ensure foreign key relationships are correctly established
- Pay attention to rounding requirements in queries (2 decimal places where specified)
- The order of teams in lists matters - match expected output exactly
- Use `ON CONFLICT` clauses when inserting teams to handle duplicates gracefully
- Consider using associative arrays in bash to map team names to IDs efficiently

## 🔧 Troubleshooting Common Issues
- **"before all" hook error**: May indicate timeout issues. Try increasing test timeout:
  ```bash
  sed 's/20000/120000/' -i /home/codeally/project/.freeCodeCamp/package.json
  ```
- **Permission errors**: Ensure scripts are executable with `chmod +x`
- **Foreign key violations**: Verify teams are inserted before games
- **Output mismatch**: Check rounding and ordering in your queries

**Good luck with your World Cup Database project!** ⚽