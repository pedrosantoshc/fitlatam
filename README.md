# FitLatam - LATAM Fitness App

A two-sided platform (Client App + Coach Platform) for the LATAM fitness market, combining workout tracking, social challenges, and trainer business tools.

## Tech Stack

- **Framework**: React Native with Expo
- **Language**: TypeScript
- **UI Library**: React Native Paper
- **State Management**: Zustand
- **Navigation**: React Navigation
- **Backend**: Supabase (PostgreSQL)
- **Charts**: Victory Native
- **Forms**: React Hook Form

## Prerequisites

- Node.js v18+
- npm or yarn
- Expo CLI
- EAS CLI (for builds)

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Set up environment variables

Copy `.env.example` to `.env` and fill in your Supabase credentials:

```bash
cp .env.example .env
```

Edit `.env`:
```
EXPO_PUBLIC_SUPABASE_URL=your-supabase-url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
```

### 3. Run the app

```bash
# Start Expo development server
npm start

# Run on iOS simulator
npm run ios

# Run on Android emulator
npm run android

# Run on web
npm run web
```

## Development Scripts

```bash
# Linting
npm run lint              # Check for lint errors
npm run lint:fix          # Auto-fix lint errors

# Formatting
npm run format            # Format code with Prettier
npm run format:check      # Check formatting

# Type checking
npm run type-check        # Run TypeScript type checking
```

## Project Structure

```
FitLatam/
├── src/
│   ├── components/       # Reusable UI components
│   ├── screens/          # Screen components
│   ├── navigation/       # Navigation configuration
│   ├── services/         # API services (Supabase, etc.)
│   ├── hooks/            # Custom React hooks
│   ├── utils/            # Utility functions
│   ├── constants/        # Constants (colors, spacing, etc.)
│   └── types/            # TypeScript type definitions
├── assets/
│   ├── images/           # Image assets
│   └── videos/           # Video assets
└── ...
```

## Path Aliases

The project uses path aliases for cleaner imports:

```typescript
import Component from '@components/Component';
import useHook from '@hooks/useHook';
import { apiCall } from '@services/api';
```

Available aliases:
- `@components/*` → `src/components/*`
- `@screens/*` → `src/screens/*`
- `@navigation/*` → `src/navigation/*`
- `@services/*` → `src/services/*`
- `@hooks/*` → `src/hooks/*`
- `@utils/*` → `src/utils/*`
- `@constants/*` → `src/constants/*`
- `@types/*` → `src/types/*`

## Building for Production

### iOS

```bash
eas build --platform ios
```

### Android

```bash
eas build --platform android
```

## License

Proprietary

## Contact

For questions or support, contact the development team.
