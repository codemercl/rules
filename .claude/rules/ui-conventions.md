# UI & Code Conventions

IMPORTANT: These rules are mandatory. All generated code MUST follow these conventions.

## 1. UI Layer Separation

Split UI into four layers by responsibility:

| Layer | Role | Logic/Requests | Example |
|-------|------|----------------|---------|
| **Element** | Dumb presentational UI (buttons, inputs, cards) | NO | `<Avatar />`, `<Badge />` |
| **Component** | Smart UI with hooks, queries, mutations | YES | `<ChatWindow />`, `<PaymentForm />` |
| **View** | Dumb layout that groups elements/components on a page | NO | `<ProfileHeaderView />` |
| **Template** | Reusable JSX assembly to avoid duplication in pages | NO | `<ModalTemplate />` |

Rules:
- Elements MUST NOT contain hooks that fetch data or perform mutations.
- Components CAN use hooks, Apollo queries/mutations, Redux.
- Views MUST NOT contain business logic — only layout and composition.
- Templates extract repeated JSX patterns shared across pages.

## 2. Import Order

All `.ts`/`.tsx` files MUST organize imports in labeled blocks, separated by one blank line:

```typescript
// Core
import React, { ReactElement } from 'react';

// Platform
import { platformComponents } from '@platform/components';

// Elements
import { Sidebar } from '../../elements/sidebar';

// Hooks
import { useAuthGuard } from '../../hooks/useAuthGuard';

// Templates
import { ModalTemplate } from '../../templates/modal';

// Views
import { HeaderView } from '../../views/header';

// Components
import { FooterComponent } from '../../bus/footer/components/footer';

// Other
import { seoAbout } from '../../helpers/propsFromSlug';
```

Rules:
- Each block has a `// BlockName` comment header.
- One blank line between blocks.
- Omit blocks that are not used in the file.
- Order: Core > Platform > Elements > Hooks > Templates > Views > Components > Other.

## 3. No TypeScript Casting

Type casting (`as Type`, `<Type>value`) is FORBIDDEN.

```typescript
// BAD
const user = data as User;
const el = <HTMLElement>ref.current;

// GOOD — use type guards, generics, or proper typing
function isUser(data: unknown): data is User {
  return typeof data === 'object' && data !== null && 'id' in data;
}
```

If casting seems necessary, fix the types upstream instead.

## 4. Variable Naming Conventions

| Prefix/Suffix | Usage | Example |
|---------------|-------|---------|
| `is` | Boolean variables | `const isAlertVisible = true;` |
| `JSX` suffix | Variables holding JSX markup | `const blogPostJSX = post && <BlogCard />;` |
| `Handler` suffix | Event handler functions | `const onCloseHandler = () => { ... }` |
| `CX` suffix | classnames combinations | `const emailAlertCX = cx({ ... });` |
| `prev` prefix | Previous state values | `const prevCount = usePrevious(count);` |

Variable names must clearly reflect their content.

## 5. Root CSS Class Naming

The root CSS class name MUST match the folder name of the element/component/view.

```
bus/profile/components/profileCard/
  └── styles/index.module.scss  →  .profileCard { ... }
```

## 6. No eslint-disable

`eslint-disable`, `eslint-disable-line`, `eslint-disable-next-line` are FORBIDDEN unless there is a justified reason (plugin bug, truly unavoidable edge case).

Instead:
- Rewrite code to satisfy the linter.
- Discuss config changes with the team if a rule is too strict.

## 7. No Cross-Domain Imports

Importing from one domain (`bus/X`) into another domain (`bus/Y`) is FORBIDDEN.

```typescript
// BAD — cross-domain import
// File: bus/payment/components/checkout/index.tsx
import { useProfile } from 'bus/profile/hooks/useProfile';

// GOOD — move shared code to global level
// File: bus/payment/components/checkout/index.tsx
import { useProfile } from 'core/hooks/useProfile';
```

If logic is needed across domains, move it to the global level (`core/helpers`, `core/hooks`, `core/elements`, etc.).

## 8. Styles Placement (`/styles` folder)

- Shared styles (used in both `desktop.scss` and `mobile.scss`) that do NOT use `px()` go in `index.module.scss`.
- Styles using `px()` function MUST be placed in `desktop.scss`, `mobile.scss`, or `mq/*` files (after `px()` is defined).

## 9. Icons

- All icons MUST be **25x25 px**.
- Icon color must be default with CSS override capability.
- **Global icons** (from Design System): place in `images/icons`.
- **Local icons** (used in one block only): place in the module's local or global image folder, NOT in `images/icons`.
  - Global module images: `/src/assets/{theme}/images/{moduleName}`
  - Local module images: `/src/bus/{domain}/components/{component}/{theme}/images`
