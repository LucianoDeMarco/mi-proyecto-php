# Juego de Cartas por Turnos

[English version](README.md)

Proyecto grupal desarrollado junto a [Fercho125](https://github.com/Fercho125) para practicar desarrollo Full Stack.

## Descripción

Juego de cartas por turnos donde cada jugador arma un mazo de 5 cartas (basadas en Pokémon, cada una con un tipo: Fuego, Agua, Tierra, Normal, Volador, Piedra o Planta) y juega contra el sistema. En cada turno se enfrenta una carta propia contra una del rival: gana la que tiene mayor ataque, salvo que exista ventaja de tipo (por ejemplo, Agua le gana a Fuego, Planta le gana a Tierra) — de forma similar al sistema de tipos de los juegos de Pokémon.

## Funcionalidades

- Registro e inicio de sesión de usuarios, con autenticación por JWT.
- Edición de datos del perfil de usuario.
- Armado de mazos personalizados de 5 cartas, con filtro de cartas por nombre y tipo.
- Partidas por turnos contra el sistema, con sistema de ventajas de tipo.
- Reanudar una partida que quedó en curso.
- Estadísticas generales de partidas jugadas.

## Arquitectura y tecnologías

**Frontend** — React + Vite
- Manejo de sesión con Context API (`AuthContext`).
- Capa de servicios separada por dominio (`apiAuth`, `apiMazos`, `apiPartida`, `apiEstadisticas`) para desacoplar los componentes de las llamadas a la API.

**Backend** — PHP + Slim Framework 4
- API REST con autenticación por JWT (`firebase/php-jwt`).
- Contraseñas hasheadas con `password_hash` (bcrypt).
- Persistencia en MySQL/MariaDB mediante PDO.
- CORS configurado para que el frontend consuma la API.

**Base de datos** — MySQL/MariaDB (`pokemones`)
- 8 tablas: `usuario`, `carta`, `atributo` (tipos), `gana_a` (ventajas de tipo), `mazo`, `mazo_carta` y `partida`/`jugada` (historial de partidas).

## Cómo ejecutar

1. Requisitos: PHP 8+, Composer, Node.js y un servidor MySQL/MariaDB (por ejemplo, XAMPP).
2. Backend:
   - Ejecutar `composer install` dentro de la carpeta `src`.
   - Crear una base de datos llamada `pokemones` e importar `database/schema.sql` (incluido en este repo) — crea las tablas y carga las 30 cartas base con sus tipos y ventajas, más el mazo del servidor.
   - Copiar `src/public/.env.example` a `src/public/.env` y poner una clave propia en `JWT_SECRET`. Sin esa variable la API no arranca.
   - Levantar el servidor: `php -S localhost:8000 -t src/public`.
3. Frontend:
   - `cd mi-proyecto`
   - `npm install`
   - `npm run dev`

## Autor

Luciano De Marco (junto a [Fercho125](https://github.com/Fercho125)) — [GitHub](https://github.com/LucianoDeMarco) · [LinkedIn](https://www.linkedin.com/in/luciano-de-marco-88b99836a)
