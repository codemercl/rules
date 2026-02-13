# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Multi-brand dating platform built with Next.js 10 and React 17. Supports 14+ different brand themes configured via the `APP_THEME` environment variable.

## Commands

All commands run from the `front/` directory:

```bash
# Development
yarn start:local:local          # Local dev with remote backend (default j4l theme)

# Build
yarn build:prod                 # Production build
yarn build:dev                  # Development build
yarn build:isolatedCode:prod    # Build isolated scripts

# Validation (runs on pre-commit via husky)
yarn validate                   # All validations: configs + typescript + lint
yarn typescript                 # Type checking only
yarn lint                       # All linting: graphql + ts + scss
yarn lint:ts                    # ESLint for TypeScript
yarn lint:scss                  # Stylelint for SCSS
yarn lint:graphql               # ESLint for GraphQL

# GraphQL
yarn apollo:generate-types      # Generate TS types from schema.graphql
yarn apollo:local:generate-types # Build schema + download + generate types

# Config validation (per theme)
yarn validate:configs:jumpForLove
yarn validate:configs:ruBrides
# etc.
```

## Architecture

### Source Structure (`front/src/`)

- **`bus/`** - Domain modules. Each module (customer, profile, payment, letter, etc.) contains:
  - `actions.ts` - Redux actions
  - `reducer.ts` - Redux reducer
  - `hooks/` - React hooks (useQuery*, useMutation*, use*)
  - `components/` - Domain-specific components
  - `elements/` - Domain-specific UI elements
  - `types/` - TypeScript types
  - `loaders/` - Data loading functions
  - `helpers/` - Domain utilities

- **`core/`** - Shared framework code:
  - `hooks/` - Common hooks
  - `helpers/` - Utility functions
  - `components/` - Shared components
  - `elements/` - Base UI elements
  - `templates/` - Page templates
  - `views/` - View components
  - `widgets/` - Widget components
  - `legacy/` - Legacy Redux modules (client, header, modal, filter, drawer, router, cookiePolicy)

- **`pages/`** - Next.js pages (file-based routing)

- **`init/`** - App initialization:
  - `store.ts` - Redux store setup
  - `rootReducer.ts` - Combined reducers
  - `rootSaga.ts` - Root saga
  - `apollo.ts` - Apollo Client setup

- **`configs/`** - Configuration by concern (not by theme):
  - Contains feature flags, parameters, links, form fields, etc.

- **`assets/`** - Theme-specific assets organized by brand name

### State Management

- **Redux** with Redux Saga for side effects
- **Apollo Client** for GraphQL data fetching
- State slices: customer, profile, payment, letter, blog, beautyContest, informer, alert, filter, etc.

### GraphQL Pattern

GraphQL files are colocated with hooks in `gql/` subdirectories:
```
bus/profile/hooks/useMutationAddFavorite/
  ├── gql/
  │   └── mutationAddFavorite.graphql
  └── index.ts
```

Types are auto-generated to `src/__generated__/` from `front/schema.graphql`.

### Theming

Set theme via `APP_THEME` environment variable. Valid values:
- `pak_j4l_1`, `pak_rubrides_2`, `pak_bridesbay_3`, `pak_meetwife_4`, `pak_natalydate_5`
- `pak_bridesstars_6`, `pak_bridesdating_7`, `pak_uabrides_8`, `pak_yourbrides_9`
- `pak_datingladies_10`, `pak_mariadating_11`, `pak_godatefast_12`, `pak_primedating_13`, `pak_planetofbrides_14`

Theme-specific TypeScript path aliases are configured in `front/configs/aliases/{themeName}.json`.

## Key Configuration Files

- `front/tsconfig.json` - TypeScript config (baseUrl: `src`)
- `front/.eslintrc.js` - ESLint with Airbnb, TypeScript, React Hooks, browser compat, GraphQL rules
- `front/.stylelintrc` - Stylelint with SMACSS ordering
- `front/next.config.js` - Next.js config with theme-aware path resolution
- `front/schema.graphql` - GraphQL schema (source of truth for types)

## Code Conventions

All generated code MUST follow the conventions in `.claude/rules/ui-conventions.md`. Key rules:
- **UI layers**: Element (dumb UI) / Component (smart, with hooks) / View (layout) / Template (reusable JSX)
- **Import order**: Core > Platform > Elements > Hooks > Templates > Views > Components > Other (with comment headers)
- **No TypeScript casting** (`as Type` is forbidden)
- **Naming**: `is` prefix for booleans, `JSX` suffix for markup vars, `Handler` suffix for handlers, `CX` suffix for classnames, `prev` prefix for previous state
- **No cross-domain imports** between `bus/` modules — shared code goes to `core/`
- **No eslint-disable** without justified reason
- **Root CSS class** = folder name
- **Icons**: 25x25 px, global in `images/icons`, local in module folder

## Environment Variables

Required for local development:
- `APP_THEME` - Brand theme identifier (required, build fails without it)
- `BACKEND_EXTERNAL_URL` - External backend URL
- `BACKEND_INTERNAL_URL` - Internal backend URL
- `MICROFRONTEND_FOOTER_SERVICE_URL` - Footer microfrontend URL
