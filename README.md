# Number Guessing Game 🧮

A command line number guessing game written in Bash. The game generates a random number between 1 and 1000 and asks the player to guess it. Player statistics such as total games played and best score are stored in a PostgreSQL database.

## Features

- Random number generation between 1 and 1000
- Username based player tracking
- Stores player statistics in PostgreSQL
- Tracks:
  - Total games played
  - Best game based on fewest guesses
- Input validation for non integer guesses
- Command line interface using Bash

## Tech Stack

- Bash
- PostgreSQL
- Git

## Project Structure

```
number_guessing_game
│
├── number_guess.sh
├── number_guess.sql
└── README.md
```

## Requirements

- Bash
- PostgreSQL
- Git

## Database Setup

Open PostgreSQL:

```
psql --username=freecodecamp --dbname=postgres
```

Create the project database:

```
CREATE DATABASE number_guess;
```

Connect to the database:

```
\c number_guess
```

Create the users table:

```
CREATE TABLE users (
  user_id SERIAL PRIMARY KEY,
  username VARCHAR(22) UNIQUE NOT NULL,
  games_played INT NOT NULL DEFAULT 0,
  best_game INT
);
```

Exit PostgreSQL:

```
\q
```

## Script Setup

Make the script executable:

```
chmod +x number_guess.sh
```

## Running the Game

Run the script:

```
./number_guess.sh
```

Example gameplay:

```
Enter your username:
Joseph

Welcome, Joseph! It looks like this is your first time here.

Guess the secret number between 1 and 1000:
500
It's lower than that, guess again:
250
It's higher than that, guess again:
300
You guessed it in 3 tries. The secret number was 300. Nice job!
```

If the user has played before:

```
Welcome back, Joseph! You have played 3 games, and your best game took 4 guesses.
```

## How It Works

1. The script prompts the user for a username.
2. The database checks if the username exists.
3. If new, the user is welcomed as a first time player.
4. If returning, the game shows previous statistics.
5. A random number between 1 and 1000 is generated.
6. The player guesses until the correct number is entered.
7. The database updates the user's statistics.

## Saving the Database

To create a backup of the database:

```
pg_dump -cC --inserts -U freecodecamp number_guess > number_guess.sql
```

To restore the database:

```
psql -U postgres < number_guess.sql
```

## Git Commit History Requirements

The project includes multiple commits such as:

- Initial commit
- feat: add database connection and username prompt
- feat: add random number generation
- feat: implement guessing loop
- fix: correct guess counting
- refactor: clean up script

## Author

Joseph Baguio

Computer Science student focused on data engineering, SQL, and cloud data pipelines.
