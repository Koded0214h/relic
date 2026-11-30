# Relic mobile

React Native (Expo) companion app for [Relic](../README.md). It talks to the Relic Go backend over HTTP.

## Run it

1. Start the backend (see the [root README](../README.md)); it listens on `http://localhost:8000`.
2. Start the app:

```bash
cd mobile
npm install
cp .env.example .env     # set EXPO_PUBLIC_API_URL
npx expo start -c
```

Press `i` for the iOS Simulator or `a` for the Android emulator.

> **Physical device?** `localhost` points at the phone itself. Set `EXPO_PUBLIC_API_URL` to your computer's LAN address, e.g. `http://192.168.1.20:8000`.

## Scripts

| Command | Purpose |
|---------|---------|
| `npm start` | Start the Expo dev server |
| `npm run ios` / `npm run android` | Open on a simulator or emulator |
| `npx tsc --noEmit` | Type-check |

## Demo

https://github.com/user-attachments/assets/814fd12b-cc1f-4a9f-b397-3a89424e4303
