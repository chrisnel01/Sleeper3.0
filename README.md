# Sleeper 3.0

A React Native mobile app for managing dynasty fantasy football leagues on [Sleeper](https://sleeper.com). Built with Expo, it extends Sleeper's native experience with contract tracking, cap management, trade analysis, and league administration tools.

## Features

- **My Team** — view your roster, contract values, and cap space
- **All Teams** — browse every team's roster and cap outlook across the league
- **Contracts** — manage player contracts, extensions, RFA tags, and amnesty designations
- **Future** — track draft picks and future assets
- **Trade Analyzer** — compare rosters and assets for trade evaluation
- **League Settings** — configure league rules (auction, keeper, contract lengths, rollover, taxi squad, etc.)

## Tech Stack

| Layer | Tech |
|---|---|
| Mobile app | React Native + Expo |
| Navigation | React Navigation (stack + bottom tabs) |
| Backend API | Python / Flask |
| Database | SQLite (via Flask-SQLAlchemy) |
| External API | [Sleeper API](https://docs.sleeper.com) |

## Getting Started

### Prerequisites

- Node.js 18+
- Python 3.9+
- Expo CLI (`npm install -g expo-cli`)

### Frontend

```bash
npm install
npm start
```

Then scan the QR code with Expo Go (iOS/Android) or press `w` to open in browser.

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

The API runs on `http://localhost:5000`.

### Environment

The frontend API base URL is set in `constants.js`:

```js
export const API_BASE_URL = "http://localhost:5000/api";
```

Update this to your deployed backend URL for production.

## Project Structure

```
├── App.js                  # Root component, navigation + data fetching
├── constants.js            # API base URLs
├── screens/                # Full-page screen components
├── components/             # Shared UI components (NavBar, modals)
├── assets/                 # Fonts and images
└── backend/
    ├── app.py              # Flask app entry point
    ├── config.py           # DB config
    ├── models.py           # SQLAlchemy models
    ├── routes.py           # API endpoints
    ├── sleeper_service.py  # Sleeper API integration
    ├── contract_logic.py   # Contract calculation logic
    └── requirements.txt
```
