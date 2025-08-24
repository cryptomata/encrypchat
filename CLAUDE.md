# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is "encrypchat" - an Expo React Native application that integrates Web3 wallet connectivity using Reown (formerly WalletConnect) AppKit. The app supports both Ethereum mainnet and Monad testnet chains, providing wallet connection capabilities for mobile and web platforms.

## Development Commands

### Core Commands
- `npm start` - Start Expo development server
- `npm run android` - Start development server for Android
- `npm run ios` - Start development server for iOS  
- `npm run web` - Start development server for web
- `npm run lint` - Run ESLint to check code quality
- `npm run reset-project` - Reset to blank project structure

### Development Workflow
1. Install dependencies: `npm install`
2. Start development: `npx expo start`
3. Use Expo Go app or emulator to preview changes

## Architecture

### Tech Stack
- **Framework**: Expo SDK 53 with React Native 0.79.5
- **Navigation**: Expo Router (file-based routing) with React Navigation
- **Web3**: Wagmi + Viem for Ethereum interactions, Reown AppKit for wallet connection
- **State Management**: TanStack React Query for server state
- **Styling**: React Native StyleSheet with theme support
- **TypeScript**: Strict mode enabled with path aliases (`@/*`)

### Project Structure
- `app/` - File-based routing directory (Expo Router)
  - `_layout.tsx` - Root layout with Web3 providers and navigation
  - `(tabs)/` - Tab-based navigation group
    - `_layout.tsx` - Tab navigation layout
    - `index.tsx` - Home screen with wallet connect button
    - `explore.tsx` - Secondary tab screen
- `components/` - Reusable UI components with theming support
- `constants/` - App constants including color schemes
- `hooks/` - Custom React hooks (color scheme, theme)

### Web3 Configuration
- **Chains**: Ethereum mainnet and Monad testnet (chain ID: 10143)
- **Project ID**: Currently set to demo ID, needs production replacement
- **Metadata**: App name, description, and redirect URIs configured in `app/_layout.tsx:27-36`
- **Custom Chain Images**: Monad testnet logo configured
- **Wallet Connect**: Using Reown AppKit v1.3.1 with Wagmi integration

### Key Integrations
- **WalletConnect**: Universal provider with React Native compatibility shims
- **Navigation**: Bottom tabs with haptic feedback and themed backgrounds
- **Theming**: Automatic dark/light mode support with system preference detection
- **Font Loading**: SpaceMono font with async loading handled

## Important Notes

### Configuration Requirements
- Update project ID in `app/_layout.tsx:24` for production deployment
- Configure proper redirect URIs in metadata for deep linking
- The current project ID only works with Expo Go - production apps need their own ID

### Platform Considerations
- Android modal workaround implemented in root layout (lines 72-75)
- iOS-specific tab bar styling for blur effects
- Web compatibility through React Native Web

### Development Dependencies
- ESLint configured with Expo defaults
- TypeScript with strict mode and path mapping
- Babel configuration for Expo compatibility