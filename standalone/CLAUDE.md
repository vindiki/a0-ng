# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Auth0 Angular SDK sample application demonstrating authentication integration using @auth0/auth0-angular. The app showcases login/logout, user profiles, protected routes, and API calls with bearer token authentication.

## Architecture

### Application Structure

The app uses **Angular 17 standalone components** architecture (no NgModule):
- Bootstrapped via `bootstrapApplication()` in `src/main.ts`
- Components are standalone with explicit imports
- Routing configured via functional `routes` array in `app-routing.module.ts`
- Auth0 protection via `authGuardFn` functional guard

### Two-Server Architecture

1. **Angular Dev Server** (port 4200): Serves the Angular app with hot reload
2. **API Server** (port 3001): Express backend with JWT validation via `express-oauth2-jwt-bearer`

The Angular app proxies `/api` requests to the backend server during development.

### Authentication Flow

- Auth0 provider configured in `src/main.ts` using `provideAuth0()`
- Environment config loaded from `auth_config.json` via `src/environments/environment.ts`
- HTTP interceptor (`authHttpInterceptorFn`) automatically attaches bearer tokens to API requests
- Protected routes use `authGuardFn` in route definitions

### Key Components

- **Pages**: `home`, `profile`, `external-api`, `error`
- **Components**: `nav-bar`, `footer`, `hero`, `home-content`, `loading`
- **Services**: `ApiService` (src/app/api.service.ts) - handles API calls to backend

## Configuration

Before running, you must create `auth_config.json` in the root with your Auth0 credentials:

```json
{
  "domain": "<YOUR AUTH0 DOMAIN>",
  "clientId": "<YOUR AUTH0 CLIENT ID>",
  "authorizationParams": {
    "audience": "<YOUR AUTH0 API AUDIENCE>"
  },
  "apiUri": "http://localhost:3001",
  "appUri": "http://localhost:4200",
  "errorPath": "/error"
}
```

The API server validates this config on startup and exits if missing/invalid.

## Common Commands

### Development
```bash
npm run dev                # Start both Angular dev server (4200) and API server (3001)
npm start                  # Start only Angular dev server
npm run server:api         # Start only API server
npm run server:app         # Start production app server
```

### Build & Production
```bash
npm run build              # Build for development
ng build --configuration production  # Production build to dist/login-demo
npm run prod               # Build and run production bundle (ports 3000 + 3001)
```

### Testing & Linting
```bash
npm test                   # Run Karma tests with watch mode
npm run test:ci            # Run tests in CI mode (headless Chrome, no watch)
npm run lint               # Run ESLint on src/**/*.ts and src/**/*.html
npm run e2e                # Run Protractor e2e tests
```

### Testing Single Specs
```bash
ng test --include='**/my-component.spec.ts'
```

### Docker
```bash
sh exec.sh                 # Build and run in Docker (Linux/MacOS)
./exec.ps1                 # Build and run in Docker (Windows)
```

## Development Notes

- This project uses Angular 17 with **standalone components** - do not create NgModules
- Use `provideX()` functions for dependency injection configuration
- The `auth_config.json` file is required at runtime and is loaded directly via TypeScript imports
- API server requires valid Auth0 audience configuration or it will exit on startup
- Production builds use file replacement to swap `environment.ts` with `environment.prod.ts`
