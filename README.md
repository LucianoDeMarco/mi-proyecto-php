# Turn-Based Card Game

[Versión en español](README.es.md)

Group project built together with [Fercho125](https://github.com/Fercho125) to practice Full Stack development.

## Description

A turn-based card game where each player builds a deck of 5 cards (based on Pokémon, each with a type: Fire, Water, Earth, Normal, Flying, Rock or Grass) and plays against the computer. Every turn, one of your cards faces one of your rival's: the card with the higher attack wins, and type advantages (for example, Water beats Fire, Grass beats Earth) boost the attack, much like the type system in the Pokémon games.

## Features

- Sign-up and login with JWT authentication.
- Profile editing.
- Custom 5-card decks, with card filters by name and type.
- Turn-based matches against the computer, with type advantages.
- Resume a match in progress.
- General statistics of the matches played.

## Architecture and technologies

**Frontend** — React + Vite
- Session handling with Context API (`AuthContext`).
- Service layer split by domain (`apiAuth`, `apiMazos`, `apiPartida`, `apiEstadisticas`), so components don't call the API directly.

**Backend** — PHP + Slim Framework 4
- REST API with JWT authentication (`firebase/php-jwt`).
- Passwords hashed with `password_hash` (bcrypt).
- MySQL/MariaDB storage through PDO.
- CORS configured so the frontend can use the API.

**Database** — MySQL/MariaDB (`pokemones`)
- 8 tables: `usuario` (users), `carta` (cards), `atributo` (types), `gana_a` (type advantages), `mazo` and `mazo_carta` (decks), `partida` and `jugada` (matches and turns).

## How to run it

1. Requirements: PHP 8+, Composer, Node.js and a MySQL/MariaDB server (for example, XAMPP).
2. Backend:
   - Run `composer install` inside the `src` folder.
   - Create a database called `pokemones` and import `database/schema.sql`. It creates the tables and loads the 30 base cards, their types and advantages, and the computer's deck.
   - Copy `src/public/.env.example` to `src/public/.env` and set your own key in `JWT_SECRET`. The API won't start without it.
   - Start the server: `php -S localhost:8000 -t src/public`.
3. Frontend:
   - `cd mi-proyecto`
   - `npm install`
   - `npm run dev`

The API connects to MySQL on `localhost` as `root` with no password (the XAMPP default). You can change this in `src/public/Conexion.php`.

## Author

Luciano De Marco (with [Fercho125](https://github.com/Fercho125)) — [GitHub](https://github.com/LucianoDeMarco) · [LinkedIn](https://www.linkedin.com/in/luciano-de-marco-88b99836a)
