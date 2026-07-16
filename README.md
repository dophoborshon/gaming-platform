# Gaming Stats & LFG Platform

A platform for gamers to track their stats across multiple games and find teammates through a Looking-for-Group (LFG) board.

## Tech Stack

- **Frontend**: React + TypeScript + Vite
- **Backend**: Node.js + Express + TypeScript
- **Database**: PostgreSQL
- **Cache**: Redis
- **Real-time**: Socket.IO
- **Validation**: Zod

## Features

### Phase 1 (MVP)
- User authentication (email/password)
- Region selection (APAC / NA / EU / MENA)
- Game API integration (Riot Games, Steam)
- Player stats lookup across multiple games
- LFG board with filtering by region and game
- Auto-expiring LFG posts

### Phase 2 (Enhanced)
- Real-time online status for LFG posts
- Points and reputation system
- Performance trend graphs
- Global and regional leaderboards

### Phase 3 (Stretch)
- Tournament bracket generation
- Points redemption store
- Clan/team profiles
- Activity feed and notifications

## Getting Started

### Prerequisites
- Node.js (v18+)
- PostgreSQL
- Redis
- Riot Games API key
- Steam Web API key

### Installation

1. Clone the repository
   ```bash
   git clone <your-repo-url>
   cd gaming-platform
   ```

2. Install backend dependencies
   ```bash
   cd server
   npm install
   ```

3. Install frontend dependencies
   ```bash
   cd ../client
   npm install
   ```

4. Set up environment variables
   ```bash
   # Create .env files in server/ with:
   # DATABASE_URL=postgresql://...
   # REDIS_URL=redis://...
   # RIOT_API_KEY=...
   # STEAM_API_KEY=...
   # JWT_SECRET=...
   ```

5. Run the application
   ```bash
   # Backend (from server/)
   npm run dev

   # Frontend (from client/)
   npm run dev
   ```

## Project Structure

```
gaming-platform/
├── client/           # React frontend
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── types/
│   └── package.json
├── server/           # Express backend
│   ├── src/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── middleware/
│   │   └── utils/
│   └── package.json
└── README.md
```

## API Integration

- **Riot Games API**: Player stats, match history, rankings
- **Steam Web API**: Game library, achievements, playtime

## License

MIT
