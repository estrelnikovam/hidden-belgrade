# 🏙️ Hidden Belgrade

Discover the hidden gems of Belgrade — a web app for exploring interesting and lesser-known places in the city.

## Features

- 📍 Interactive map with place markers (Leaflet + OpenStreetMap)
- 🃏 Place cards with photos, descriptions, ratings
- 🔍 Filter by category and search
- ❤️ Save favorite places (authorized users)
- 🔐 Authentication (signup / login)
- 🛠️ Admin panel for content management

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, React Router, Leaflet, Axios |
| Backend | Node.js, Express, Prisma ORM |
| Database | PostgreSQL |
| Auth | JWT + bcrypt |
| Data source | Google Places API (seed) |

## Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL 15+
- Google Places API key

### Installation

```bash
# Clone
git clone https://github.com/estrelnikovam/hidden-belgrade.git
cd hidden-belgrade

# Backend
cd server
npm install
cp .env.example .env   # fill in your credentials
npx prisma migrate dev
npm run seed
npm run dev

# Frontend (in another terminal)
cd client
npm install
npm run dev
```

## Project Structure

```
hidden-belgrade/
├── docs/          # PRD, API docs, testing plan
├── server/        # Node.js + Express API
├── client/        # React frontend
└── .github/       # CI/CD workflows
```

## Documentation

- [PRD (Technical Specification)](docs/PRD.md)

## License

MIT
