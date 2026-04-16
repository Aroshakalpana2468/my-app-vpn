# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### VPN Client (`artifacts/vpn-client`)
- **Type**: Expo (React Native) mobile app
- **Preview path**: `/`
- **Purpose**: Educational VPN client interface (no real VPN tunneling)
- **Architecture**: MVVM — `context/VpnContext.tsx` is the ViewModel
- **Features**:
  - Dark-themed UI (deep navy + cyan accent)
  - 3 tabs: VPN Dashboard, Server List, Config Editor
  - Connect/Disconnect button with animated states (connecting pulse)
  - Status badge (Connected / Connecting / Disconnected)
  - V2Ray-style JSON config editor with validation, paste, copy, format, save
  - Saved configurations persisted via AsyncStorage
  - Server list with protocol grouping (VMess, VLess, Trojan)
  - Scrollable activity log viewer with color-coded levels
  - Import/export config via clipboard
- **Key files**:
  - `context/VpnContext.tsx` — all VPN state, actions, and business logic (ViewModel)
  - `components/ConnectionButton.tsx` — animated power button
  - `components/ConfigEditor.tsx` — JSON editor with validation
  - `components/LogViewer.tsx` — scrollable activity log
  - `components/ServerCard.tsx` — server list item
  - `components/SavedConfigsSheet.tsx` — saved configs bottom sheet
  - `constants/colors.ts` — dark theme design tokens
