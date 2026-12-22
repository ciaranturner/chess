# Cloud Chess

Play chess against Stockfish or a friend, then review the game move by move. React + TypeScript frontend, Express + SQLite backend.

<p>
  <img src="docs/images/review.png" alt="Game review with evaluation graph, engine lines and graded moves" width="360">
  <img src="docs/images/play.png" alt="Playing against Stockfish" width="430">
</p>

## Features

- Play Stockfish at an adjustable depth, or two players on one board
- Review games with an evaluation graph, accuracy scores and the engine's top lines
- Every move gets a grade, from brilliant to blunder
- Import games from PGN and organize them with tags
- Stats page with win/loss record, game length and top openings

## Running It

Needs Node 22 or 24. The backend doesn't install on Node 26 yet.

Start the backend:

```bash
cd backend
npm install
npm run dev
```

Then the frontend, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. The database is created the first time the backend starts.

## How It Works

Stockfish runs in the browser as WebAssembly, so analysis happens on your machine. The backend only stores games and tags.
