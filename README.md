# Serenity Haven

An innovative treasure hunt game built with **Vue.js**, **Firebase**, and the **Google Maps API**. Players explore a real-world map, collect hidden hearts, and avoid monsters that track their position in real time. A dynamic **day/night cycle** changes the atmosphere and difficulty, making each run more challenging at night.

📄 [Read Project Report (SerenityHavenReport.pdf)](./SerenityHavenReport.pdf)

## Tech Stack

- Vue 3 & Vue Router 4 (hash routing, CDN)
- Google Maps JavaScript API (Geometry library for distance calculations)
- Firebase Authentication & Cloud Firestore
- Vanilla CSS and dynamic HTML components (`js/app.js` → `load()`)

## Features and Functionality

### 1. Monsters

Two monster types appear on the map: **normal monsters** and **elite Zombie monsters**. Every **30 seconds**, a new monster spawns automatically (up to **20** on the field at once). Each spawn has a **35%** chance of being an elite monster.

- **Normal monster** — chases the player at **3 m/step**
- **Elite Zombie** — chases the player at **6 m/step**

At **night**, all monsters move **50% faster** (×1.5 speed multiplier).

### 2. Monster AI Tracking System

Monsters continuously read the player’s current map coordinates and move toward that position, creating a persistent chase across the play area.

### 3. Login Page (Firebase Authentication)

Users must **log in** or **register** before accessing the app. Route guards redirect unauthenticated users to the login page and signed-in users away from it.

### 4. Game Items — Booster and Debooster

**Buff Item(Speed-Up)** — **6** Buff Items are placed on the map. Each pickup increases movement speed by **4 m/step**.

**Debuff Item(Speed-Down)** — **5** Debuff items are placed on the map. Each pickup decreases movement speed by **3 m/step** (minimum speed: **1 m/step**) and spawns **one additional elite monster**.

Default player speed is **5 m/step**.

Both buff and debuff items are placed in treasure chests.Players only discover their effects upon picking them up. This adds an element of randomness, creating a sense of excitement each time a chest is opened, as both buffs and debuffs offer unique forms of enjoyment and gameplay experiences.

### 5. Background Music

A floating music control panel sits in the **upper-right corner** of the game screen. Background music starts automatically when the game begins and stops when the game ends. Players can control playback from the panel during play.

### 6. Profile (Firebase Firestore)

A player profile card displays basic account info (**email**, **user ID**) and editable personal details (name, age, gender, avatar). Game statistics are stored in Firestore, including **games played**, **wins**, and **losses**.

### 7. Ranking System

Global leaderboards show the **top 10** players by **best score** and by **highest win rate**. If the current user is outside the top 10, their rank is still shown below the list.

### 8. Map Elements — Teleport Portal and Obstacle

**Teleport Portal** — **2** teleport portal pairs on the map. Stepping on a teleport portal instantly teleports the player to its paired portal (with a short cooldown to prevent loops).

**Obstacle** — **3** obstacles on the map. Touching an obstacle reduces speed by **2 m/step** (respecting the minimum speed) and relocates the obstacle to a new random position.

### 9. Dynamic Day/Night Cycle

**Day mode** — normal map display.

**Night mode** — the map darkens with a cooler tint; monster movement speed increases by **50%**.

The cycle switches automatically every **20 seconds**. Players can also toggle day/night manually by clicking the **day/night indicator** at the **top center** of the map (☀️ / 🌙).

### 10. Game-Friendly Movement Controls

Movement supports both **arrow keys** and **WASD**, matching common PC game controls for a smoother experience.

## Game Objective

Collect all **5 hearts** hidden on the map to win. If a monster catches the player (within the collision distance), the game ends.

## Project Structure

```
app/
├── index.html          # Entry point, routing, Firebase & Maps setup
├── _index.html         # Introduction and game rules
├── _login.html         # Login / register
├── _demo13.html        # Treasure hunt mini game
├── _profile.html       # Player profile
├── _ranking.html       # Global leaderboards
├── css/app.css         # Global styles
├── js/app.js           # Utilities and dynamic component loading
├── image/              # Icons and avatars
└── audio/              # Sound effects and background music
```

## Author

Chee Wei Jian — EWT Assignment (Serenity Haven)
