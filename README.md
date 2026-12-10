# 🏙️ CityPulse

Mobile app for browsing city events: a searchable list, a map with event markers, event details with comments, and an offline cache so the app keeps working without a connection.

**Stack:** React Native (Expo) · TypeScript · TanStack Query (with persisted cache) · Zustand · NativeWind (Tailwind) · React Navigation · react-native-maps · @gorhom/bottom-sheet · Axios · Jest

## Features

- **Events list** with search and filters (debounced input)
- **Map view** with event markers (react-native-maps)
- **Event details** in a bottom sheet, with a comments list
- **Offline support**: React Query cache persisted to AsyncStorage, network status detection with NetInfo
- **Bottom tab navigation** (React Navigation)
- **Unit tests** for date and location utilities

## Project structure

```
src/
├── api/          # Axios instance and events API (+ TanStack Query hooks)
├── components/   # UI kit and Events (list, card, map, details sheet)
├── hooks/        # useFilterEvents, useDebounce, useNetworkStatus, ...
├── navigation/   # stack + bottom tabs
├── screens/      # Home, Map
├── services/     # react-query persistence, network, storage
├── store/        # Zustand stores
└── utils/        # helpers + __tests__
```

## Getting started

```bash
npm install
npx expo start
```

Open in Expo Go, an Android emulator or the iOS simulator.

> The app uses [JSONPlaceholder](https://jsonplaceholder.typicode.com) as a mock API.
