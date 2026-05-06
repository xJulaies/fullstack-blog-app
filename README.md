# Fullstack Blog App

Ein modernes Fullstack-Blog-System mit Authentifizierung, REST-API und responsivem Frontend. Nutzer können Beiträge erstellen, kommentieren und öffentliche Profile aufrufen. Das Backend nutzt eine validierte API-Struktur mit Ownership-Checks und sauber getrennten Routen für Posts, Kommentare und User-Content.

## Was das Projekt erfüllt

- Öffentliche Feed-Ansicht für alle Posts
- Detailseiten für einzelne Posts
- Kommentare pro Post
- Öffentliche User-Profile mit Posts und Kommentaren eines Users
- Geschützte Create-, Update- und Delete-Aktionen für authentifizierte Nutzer
- Validierung von `body`, `params` und `headers` über `Zod`
- Authentifizierung und User-Handling über `Clerk`
- Persistenz über `Prisma` und `PostgreSQL`
- Responsives Frontend mit `Vite` und `Tailwind CSS`

## Tech Stack

- Backend: `Node.js`, `Express`, `Prisma`, `PostgreSQL`, `Zod`, `Clerk`
- Frontend: `Vite`, JavaScript, `Tailwind CSS`, `Clerk`

## Hinweis zu Agentic Engineering

Dieses Projekt wurde teilweise mit Agentic Engineering entwickelt. Darunter fällt vor allem die strukturierte Zusammenarbeit mit einem Coding-Agenten für Architekturentscheidungen, API-Aufbau, Validierung, UI-Iteration, Debugging und Refactoring. Konzeption, Entscheidungen, Anpassungen und Tests wurden dabei bewusst begleitet und überprüft, statt Code nur blind generieren zu lassen.

## Projektziel

Ziel des Projekts ist es, ein kleines, aber vollständiges Blog-System aufzubauen, das sowohl im Backend als auch im Frontend reale Produktanforderungen abbildet: Auth, Datenmodellierung, saubere API-Struktur, Ownership-Checks, Profilansichten und eine benutzbare Oberfläche für Desktop und Mobile. Der Schwerpunkt des Projekts liegt auf Backend-Architektur, API-Design und Authentifizierungslogik.

## Installation

### Backend

```bash
cd backend
npm install
npm run dev
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## Environment Variables

Sowohl das Backend als auch das Frontend benötigen eigene `.env`-Dateien.

Nutze die bereitgestellten `.env.template`-Dateien als Vorlage und erstelle:

```bash
backend/.env
frontend/.env
```

Trage anschließend die entsprechenden Datenbank-Zugangsdaten sowie die Clerk-API-Keys ein, bevor die Anwendung gestartet wird.

## Screenshots

### Feed

![Feed](./screenshots/feed.png)

### Post Detail

![Post](./screenshots/post.png)

### User Profile

![Profile](./screenshots/profile.png)
