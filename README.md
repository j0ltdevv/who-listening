# Who Listening

Multiplayer music quiz game built with React Native and Expo. Connect your Spotify account, pick a category (Top Recent, Guilty Pleasures, Old Favorites), and have friends guess whose tracks are playing.

## Features

- Spotify OAuth login (`expo-auth-session`)
- Game categories: Top Recent, Guilty Pleasures, Old Favorites, Soundtracks, Artist Focus
- Speed-based scoring and interactive voting grid
- Optional bot players for small lobbies
- Timestamp-based timer (`Date.now()`) to avoid drift
- Haptic feedback, auto-save, and favorite track saving to Spotify
- Bilingual UI (French by default, English supported)
- Push notifications for game invites via Expo Push

## Tech Stack

| Layer | Technologies |
|---|---|
| Mobile | React Native, Expo SDK 54, TypeScript |
| Navigation | React Navigation (native-stack) |
| Auth | Spotify OAuth (`expo-auth-session`), Firebase Auth |
| Realtime | Firebase Firestore, WebSocket client |
| Audio | Expo AV (30s previews), iTunes Search API fallback |
| Animations | React Native Animated API, Lottie |
| Storage | AsyncStorage |
| Reference backend | Node.js, Express, Socket.IO, MongoDB, Redis, JWT |

## Project Structure

```
who-listening/
├── App.tsx                  # App entry point
├── app.json                 # Expo config
├── config.ts                # Spotify / Deezer config (client ID via @env)
├── constants.ts             # Colors, game config, categories
├── types.ts                 # Shared TypeScript types
├── contexts/
│   ├── AuthContext.tsx      # Spotify authentication state
│   ├── GameContext.tsx      # Game loop and state
│   ├── SettingsContext.tsx  # User settings
│   └── ToastContext.tsx     # In-app notifications
├── screens/
│   ├── WelcomeScreen.tsx
│   ├── MenuScreen.tsx
│   ├── LobbyScreen.tsx
│   ├── GameScreen.tsx
│   ├── RevealScreen.tsx
│   ├── GameOverScreen.tsx
│   ├── SettingsScreen.tsx
│   └── LegalScreen.tsx
├── components/              # Reusable UI (GlassCard, CircularTimer, Confetti)
├── services/
│   ├── MusicService.ts      # Spotify API calls
│   ├── UserService.ts       # User profile
│   ├── FirebaseService.ts   # Firestore / Auth helpers
│   └── SocketService.ts     # WebSocket client
├── utils/                   # Helpers (spotifyHelper, spotifyRefresh, soundManager)
├── assets/                  # Images and logos
├── firestore.rules          # Firestore security rules
└── backend-example/         # Reference Express + Socket.IO + JWT backend
```

## Local Setup

### Prerequisites

- Node.js 18+
- npm or yarn
- Expo CLI or Expo Go on your phone
- A [Spotify Developer](https://developer.spotify.com/dashboard) app

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/j0ltdevv/spotify-app.git
   cd spotify-app
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure your Spotify app in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard):
   - Create a new app
   - Add `trackroulette://` to Redirect URIs
   - Copy your Client ID (and Client Secret if using `backend-example/`)

4. Create a `.env` file at the project root (see Environment Variables below).

5. Start Expo:
   ```bash
   npm start
   ```

6. Scan the QR code with Expo Go.

## Environment Variables

Loaded via `@env` from `.env` (gitignored):

| Variable | Description |
|---|---|
| `SPOTIFY_CLIENT_ID` | Spotify app Client ID |
| `FIREBASE_API_KEY` | Firebase API key |
| `FIREBASE_AUTH_DOMAIN` | Firebase Auth domain |
| `FIREBASE_DATABASE_URL` | Firestore/RTDB URL |
| `FIREBASE_PROJECT_ID` | Firebase project ID |
| `FIREBASE_STORAGE_BUCKET` | Firebase storage bucket |
| `FIREBASE_MESSAGING_SENDER_ID` | Firebase Cloud Messaging sender ID |
| `FIREBASE_APP_ID` | Firebase app ID |
| `FIREBASE_MEASUREMENT_ID` | Firebase Analytics ID |

`backend-example/` has its own `.env.example` (`JWT_SECRET`, `MONGODB_URI`, `REDIS_URL`, `SPOTIFY_CLIENT_SECRET`).

## How to Play

1. Sign in with Spotify.
2. Create a lobby (4-digit code) or join an existing one.
3. Listen to the 30-second preview and vote on who listens to the track.
4. Reveal the owner and track details, then check the final podium after 5 to 10 rounds.

## Customization

- Round count: edit `GAME_CONFIG.MAX_ROUNDS` in `constants.ts`.
- Custom categories: add an entry to `CATEGORIES` in `constants.ts` and wire it in `startRound` inside `GameScreen.tsx`.

## License

MIT. See [LICENSE](LICENSE).
