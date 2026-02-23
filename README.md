# Lilliput

A Telegram WebApp game built with React and Vite. Features wallet integration (TON Connect), games, profile management, deposit/withdraw flows, and earning/rewards.

## Tech Stack

- **React 18** + **Vite 6**
- **Material UI (MUI)** + **Tailwind CSS**
- **TonConnect** (TON wallet)
- **Telegram WebApp SDK**
- **React Router**
- **Axios**, **CryptoJS**

## Prerequisites

- Node.js 18+
- npm or yarn

## Setup

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd spingame_Test_090925_wallet
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and set your values (see [Environment Variables](#environment-variables)).

4. **Run development server**
   ```bash
   npm run dev
   ```

## Scripts

| Command        | Description                    |
|----------------|--------------------------------|
| `npm run dev`  | Start dev server               |
| `npm run build`| Production build               |
| `npm run preview` | Preview production build    |
| `npm run lint` | Run ESLint                     |
| `npm run WinBuild` | Build with source maps disabled |

## Environment Variables

| Variable                | Description                    |
|-------------------------|--------------------------------|
| `VITE_SECRET_SW_KEY`    | Secret key for API encryption  |
| `VITE_PRODUCT_NAME`     | Product/bot name               |
| `VITE_API_BASE_URL`     | Backend API base URL (default: `http://localhost:3200/api/auth`) |

## Project Structure

```
src/
├── Components/     # UI components (Games, Profile, Deposit, etc.)
├── context/       # React context (User, Telegram, My)
├── utils/         # Utilities (adBlocker, hotColdNumbers)
├── ApiConfig.js   # API endpoints & config
├── App.jsx
└── main.jsx
public/
├── tonconnect-manifest.json
└── blockadblock.js
```

## Backend

The app expects a backend API at the configured `VITE_API_BASE_URL`. Endpoints include user login/profile, game, tasks, ads, withdrawals, leaderboard, etc.

## License

Private project.
