# Waselni - Ride-Sharing Application

## Overview

Waselni is a bilingual (Arabic/English) ride-sharing mobile application built with React Native (Expo) and an Express.js backend. It provides car booking and routing services similar to Uber/Careem, targeting the Saudi Arabian market (Riyadh). The app supports both rider and driver roles, with features including ride booking, real-time ride tracking, driver matching, chat, ratings, and ride history.

The project uses a monorepo structure with the mobile app (Expo/React Native) in the root and a Node.js/Express server in the `server/` directory. A shared schema layer (`shared/`) is used for database types across both frontend and backend.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend (Mobile App)
- **Framework**: React Native with Expo SDK 54, using the new architecture (`newArchEnabled: true`)
- **Routing**: Expo Router (file-based routing) with tab navigation and modal screens
- **State Management**: React Context API for app-wide state (AuthContext, RideContext, LanguageContext) combined with TanStack React Query for server state
- **UI Components**: Custom components with Reanimated animations, Ionicons, expo-blur, expo-linear-gradient
- **Maps**: react-native-maps with Google Maps provider on Android, with a web fallback component (`NativeMap.web.tsx`) that renders a styled placeholder
- **Fonts**: DM Sans (via @expo-google-fonts)
- **Storage**: AsyncStorage for local persistence of user data, language preferences, and ride state
- **Haptics**: expo-haptics for tactile feedback on interactions
- **Internationalization**: Custom i18n system in LanguageContext supporting English and Arabic with RTL layout support

### Screen Structure
- `app/(tabs)/` - Main tab navigation: Home (map + search), Activity (ride history), Profile
- `app/auth/` - Login and registration screens with user/driver role selection
- `app/search.tsx` - Destination search modal with sample Riyadh locations
- `app/ride-select.tsx` - Ride type selection (economy, comfort, premium, XL)
- `app/ride-tracking.tsx` - Real-time ride status tracking with driver info
- `app/chat.tsx` - In-ride chat with driver
- `app/rating.tsx` - Post-ride rating screen

### Backend (Express Server)
- **Runtime**: Node.js with Express 5
- **Language**: TypeScript, compiled with tsx (dev) or esbuild (prod)
- **API Pattern**: REST API with routes prefixed under `/api`
- **CORS**: Dynamic CORS configuration supporting Replit domains and localhost
- **Storage**: Currently uses in-memory storage (`MemStorage` class) with interface (`IStorage`) designed for easy database swap
- **Static Serving**: In production, serves the Expo web build from `dist/` directory; in development, proxies to the Expo dev server

### Database Schema
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Schema Location**: `shared/schema.ts`
- **Current Tables**: `users` table with id (UUID), username, and password
- **Validation**: drizzle-zod for schema validation
- **Migrations**: Drizzle Kit configured to output to `./migrations/` directory
- **Note**: The database schema is minimal. Most app state (rides, authentication) is currently handled client-side via contexts and AsyncStorage. The server storage layer uses in-memory maps, not yet connected to Postgres.

### Build & Deployment
- **Dev Mode**: Two processes - `expo:dev` for the mobile app and `server:dev` for the Express backend
- **Production Build**: Custom build script (`scripts/build.js`) that bundles the Expo web app and serves it through Express
- **Server Build**: esbuild bundles server code to `server_dist/`
- **Database Push**: `drizzle-kit push` for schema synchronization

### Key Design Decisions

1. **Client-side ride simulation**: The ride matching, driver assignment, and status progression are simulated entirely on the client side in RideContext. There are no real-time server endpoints for ride management yet. This was done for rapid prototyping.

2. **Dual platform map support**: NativeMap uses react-native-maps for iOS/Android but has a separate `.web.tsx` file that renders a CSS-based map placeholder for web compatibility.

3. **Context-based auth**: Authentication is handled client-side with AsyncStorage persistence rather than server-side sessions/JWT. The AuthContext simulates login/register without actual API calls.

4. **RTL support**: The app manually handles RTL layouts through `isRTL` props and conditional `flexDirection: 'row-reverse'` styling rather than using React Native's built-in RTL support, giving more granular control.

5. **Shared types**: The `shared/` directory contains Drizzle schema that generates TypeScript types used by both server and client, ensuring type consistency.

## External Dependencies

### Core Services
- **PostgreSQL**: Database (configured via `DATABASE_URL` environment variable), used with Drizzle ORM. Currently the server uses in-memory storage but is set up to migrate to Postgres.
- **Google Maps API**: Used for native map rendering on iOS and Android. API keys are configured in `app.json` under `ios.config.googleMapsApiKey` and `android.config.googleMaps.apiKey` (currently empty strings).

### Key NPM Packages
- **expo** (~54.0.27) - Mobile framework
- **expo-router** (~6.0.17) - File-based routing
- **express** (^5.0.1) - Backend server
- **drizzle-orm** (^0.39.3) - Database ORM
- **@tanstack/react-query** (^5.83.0) - Server state management
- **react-native-maps** (^1.18.0) - Native map integration
- **react-native-reanimated** (~4.1.1) - Animations
- **pg** (^8.16.3) - PostgreSQL client
- **expo-location** (~19.0.8) - Device location services
- **@react-native-async-storage/async-storage** (2.2.0) - Local storage
- **expo-image-picker** (~17.0.9) - Photo capture for profile/documents

### Environment Variables
- `DATABASE_URL` - PostgreSQL connection string (required for Drizzle)
- `REPLIT_DEV_DOMAIN` - Used for Expo dev server proxy and CORS
- `REPLIT_DOMAINS` - Additional allowed CORS origins
- `EXPO_PUBLIC_DOMAIN` - Public domain for API calls from the mobile app