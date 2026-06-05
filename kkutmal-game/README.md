# Kkutmal Battle

A real-time Korean word-chain game built with Vite, React, and Firebase Firestore. It is ready to upload to GitHub and deploy on Vercel.

## Game Rules

- The next word must start with the last Korean character of the previous word.
- Each turn has a 10 second time limit.
- Each player starts with 3 lives.
- A player loses when all 3 lives are gone.
- The winner nickname is shown very large on the screen.
- Up to 6 players can join one room, and the room host starts the game.

## Run Locally

```bash
npm install
npm run dev
```

## Firebase Setup

1. Create a Firebase project.
2. Enable Anonymous sign-in in Firebase Authentication.
3. Create a Firestore Database.
4. Copy `.env.example` to `.env` and fill in your Firebase web app config.
5. Paste `firebase.rules` into Firestore Rules.

## Vercel Deployment

1. Upload these files to a GitHub repository.
2. Import the repository in Vercel.
3. Add all `VITE_FIREBASE_*` values as Environment Variables.
4. Deploy.
